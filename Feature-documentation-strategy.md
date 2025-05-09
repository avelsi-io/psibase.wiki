# Step 1 - Kickoff

Discussion and alignment about how the feature works, with written notes (e.g. [OAuth](https://github.com/gofractally/psibase/issues/1074), [Authenticated Queries](https://github.com/gofractally/psibase/issues/673))

# Step 1.5 - Rough spec (optional)

For complex features, a rough wit spec that tries to implement the verbally agreed feature can be helpful (e.g. [Evaluations](https://github.com/gofractally/psibase/issues/1104https://github.com/gofractally/psibase/issues/1104))

# Step 2 - Implementation

Implementation to the notes/spec, but dev should feel free to change things where it makes sense. Use personal judgment as to what level of divergence warrants a group discussion.

# Step 3 - Doc comments

Service, query service, and plugin interfaces should all have doc comments above **every** function explaining the intent of the function, parameter meanings, return values, etc. This is the primary form of documentation, consider that someone unfamiliar with the feature will read these doc comments to try to understand what can be accomplished through use of these interfaces.

These doc comments can get compiled into publicly-facing doc books automatically. For services, this is already supported with mdbook. For plugins, it will be supported in the future.

# Step 4 - External document (optional)

For special or particularly large/important/fundamental features, consider creating dedicated documentation (e.g. [Smart Auth](https://docs.psibase.io/specifications/blockchain/smart-authorization.html), [TaPoS](https://docs.psibase.io/specifications/blockchain/tapos.html), [Plugins](https://docs.psibase.io/specifications/app-architecture/plugins.html), etc). 

This step is case-by-case. It's often preferable to *not* add this external document, because it's the most likely candidate to suffer becoming out-of-date. So these should be reserved for only the most important features/concepts for which we will commit to its maintenance.

This is usually intended to be higher level educational material. Closer to the kickoff-docs from (1) than the rough spec in (1.5) or the doc comments in (3). But it's more correct than (1), since it documents what **has been** implemented, rather than what is expected **to be** implemented.

# A note on document lifetimes

The only docs that survive long term are doc comments (3), and the special specs (4). The notes in (1) and rough spec in (1.5) are really just in the service of implementation (2).