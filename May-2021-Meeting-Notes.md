
Cylc 8 beta deployment delays at our sites
- NIWA:
  - PAM: *"In order to use PAM you need root privileges to configure the PAM module you’re targeting to login and we’d need to modify images and automation to make the changes persist."* (Or ... use the existing JupyterHub instance on the system)
  - Integration with existing JupyterHub instance: *"I think we can set up multiple spawners with https://github.com/jupyterhub/wrapspawner there’s an issue about specifying cmd, but no examples."*
- Met Office:
  - RedHat 5 compat?
- (BOM?)

Work in progress
- authorization (MH): anything we need to discuss here?
- task hold
- runhead pool -> runhead-limited indicator flag
- xtriggered indicator flag, as interim measure? (before https://github.com/cylc/cylc-ui/issues/331)
  - (multiple flags?)
- intelligent host select
- "expanded workflow status deltas": looks like DS has nailed this, but we need to review it https://github.com/cylc/cylc-uiserver/pull/212
- UI: 9 PRs in progress, most are fairly simple, except for gscan deltas & hierarchical
- UIS: load balanced spawner (OS)

TODO
- graphql subscriptions at the scheduler (DS ready to do it)
- (major items reminder: https://github.com/cylc/cylc-admin/wiki/Cylc-8.0-TODO-List)
- thoughts on prioritization from here on?

Other
- Altair update



