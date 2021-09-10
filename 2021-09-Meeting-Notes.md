**Sites**

- any new Cylc 8 issues?

- graphql.error.located_error.GraphQLLocatedError https://github.com/cylc/cylc-uiserver/issues/244 (BK: seeing this everyday while working on the UI)

**Quick summaries of what we've each been working on, main issues and problems, etc.**

BK

- GScan improvements (performance & maintainability) and propagate states - https://github.com/cylc/cylc-ui/issues/721
  - might need Vue3 and ditch vuetify for performance
  - punt this to 1.1 
- Deltas callbacks to fix deltas applied to families - https://github.com/cylc/cylc-ui/pull/749
  - good to go
  - UIS on reload will fix the sync (start from scratch) - causes a blink in the UI (PR up to fix this)


OS

- Reviewing.
- Reviewing.

RD

- Reviewing (mainly optional outputs)
- `cylc clean` - docs + improve logging
   - PR coming
- A couple of bugfixes

HO
- Optional outputs https://github.com/cylc/cylc-flow/pull/4343
  - new approach to family triggers and output "optionality"
  - refactored workflow timeout code (there are 3 timeouts now)
  - ongoing management of conflicts with the integer flow label branch :nauseated_face: 
- Some reviewing and merging

MH
- Continuing Auth work
  working with Jupyter Server - good to go; and the associated UI PR
  - (and reviewing auth in general, with OS)
- Reviewing

TP
- Cylc Rose
  - No issues against 0.3
  - 2 Issues against 1.0
    - [retire rose site](https://github.com/cylc/cylc-rose/issues/13) is blocked by https://github.com/cylc/cylc-flow/issues/4108)
      (tagged 8.x, but the Cylc-rose pr is tagged 1.0, which is inconsistent)
    - [ROSE_VERSION/CYLC_VERSION](https://github.com/cylc/cylc-rose/issues/11)
- Cylc Flow
  - IHS From Platforms (still in review)
  - `cylc stop --kill` bug
  - Remove RunN if target gone
  - Wrapper Scripts
- Documentation
  - Platform examples
  - Example Conda Builds
  - Host ⇒ Platform Upgrader


## 8.0b3 

- [outstanding PRs](https://github.com/cylc/cylc-flow/pulls?q=is%3Aopen+is%3Apr+milestone%3Acylc-8.0b3)
- [outstanding issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0b3)

## 8.0.0 release

- *In September* (which is, *this month* :scream: )
  - :tada: hashtag yesplease
- *Next UIS release should be all the multi-user multi-server functionality*
  - another beta release with J-server

What's still TBD?

cylc-flow
- [8.0b3 milestone](https://github.com/cylc/cylc-flow/milestone/94)
- [8.0 milestone](https://github.com/cylc/cylc-flow/milestone/74)

cylc-ui
- [0.6 milestone](https://github.com/cylc/cylc-ui/milestone/9)
- [1.0 milestone](https://github.com/cylc/cylc-ui/milestone/3)

cylc-uiserver
- [0.6 milestone](https://github.com/cylc/cylc-uiserver/milestone/7)
- [1.0 milestone](https://github.com/cylc/cylc-uiserver/milestone/2)

## Discuss

Lets concentrate 100% on:
 - get current PRs merged
 - bump all issues that can reasonably be bumped
 - hammer the system to find any problems
 - full docs revision

- "Release candidate" - once major features are frozen (once current PRs are in)
- UI post 1.0 can do a continuous release process to get new features in

NOTE: - one more Cylc 7 release required, for cylc review compat

AND: final beta release with Jup-Server, optional outputs, and distributed spawner...

## AOB?

[Open Questions](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+label%3Aquestion+org%3Acylc)

## Next videoconference

- meetings every 2 weeks from now, for those can attend, every second one can be smaller