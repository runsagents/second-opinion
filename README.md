# Second Opinion

**[Open the payment retry exercise in Second Opinion Bench](https://github.com/runsagents/second-opinion-bench/tree/main/review)**

A payment request times out. The retry uses a new key. Can the customer be charged twice?

This exercise records what the author and a second reviewer think, then shows the question a person needs to resolve. I moved it into [Second Opinion Bench](https://github.com/runsagents/second-opinion-bench) so you can also measure what a second reviewer adds across 12 cases. This repository keeps the original files for older links.

## Run this archived version

With Node.js 20 or later, run these commands in this directory.

```sh
node scripts/triage.mjs fixtures/author-position.json fixtures/second-opinion-position.json
npm test
```

[Original instructions](SKILL.md) · [Proposed change](fixtures/sample-diff.patch) · [License](LICENSE)
