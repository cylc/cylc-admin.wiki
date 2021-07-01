### Flow

- [x] cylc review ~resurrection~ forward compat - https://github.com/cylc/cylc-flow/issues/4113
  - [x] https://github.com/cylc/cylc-flow/issues/4170
- [x] Misc schema additions - https://github.com/cylc/cylc-flow/issues/3921
- [x] cylc install
  - [x] https://github.com/cylc/cylc-flow/issues/3889
  - [x] https://github.com/cylc/cylc-flow/issues/3890
- [x] New cylc run semantics, and run-dir structure (via cylc install)
  - [x] cylc install run name
  - [ ] [RD] infer run name on the CLI where possible - https://github.com/cylc/cylc-flow/pull/4285
- [x] rose-suite.conf plugin - https://github.com/cylc/cylc-flow/issues/3819
- [x] cylc clean - https://github.com/cylc/cylc-flow/issues/3887
  - [x] local clean
  - [x] remote clean
  - [x] targeted clean - https://github.com/cylc/cylc-flow/pull/4237
- [ ] [OS] CLI auto-completion / universal ID - https://github.com/cylc/cylc-flow/issues/3592
- [x] Assorted CLI changes - (https://github.com/cylc/cylc-flow/issues/2972)
- [ ] [TP] Platforms, intelligent host selection - https://github.com/cylc/cylc-flow/issues/3827
- [ ] (possible bump to 8.x) re-implement edit-run (or replace with broadcast)
  - [ ] https://github.com/cylc/cylc-flow/issues/3751
  - [ ] (https://github.com/cylc/cylc-flow/issues/2687) -[HO?]
- [ ] (possible bump to 8.x - call this a beta feature for now?) Reflow, assorted issues
- [ ] Assorted tidying, tweaking and renaming
  - [x] suite -> flow - https://github.com/cylc/cylc-flow
  - [ ] review cli/gql schema/parsec schema docs - https://github.com/cylc/cylc-flow/issues/4091
- [ ] (possible bump to 8.x) GraphQL subscriptions at the scheduler - https://github.com/cylc/cylc-flow/issues/3731
- [ ] (possible bump to 8.x) Delta driven TUI - https://github.com/cylc/cylc-flow/issues/3527, (https://github.com/cylc/cylc-flow/issues/3529, https://github.com/cylc/cylc-flow/issues/3464)
- [ ] (possible bump to 8.x) CLI via UIS - https://github.com/cylc/cylc-flow/issues/3528
- [x] Support TCP via SSH comms - https://github.com/cylc/cylc-flow/issues/3327
- [x] Convert queues and is_held to ~xTriggers~ attrs
- [x] Data store, event driven updates / remaining work / stabilisation
- [x] Finish task state rationalization (also in the UI)

### UIS

- [x] Flow start service
- [ ] Flow install service?
- [ ] Basic offline data (stopped workflows & log files)
  - [x] stopped workflows in gscan
  - [x] list installed/stopped workflows (to allow play)
  - [ ] (possible bump to 8.x) n=1 window loading from the DB (for stopped workflows)
  - [ ] (possible bump to 8.x) n=1+ window loading from the DB (stopped / running workflows)
  - [ ] log files
- [ ] (possible bump to 8.x) [DS] CLI authentication
- [x] Automatically start UI Servers when the URL is visited (circa authorisation)
- [ ] [MH] Multi-user functionality (mostly investigation and configuration work) - https://github.com/cylc/cylc-uiserver/issues/171
  - [ ] [OS] Jupyter Server - https://github.com/cylc/cylc-uiserver/issues/219
  - [ ] [MH] Authorisation - https://github.com/cylc/cylc-uiserver/pull/204
- [ ] [OS] Load balancing UIS spawner - https://github.com/cylc/cylc-uiserver/issues/137

### UI

- [ ] Static graph viz - https://github.com/cylc/cylc-ui/issues/82
- [ ] Graph View - https://github.com/cylc/cylc-ui/issues/74
- [ ] Log / file viz
- [ ] (possible bump to 8.x) Broadcast view - https://github.com/cylc/cylc-ui/issues/463
- [ ] (possible bump to 8.x) Multiple selection - https://github.com/cylc/cylc-ui/issues/434
- [x] Mutations (critical functionality implemented)
  - [x] Api On The Fly - https://github.com/cylc/cylc-ui/issues/339
  - [ ] (possible bump to 8.x) Subscribe to mutation updates - https://github.com/cylc/cylc-ui/issues/135
  - [ ] Beautify auto-generated mutation forms
- [x] Gscan search & filter - https://github.com/cylc/cylc-ui/issues/337
- [ ] xtriggers
  - [ ] https://github.com/cylc/cylc-ui/issues/331
  - [ ] https://github.com/cylc/cylc-ui/issues/49
- [ ] UI Tour - https://github.com/cylc/cylc-ui/issues/155
- [ ] Install workflows? (see UIS entry)

### Docs

- [ ] Terminology changes
- [ ] Tutorial changes
- [ ] User guide changes
- [ ] Migration guide