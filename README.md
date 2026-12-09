# React Performance Review

An original Manus Skill for evidence-led, version-aware reviews of React and Next.js application performance.

## What it does

- Reviews a named route, flow, or proposed optimization within the scope the user authorizes.
- Distinguishes measured bottlenecks from observations, static-code signals, and hypotheses.
- Checks framework versions, Next.js router, and relevant compiler behavior before applying guidance.
- Ranks findings by user impact and evidence, with a proportionate recommendation and a way to verify it.

## Safety and limits

The default workflow is static and read-only. It does not install packages, run project scripts, change code or configuration, access authenticated production systems, deploy, or submit telemetry without specific authorization. Recommendations are not guaranteed performance gains; a pattern in source code alone does not establish that users experience a bottleneck.

The v0.1.0 prototype passed the official structural Skill validator and received a manual walkthrough of normal, boundary, and non-activation cases. It has **not** been tested with a live model on a real repository or with users.

## Package

The `.skill` package is intended to be distributed as an asset of the `v0.1.0` GitHub release. Academy publication is a separate project listing. Neither a release nor an Academy listing automatically installs the Skill for every Manus user or adds it to Manus's official library; users need to import it into their own workspace.

## References

The Skill links to current official React and Next.js documentation. Check guidance against the application's installed versions and router. These references are not evidence that a particular application has a performance defect.

## Authorship and license

This is an independently written Manus-specific workflow. It does not include code, examples, or prose copied from Vercel's React Best Practices Skill. Licensed under MIT; see [`LICENSE.txt`](LICENSE.txt).
