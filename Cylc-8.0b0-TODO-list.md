### UI

- [x] tree view w/ integrated mutations, filtering etc.
- [ ] gscan (can bump to beta1 if not ready in time)
   - [x] search and filter
   - [ ] use deltas - PR https://github.com/cylc/cylc-ui/pull/543
       - BUMPED (non-deltas OK now with state-totals use)
   - [ ] hierarchical gscan view / tree - PR https://github.com/cylc/cylc-ui/pull/502
       - BUMPED (not essential for beta-0)

### UIS

- [x] n=1 fixed window sufficient for beta
- [x] starting stopped flows - https://github.com/cylc/cylc-uiserver/pull/175
- [x] Package UI - https://github.com/cylc/cylc-uiserver/issues/180

### FLOW

- [x] rose suite-run migration
  - [x] remote file installation
  - [x] install
  - [x] re-install
  - [x] play
  - [x] mop-up (one cylc-flow issue [RD], some cylc-flow/cylc-rose PRs)
- [x] delta-driven TUI warn about big flows
- [x] complete task state rationalization
- [x] [MH] restore ssh messaging (8.0?) (can bump to beta1)
      - decided to reimplement the old solution, but don't delay the beta for this
- [x] all config changes done (may still be a couple of small changes e.g. when we remove configurable run dirs)
- [x] platforms localhost bug https://github.com/cylc/cylc-flow/issues/4117

### DOCS

- how much/little can we get away with for b0?
- [x] essential b0 docs (minimal) (b0 users should be advanced users)
