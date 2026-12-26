# Changes

## Unreleased

### One order, even after a retry

A client reserves four of five units and loses the response. Retrying with the same key returns the original order, leaving one unit available. A different key starts an independent attempt.

[Behavior, examples and limitations](docs/CASE.md)
