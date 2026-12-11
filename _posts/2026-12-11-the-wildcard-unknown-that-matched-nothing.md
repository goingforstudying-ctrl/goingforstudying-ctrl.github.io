---
layout: post
title: "The wildcard unknown that matched nothing"
permalink: /notes/the-wildcard-unknown-that-matched-nothing/
categories: [policy-as-code, go]
excerpt: "OPA accepted input.x[_] as a partial-evaluation unknown and then silently dropped it. The save set could never match a wildcard, so the query came back undefined with no error. Now it fails loudly, with a hint."
---

Partial evaluation in OPA has a contract: you tell it which parts of the input are unknown, and it hands you back a residual query that only mentions those parts. I declared `input.x[_]` as an unknown, expecting every element of the collection to stay symbolic. What I got back was `undefined` — the exact output of ordinary evaluation, with no error and no hint that anything had gone wrong. The unknown I declared had been thrown away before evaluation even started.

Here's the repro, straight from [the issue](https://github.com/open-policy-agent/opa/issues/9606). With a ground unknown, you get a residual query:

```sh
opa eval --partial --unknowns 'input.x[0]' --format pretty 'data.repro.p = true'
# Query 1: input.x[0].a = 1
```

Swap in a wildcard and the residual disappears:

```sh
opa eval --partial --unknowns 'input.x[_]' --format pretty 'data.repro.p = true'
# undefined
```

Same policy, same input, one character different — and the second run behaves as if `--unknowns` was never passed.

## Three code paths, three opinions

The reason the drop was silent is that unknowns were never validated anywhere. The CLI checked only that each unknown parsed as a ref. The `rego` package parsed the strings into terms and passed them straight through. The terms then reached the save set in topdown, which is where the actual matching happens — and where the inconsistency lived:

```go
// saveSetElem.Contains compares refs with HasPrefix,
// so input.x[_] is never a prefix of input.x[0]: `_` != `0`.
// refsMayOverlap treats non-ground positions as wildcards.
// saveSet.Keys skips non-ground keys entirely.
```

Three places in one file, three different behaviors for the same malformed ref. `Contains` never matched, so the unknown was dropped and the query evaluated with one fewer unknown than declared. `refsMayOverlap` pretended the wildcard meant something. And a non-ref unknown — a plain string like `"x"` — didn't get dropped at all; it panicked the save set outright. Depending on which path your query touched, the same bad input produced a silent wrong answer or a crash.

The deeper problem is that the semantics of `input.x[_]` as an unknown were never clear in the first place. One option floated in the issue was to expand it against the given input — with three elements, `input.x[_].name` becomes `input.x[0].name`, `input.x[1].name`, `input.x[2].name`. But that needs rules for what happens when the input is missing or `x` doesn't exist, and the maintainer's reaction to the whole idea was blunt: semantics of this aren't clear at all. When a feature's meaning is undefined, the honest behavior is to reject it, not to pick a random interpretation and run with it.

## The fix: validate at the funnel

[My PR #9610](https://github.com/open-policy-agent/opa/pull/9610), merged on December 9, 2026, adds a shared `internal/unknowns` package and wires it into every entry point that accepts unknowns. The core is small:

```go
func ValidateRef(v ast.Ref) error {
	if len(v) == 0 {
		return fmt.Errorf("illegal unknown %v: empty ref", v)
	}
	if _, ok := v[0].Value.(ast.Var); !ok {
		return fmt.Errorf("illegal unknown %v: ref must start with a variable", v)
	}
	if i := v.Dynamic(); i >= 0 {
		return fmt.Errorf("illegal unknown %v: refs must be ground (did you mean %v?)", v, v[:i])
	}
	return nil
}
```

The interesting detail is `v.Dynamic()` instead of the more obvious `IsGround()`. `IsGround` ignores the head of nested refs, so `input[x.y]` passes that check even though the save set can never match it. `Dynamic` runs `IsConstant` on the tail and catches the lot: wildcards (`input.x[_]`), variables (`input.x[i]`), nested refs (`input[x.y]`, `input[data.x]`), and call operands (`input[f(1)]`). And because the first dynamic position is where the ref stops being ground, the error message can suggest the usable prefix — `refs must be ground (did you mean input.x?)` — which is usually what the caller actually wanted.

Placement mattered more than the check itself. `partial()` in `v1/rego/rego.go` is the single funnel behind both `Partial()` and `PreparedPartialQuery.Partial()`, so validating there covers the CLI, the Go SDK, the server, and the REPL in one shot. The server's compile handler validates during request parsing, so HTTP callers get a 400 `invalid_parameter` instead of a silent wrong result. And the compile-metadata path — `compile: unknowns:` annotations in policy METADATA blocks, used by the Compile API when the request doesn't supply its own unknowns — previously only checked the `input`/`data` prefix. It now runs the same `ValidateRef`, so an annotation can't sneak a wildcard in around the API validation.

## What changed for callers

This is a behavior change, and I want to be explicit about that because silent-to-loud transitions always burn someone. Requests that "worked" before can now fail: `input.x[_]` behaved like `input.x` for whole-collection reads, thanks to prefix matching in the save set, and anybody relying on that accidentally-correct behavior now gets an error pointing at the ground ref. Compile endpoints report 400. SDK callers get the error back from `Partial()`. The tests cover the full matrix — wildcard, variable, nested ref, call operand, string instead of ref, ref starting with an array or object, empty ref — and confirm that vars and ground refs still evaluate normally.

The stakes here aren't academic. OPA's Compile API is what turns Rego into data filters — SQL dialects, UCAST, Prisma, LINQ — for authorization over large datasets. Unknowns are the contract for what stays symbolic in the generated query. A silently dropped unknown means the residual query doesn't reflect what the caller declared, which for a filter pipeline is a wrong query shape produced with zero signal. A policy engine that fails loudly is annoying for an afternoon; one that quietly evaluates the wrong thing is a security property you thought you had.

If you genuinely need every element of a collection unknown, the options are explicit: declare the whole collection (`input.x`) as the unknown, or enumerate the concrete indexes you expect. The error message's "did you mean" covers the most common intent, and the validation guarantees that whatever unknowns you declare are exactly the unknowns partial evaluation honors.
