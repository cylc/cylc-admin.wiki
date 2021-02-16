## Cylc 7?
 - no problems?

## Cylc 8

### Admin
- applying for project funding extension next FY
- possible 10 week internship at NIWA (CS Masters student)
- other?

### Done, or as good as, since last meeting
- editable mutations
  - *just tests to do*
- cylc install, cylc reinstall, cylc play, cylc clean ( and rose-suite.conf plugin)
- event-driven datastore
- removed obsolete queued task state (and centralize queue logic)
  - *revisit sorted queues etc. before 8.0* 
- other?

### Outstanding problems and issues
- display task output messages (reactivity?) https://github.com/cylc/cylc-ui/pull/530
  - *added delta contains no outputs, so no initial object to subsequently be reactive*
- deltas in gscan https://github.com/cylc/cylc-ui/pull/543
- hierarchical gscan (blocked by item above) https://github.com/cylc/cylc-ui/pull/502
- UIS: start stopped flows
  - *DS to look at*
- *rose-suite-run plugin slightly broken on re-install* (TP on it)
- *intelligent host select not working* (needs fixing soon, but post-beta is fine)
- 5 most recent failed tasks gscan tooltip: 
   - *scheduler datastore to maintain a separate FIFO list/queue to update on submit-failed or failed events - DS*
- other?

### TODO beta release
- (finish all above)
- Docs:
  - "What's new in Cylc 8"?
  - What's still missing, to be done by 8.0
  - Exactly how can the beta can be used (e.g. remote spawning not well tested yet?)
- other? ("execute user scripts in a subshell"??)

### Next meeting

- hash out priorities and assign issues for 8.0, and for beta-1
