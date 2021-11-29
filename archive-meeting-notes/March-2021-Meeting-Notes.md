
Main topic: [Cylc 8.0b0 TODO list](Cylc-8.0b0-TODO-list)
 - *(updated)*

Also:
- what exactly should gscan (and its tooltips) display? (in Cylc 7 it is a summary of the current scheduler task pool, which makes less sense for Cylc 8)
   - *show n=0 (active + unhandled failed) in icon list, 5-most-recent in tooltips*
- should we allow `cylc play --re-run`? (without `cylc clean` first ... probably not)
   - *agreed not, stick with the plan to extend `cylc clean` to prep for in-place re-run*
- confirm what to do if the UI misses deltas or receives bad deltas 
   - *agreed: it should not happen, but if it does start from scratch is required. Freeze the UI, alert the user, and advise to reload the browser*
- queued state indicators in the UI occasionally not removed when the task is de-queued?
   - *need to go back and investigate, it seemed to be a back-end problem*
- user scripts in a subshell
   - *DM has approved, let's get it in for beta if possible*
- gscan deltas probs:
   - *UIS sometimes sends out-of-order deltas that can't be applied, leaving incorrect state ("missing family node"...)*
   - *delta representation of non-running workflow transitions (registered, deleted)*
   - *OS noticed some data incorrectly appearing in the "added" deltas?*

"Question" labeled issues:

- https://github.com/cylc/cylc-flow/issues/3763
   - *keep processed config in the log dir, not in the top level*
- https://github.com/cylc/cylc-flow/issues/4112
   - *comms timeout: not critical to change; let's see what info we get if there's a network issue; OS: could look a proper TCP timeout and relay ping-like info to the user*
- https://github.com/cylc/cylc-flow/issues/4108
   - *global Jinja2 config: agreed option 2*
- https://github.com/cylc/cylc-flow/issues/4039
   - *(didn't discuss)*

Beta release timeline:
- *end of March at latest, frequent updates thereafter*
- *get delta gscan in if possible (decide by early next week)*


 