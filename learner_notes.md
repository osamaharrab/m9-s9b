# Stretch Tue — Learner Notes

This file is your writeup. Use it to record your design decisions, the
behavior you observed against the eval set, and (optionally) how you
wired the critic into the M8 stretch query router. The TA reads this
alongside `critic/verify.py` when grading the "README + optional
warm-up" rubric dimension.

A short, structured writeup is better than a long unstructured one.

## Design decisions

Briefly describe the choices you made in `verify_claim`:

I kept the cascade in the required order and returned as soon as a
stage fired. For `type`, Stage 1 handles only the depth-0 reflexive
case (`subject_id == object_id`), then Stage 2 uses a separate outgoing
`[:SUBCLASS_OF*1..]` variable-length traversal so the evidence path is
the actual hierarchy chain.

For relationship predicates I validate the predicate against
`SCHEMA_CONSTRAINTS` before placing it into the relationship-type slot.
The subject and object ids still go through Cypher parameters. Stage 3
fetches labels per call with `_labels_of`; the eval set is small enough
that caching would add complexity without helping the assignment.

I did not add extra signals beyond the four required stages. In
particular, I left missing edges as `unsupported` unless the claim
violates a known domain/range label constraint.

## Eval-set behavior

Run the autograder locally and record what you observed:

| Class          | Precision | Recall |
|---|---|---|
| supported      | 1.00      | 1.00   |
| entailed       |    -      | 1.00   |
| contradicted   | 1.00      |   -    |

Notes:
The entailed class is the easiest one to miss because direct edge checks
do not see inherited `SUBCLASS_OF` facts. The important detail was the
direction of the traversal: subject to object along outgoing
`SUBCLASS_OF`.

No individual claim changed the intended cascade behavior on inspection.
Claims without a direct edge or hierarchy path only become
`contradicted` when the predicate is used with the wrong endpoint labels.

## Abstention boundary

In your own words: *what is the right way to think about when the
critic should return `"unsupported"` vs. one of the other three
verdicts?* Why is over-flagging "contradicted" worse than abstaining?

`unsupported` means the graph does not currently justify the claim. It
is the right answer when there is no direct match, no valid hierarchy
entailment, and no schema-label violation. Under the open-world
assumption, missing evidence does not prove the claim is false.

Over-flagging `contradicted` is worse because it makes a stronger claim
with higher confidence. A contradiction should be reserved for structural
schema violations, not ordinary gaps in the graph.

## Optional — M8 router warm-up

If you completed the M8 stretch query router, describe how you wired
`verify_claim` into it. If you skipped this, write one sentence saying
so. Either is acceptable.

I skipped the optional M8 router warm-up for this stretch.
