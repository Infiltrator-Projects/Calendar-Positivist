# Positivist Calendar · model

[Complete reference](reference/README.md) · [Rebuild and test](reference/REBUILD.md) · [Coverage register](reference/COVERAGE.md)

Auguste Comte’s Positivist calendar commemorates figures in human history. Its thirteen months, beginning with Moses and ending with Bichat, have four weeks each. The numbered era starts in 1789. The two end festivals have a different status from the numbered weekly dates.

Align the start with Gregorian 1 January and retain its leap predicate. Subtract 1788 from the Gregorian year. Use thirteen periods of 28 ordinary days. Attach the Festival of All the Dead to period 13 day 29. In a long year add the Festival of Holy Women as day 30. Set special on both. Add 1788 to the published year to recover the Gregorian year before a leap test.

For inversion sum the actual period lengths up to M and add D−1. To compute the proposal’s weekday of a regular day remove all preceding extra days first, then take the remainder modulo seven. A special day has no proposed weekday. Navigation preserves the day coordinate where possible and clamps to the target period length.
