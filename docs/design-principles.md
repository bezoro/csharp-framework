# Design principles for portable C# libraries

Bezoro maintains this framework to spend less time rebuilding infrastructure across games. A useful addition can start with a repeated task or a concrete plan for a future game. Describe one realistic use and what the developer can skip, simplify or verify as a result. A second consumer is optional.

## Where the code belongs

| Concern | Example from a board game |
| --- | --- |
| C# framework | Validate chess moves, retain variations and expose board snapshots. |
| Engine adapter | Translate input into a move request and render the resulting position. |
| Game | Choose the lesson, rewards and timing of hints. |

Chess rules can serve several chess games without serving every genre. Keep those rules in chess modules. Move a helper into Core only when its contract makes sense independently of chess.

## Keep adoption inexpensive

- Start with the smallest useful call site. Add an option when you can show how changing it affects the outcome.
- Check existing modules before adding another abstraction. Keep optional integrations separate so a caller can play a local match without launching an external engine.
- Compare time saved with setup, testing, maintenance and future migrations. A small local implementation can be cheaper while the requirement is unclear.
- Consider a commercial offering only after the utility has proved useful and mature. Market demand has no bearing on whether a feature belongs here.

## Module maturity

Assign maturity to an individual module when the evidence supports it. Record the level and its rationale in the module documentation. An unlabeled module has no implied rating. Package versions follow separate release rules.

| Level | How to evolve it |
| --- | --- |
| Experimental | Explore, replace or remove designs while the intended use is still being tested. |
| Evolving | Define the public contract, cover it with focused tests and justify incompatible changes. |
| Stable | Preserve predictable behavior. Break compatibility only for a clear benefit that outweighs migration costs. |

Revisit the level when the contract, test coverage or experience in actual projects changes. A working example can establish intent. Repeated use and predictable upgrades provide stronger evidence for stability.

## Changing a contract

At every level, identify affected consumers, explain the benefit and document the migration. Changing the meaning of a saved move index can break restoration even if every signature stays the same. Test an older saved position against the new reader and document how callers should handle unsupported data.

See [contribution guidelines](../CONTRIBUTING.md) for API snapshots, tests and versioning.
