**Apologies**

David Sutherland, (DM & MH 30 mins late)


**Sites**

- any new Cylc 8 issues?


**Quick summaries of what we've each been working on, main issues and problems, etc.**

BK

- Triaging issues & writing docs
  * https://github.com/cylc/cylc-ui/wiki/Architecture
  * https://github.com/cylc/cylc-ui/wiki/Development
  * https://github.com/cylc/cylc-admin/wiki/2021-10-22-Bruno's-leaving-notes
- Fix for "Wrong status in Toolbar" - https://github.com/cylc/cylc-ui/pull/795
- Fix for "UI reporting delta not in the lookup" - https://github.com/cylc/cylc-ui/pull/749
- Created issues in each conda-forge repo to remind others to update maintainers list in the next release
- Assigned Hilary admin role in each Element chat I am listed as admin (I cannot demote my own user, someone will have to change it)

OS

- Catching up.
- Reviewing.

RD
- [Allow implicit tasks in Cylc 7 back-compat mode](https://github.com/cylc/cylc-flow/pull/4446)
- [`cylc clean` improvements/fixes](https://github.com/cylc/cylc-flow/pull/4440)
- A bunch of small stuff

HO
- (various reviews)
- (4 days leave)
- finished off *integer flow labels* and fixes related to *triggering tasks beyond the scheduler window*
- discussions with NIWA and UM Partnership management on backfilling Bruno's position

MH
- Reviewing
- Finishing Auth Documentation
- Responding to review comments.

TP
Done
- **Platforms from Platform groups now in!**
- Prevent recursive installation
- Polling bug
- Assorted bugfixes/documentation/reviewing
Priorities
- Reviewing as asked
- Closing my own PRS
- Add checks to Rose 1 to prevent it damaging installed Cylc workflows

## TODO

cylc-flow
- [8.0b3 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0b3)
- [8.0rc1 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0rc1)
- [8.0 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0)

- final beta release with Jupyter Server, optional outputs, and distributed spawner...
- "Release candidate 1" - once major features are frozen (once current PRs are in)

cylc-ui
- [0.6 milestone](https://github.com/cylc/cylc-ui/milestone/9)
- [1.0 milestone](https://github.com/cylc/cylc-ui/milestone/3)

- UI post 1.0 can do a continuous release process to get new features in

cylc-uiserver
- *Next UIS release should be all the multi-user multi-server functionality*
  - another beta release with J-server

- [0.6 milestone](https://github.com/cylc/cylc-uiserver/milestone/7)
- [1.0 milestone](https://github.com/cylc/cylc-uiserver/milestone/2)


## Meeting Notes

- beta-3 release: let's get authorization merged
- mutations bug on start-up (mutations menu does not appear) - problem with XSRF token, see the Issue, BK to look
- UIS memory leak? middleware objects get created but never destroyed.Are we using Graphene middleware properly? One middleware object per request, so less of a problem now that we have persistent subscriptions, but still needs fixing (still have auth requests etc.). OS: may be able to reuse the same object each time.
- BK: will post reminders for others to take over pypi and conda admin before he leaves
- Vuetify is blocking migration to Vue 3, which would allow us to drop vuex, for simpler code and better reactivity. Vuetify itself to be updated for Vue3 but has been delayed, now ETA Q1 2022. 
- OS and BK: need to complete the job of purely datastore-driven views (currently still need initial burst deltas for constructing the view)
- gscan performance is an issue with many workflows running - frequent updates all of which cause DOM reflow.  This is worse on the "propagate states" work but performance not great on master either. BK: can we have the UIS construct the tree and send the result to the UI?
- HO: will meet with new guy AC early next week

## AOB?

- HO: **demote `preparing` from task state to badged `waiting`?**

[Open Questions](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+label%3Aquestion+org%3Acylc)

## Next videoconference