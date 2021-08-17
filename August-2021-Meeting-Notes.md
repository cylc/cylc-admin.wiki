**Sites**

- any new Cylc 8 issues?

**Quick summaries of what we've each been working on, main issues and problems, etc.**

BK

- Learn about Jupyter Server and review Oliver's PR's
  - *(also corrects deficiencies, e.g. internal SSL, distributed UISs, which we won't have to reinvent ourselves; has a magic switch to go between single user and hub use - for using J-hub on the front multi-user)*
  - *OS have contributed a change to J-server*
- Review Mel's Authorization PR's
  - *ready to go in*
  - *OS J-server to go in first then MH to rebase* 
  - *Let's get J-server in quickly*
- Trying to start using milestones for UI, focusing on 0.6 and avoiding adding more things, or work on 1.0 issues
- 0.6
  * Table view
  * Propagate status in the GScan hierarchy

OS

- 8.0b2 release.
- Jupyter Server work.
- Trying and failing to keep up with reviewing.

RD

- Centralised reg parsing & infer run number
- Conditional prerequisite bug
- Cylc 7
    - better handling of Cylc 8 workflows
    - store cycle point TZ in DB

HO

- required and optional outputs
  - [proposal](https://cylc.github.io/cylc-admin/proposal-new-output-syntax.html)
  - [PR cylc-flow#4343](https://github.com/cylc/cylc-flow/pull/4343)
- integer flow numbers (already discussed, but not finished off and reviewed)

MH
- *greyed-out UI mutations for not-authorized*

TP
- IHS From Platforms
- Cylc Rose Fixes 
  - Work with list, validate, graph
  - Template var handling bug
- Documentation - Rose Stem
- Smallfix Cylc Review
- Warnif StopCP > FinalCP


## 8.0.0 release

What's still TBD?

- [8.0b3 milestone](https://github.com/cylc/cylc-flow/pulls?q=is%3Aopen+is%3Apr+milestone%3Acylc-8.0b3)
- [8.0 milestone](https://github.com/cylc/cylc-flow/pulls?q=is%3Aopen+is%3Apr+milestone%3Acylc-8.0.0)

## Discuss

* https://github.com/cylc/cylc-flow/issues/3704
* ~~https://github.com/cylc/cylc-flow/issues/3293~~
* https://github.com/cylc/cylc-flow/issues/3332 (DM: I propose we leave behaviour as is and document clearly)

## AOB?

## Open Questions (any time left over)

https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+label%3Aquestion+org%3Acylc