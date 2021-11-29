
**Sites**

- any new Cylc 8 issues?
  - possible gscan-caused UI "stability issues", waiting for gscan deltas  
  - tasks appearing beyond end of workflow
  - DM concerns about partially-satisfied prereqs 
  - ignore pre-initial for start-tasks

**Quick summaries of what we've each been working on, main issues and problems, etc.**

MH
 - authorization
    - can we resolve remaining questions now? 
      - access group names and mapping to commands and queries
        - *agreed on CONTROL name*
        - *agreed to NOT allow per-workflow permissions*
        - *JR: timed-out privileges would be desirable*
        - *BK: J-hub has concept of inactivity (kill on inactivity)*
        - *MO Ops: too easy to hit the pause button*
      - behaviour if config file permission are too loose
      - implementation options A, B, or C??
        - *Option B: middleware! ... just config to go; what to do in the UI for unauthorised actions; tidying, maybe by end of month*
        - *DM: less essential than it was because of J-Server* 

BK
 - gscan deltas 
   - *up for review now: OS and HO to do*
 - merging subscriptions
   - *issue going up on combining fragments*

DS
 - workflow status deltas: done?
 - multiple subscriptions per request issue: done?
 - ...

TP
 - intelligent host select 
   - *PR up, failing on some GH tests, not failing locally, very nearly     there* (needed for 8.0, otherwise degraded from `rose host-select`)
 - cylc review status
   - *suite to workflow, nearly ready to go in*
   - *one outstanding issue, but it's bodgeable*

OS
 - load balanced spawner
   *done! but UIS can't use because it has to be on the hub host! .. which will be achieved by jupyter server*
 - jupyter server
   *run Jupyter lab and Cylc UIS under J-server, with exist auth ... couple of PRs to J-server. Launch UIS without going via the Hub (and opens browser tab)... for standalone (hub-less) use!  ... J-S used to be part of Jupyter lab; solve issues like support for internal SSL, because J-S supports that; only catch is you don't get multi-user for this*
 - universal ID 
   - *RD to look at centralising parsing of the workflow arg, as a prereq to this*

DM
 - (ICM Cylc support?)
 - ...

RD
 - task hold 
   -*done - awaiting final review*
 - targeted clean
   - *safety if user symlinks present, TBD*

HO
 - done: remove runahead pool, expose runahead limiting (c.f. queued, held; note not done with xtriggered)
 - done: start from specified tasks (SoD)
 - some smaller stuff e.g.:
   - done: fix manual triggering of queued tasks (SoD)
   - done: inherited parameter env fix
   - NIWA end of FY Cylc and UMP project reporting and start of FY proposals  :grimacing:  

## 8.0.0 release

- **end of June?**
   - *DM: end of Sept at the **latest** for 8.0 pushing out to new users; end of Feb for default version, production ready*
- exactly what do we need to finish first?
  - [Cylc 8.0 TODO List](https://github.com/cylc/cylc-admin/wiki/Cylc-8.0-TODO-List)

## AOB?

What should HO present the UM Workshop next week?
- [Quick Summary Of Changes](https://cylc.github.io/cylc-doc/nightly/html/7-to-8/summary.html)
- Expected 8.0 release date
- What's still missing, future work

