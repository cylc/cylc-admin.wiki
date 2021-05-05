
Cylc 8 beta deployment delays at our sites
- NIWA:
  - PAM: *"In order to use PAM you need root privileges to configure the PAM module you’re targeting to login and we’d need to modify images and automation to make the changes persist."* (Or ... use the existing JupyterHub instance on the system)
  - Integration with existing JupyterHub instance: *"I think we can set up 
multiple spawners with https://github.com/jupyterhub/wrapspawner there’s an issue about specifying cmd, but no examples."*

- Met Office:
  - can't use conda (glibc old)
  - installing on Monsoon (same platform, internet access)
  - quite reliant on pre-compiled binary versions of some libraries
  - post to Discourse
  - (manylinux1 check is in now, with Python 3.7)
  - OS: distributed spawner - UIS is currently assuming hub is on localhost?
  - DM: want to switch on J-Hub internal SSL, needs support in UIS?
 
- (BOM?)

Work in progress
- authorization (MH): anything we need to discuss here?
  - read, modify, execute? (modify is dangerous) 
- task hold
  - (trigger etc. is ok for ghost tasks)
  - (support globs because it's more general than hold)
  - (what about trigger foo.*??)
  - (**solution**: globs ONLY apply to n=0)
- runhead pool -> runhead-limited indicator flag
  - (consider representing as a queue - cycle point priority queue)
  - (but: user sets it with "runahead limit")
- xtriggered indicator flag, as interim measure? (before https://github.com/cylc/cylc-ui/issues/331)
  - (multiple flags?)
  - (maybe we can go straight to the full solution? - xtriggers in schema, including status? - DS to follow-up)
- intelligent host select (TP)
   - approaching POC (a week ... or more?)
- "expanded workflow status deltas": looks like DS has nailed this, but we need to review it https://github.com/cylc/cylc-uiserver/pull/212
  - OS: doesn't deal with the added deltas yet (DS: when workflow goes from running to stopped; or installed, or deleted; OS: for testing, to see the generated deltas, can we fake the hub?)
  - DS to look at the seemingly spurious workflow status added deltas showing up
 - UI: 9 PRs in progress, most are fairly simple, except for gscan deltas & hierarchical
- UIS: load balanced spawner (OS)

TODO
- graphql subscriptions at the scheduler (DS ready to do it)
- (major items reminder: https://github.com/cylc/cylc-admin/wiki/Cylc-8.0-TODO-List)
- thoughts on prioritization from here on?

Other
- (Check on scheduler reload, we get a new "initial data burst" - check for the reload flag in the delta)

- Altair update



