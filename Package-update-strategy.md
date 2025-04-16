```mermaid
---
title: Psibase release strategy
---
gitGraph
   commit
   commit
   branch release-v0
   commit tag: "v0.0.0"
   checkout main
   commit
   checkout release-v0
   commit id:"patch" tag:"v0.0.1"
   checkout main
   merge release-v0
   commit
   commit
   checkout release-v0
   merge main id: "8-b2387c3" tag: "v0.1.0"
   checkout main
   commit
   commit
   branch release-v1
   commit tag: "v1.0.0"
   checkout main
   commit
```

## Definitions

* `release` branch - the branch that represents what is on chain
* `main` branch - the branch that represents future upgrades

## General development flow

Create/update your packages. If it's a new package, the version number should be equal to the psibase version number. If you're updating a package, remember to increment the patch version number.

Decide if your task should merge to `release` or `main`.
> Loose guidelines: 
>  * If your new packages are backwards compatible: PR to `release`
>  * Otherwise: `main`

PR your changes.
## `release` PR

Reviewers: Approve the PR not only for merge into our repository, but implicitly you are approving the merge onto the chain.

After approval, three things need to happen:
1. Merge into release
2. Merge also into main
3. Update on-chain packages

> Ideally these would happen atomically, but at first we need to perform each step manually

After merge: 
* Assignee:
	* Immediately open another PR into main with "sync" and "no-log" labels
	* Immediately propose an update to the on-chain package(s)
 * Reviewers:
	* Approve the on-chain package update proposal
* Release manager:
	* Merge all "sync" PRs as soon as CICD passes.

## `main` PR

PRs to main follow the same practices we have been doing normally, nothing extra required.

