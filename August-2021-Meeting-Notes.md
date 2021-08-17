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
  - Table view
    - (priority)
  - Propagate status in the GScan hierarchy
  - *hunt down any tracebacks and errors we might see in the UI*
  - *TODO test UI master memory footprint* 

OS

- 8.0b2 release.
  - *auto-release actions worked great*
  - *now have unix builds incl. mac os*
  - *TODO: can we delete the earlier meta-package releases? and turn the meta package into a stub?*
- Jupyter Server work
- Trying and failing to keep up with reviewing

RD

- Centralised reg parsing & infer run number
  *ready to go in: one-stop for CLI, infers runN*
- Conditional prerequisite bug
  - *in progress*
- Cylc 7
    - better handling of Cylc 8 workflows
      - *stops Cylc messing with Cylc 8 workflows*
    - store cycle point TZ in DB
      - (*back port*)
     - *TODO NEED A Cylc 7 RELEASE FOR THIS - HO*

HO

- required and optional outputs
  - [proposal](https://cylc.github.io/cylc-admin/proposal-new-output-syntax.html)
  - [PR cylc-flow#4343](https://github.com/cylc/cylc-flow/pull/4343)
  - *(Cylc 7 back-compat!)*
- integer flow numbers (already discussed, but not finished off and reviewed)
 

MH
- Finished Auth work
- *greyed-out UI mutations for not-authorized*
- Review Jupyter Server
- Getting Auth working with Jupyter Server


TP
- IHS From Platforms
  - *ready to go*
- Cylc Rose Fixes 
  - Work with list, validate, graph, config
  - Template var handling bug
- Documentation - Various
- Cylc Report timings
  - Cylc 7: Cause mysterious (probably pandas version related), PR up.
  - Cylc 8: Most obvious failure merged. Ticket raised to look for other failures.
  - We have at least one user at MO.
- Warnif StopCP > FinalCP


## 8.0.0 release

- *In September*
- *Next UIS release should be all the multi-user multi-server functionality*
  - another beta release with J-server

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

## Next videoconference