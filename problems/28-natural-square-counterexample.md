---
slug: "natural-square-counterexample"
title: "A Counterexample to Squaring"
difficulty: "easy"
tags: ["natural-numbers", "logic", "arithmetic"]
sort_order: 28
verifier_code: |
  import Lean

  {{SOLUTION}}

  #check (not_all_squares_eq_self : ¬ (∀ n : Nat, n * n = n))

  #eval show Lean.Meta.MetaM Unit from do
    let thmName := ``not_all_squares_eq_self
    let used ← Lean.collectAxioms thmName
    if used.contains ``sorryAx then
      throwError m!"'{thmName}' proof uses sorry"
    let allowedNames := [``propext, ``Classical.choice, ``Quot.sound]
    let disallowed := used.filter (fun ax => !allowedNames.contains ax)
    if !disallowed.isEmpty then
      throwError m!"'{thmName}' theorem uses disallowed axioms: {disallowed.toList}"
starter_code: |
  theorem not_all_squares_eq_self : ¬ (∀ n : Nat, n * n = n) := by
    sorry
---

Squaring 0 gives 0, and squaring 1 gives 1. Does squaring leave every natural number unchanged?

Prove that the universal claim is false. Assume it holds, apply it to a natural number of your choice, and derive a contradiction from the resulting equality.
