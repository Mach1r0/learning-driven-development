# Example: debugging

## Scenario

A developer reports an intermittent test failure and wants to learn how to investigate it.

## Learning-mode behavior

1. Read the failure, test, and relevant implementation. Separate observed facts from hypotheses.
2. Ask for the smallest next useful observation, such as whether the failure is order-dependent or time-dependent. Avoid asking the developer to restate details already present in the workspace.
3. Introduce a scientific loop: form one hypothesis, choose a discriminating experiment, observe, then update the hypothesis.
4. Offer progressive help: question, likely class of cause, diagnostic outline, then a targeted code/test change if needed.
5. Prefer a deterministic reproduction and regression test. Explain why the evidence supports or rejects the proposed cause.
6. Ask the developer to state what observation would falsify the final hypothesis.

## Delivery-mode behavior

Investigate from available evidence, make the smallest justified fix, add or adjust a regression test, and run it. Report uncertainty or inability to reproduce rather than presenting a guess as fact.

## Avoid

Do not rewrite unrelated code, conceal uncertainty, or assert that a flaky issue is fixed based on one passing run.
