## Cylc 7

Problems?

## Cylc 8

### UI

* GScan Deltas <https://github.com/cylc/cylc-ui/pull/543>
  - pending workflow rename/move/remove GraphQL delta
  - (and viewing source workflows?)
  - gscan performance: wait for deltas to be in
  - and erroneous workflow added deltas
* Hierarchical GScan <https://github.com/cylc/cylc-ui/pull/502>
  - pending GScan deltas :point_up: 
* Table view status <https://github.com/cylc/cylc-ui/issues/631>

### Packaging

* proposal: meta-package <https://github.com/cylc/cylc-flow/pull/4158>
  - use conda environment.yml files (examples of different recipes for  different site needs: spawners, authenticators etc.)
  - may need to rename cylc-flow back to cylc, but think through the implications!  (before 8.0!!)
  - (conda outputs PR done)
* close Packaging end-game issue?
   <https://github.com/cylc/cylc-admin/issues/27>

### Documentation
* things that don't work as expected, e.g. `cylc hold`
  - 2-column comparison of how to do X in Cylc 7
* terminology: time to completely excise "suite"
* see also glossary (OS) on cylc-doc

### 8.0b1 release?
  - content: minimal authorisation, ...?
    - (cylc install; logging of shutdown)

* Priorities pre-8.0.0:
  1. bug fixes
  2. deployment testing
  3. cross-user and authorization - fine-grained via graphql middle-ware; in-progress MH
  4. performance testing
  5. basic graph and static vis
  6. edit-run (CLI and UI) - prob broadcast
  7. documentation
  8. task hold!
    
### Other

* GH actions DNS problems
  - 2 different DNS configs for GHA runners, only one is compat with cylc! (`socket.gethostbyname()`??) - (also problem with MacOS - the way that python socket lib binds to the BSD system socket module) ... can we stop using that, post platforms - OS to take a look. 

## Next meeting

- 1st Wednesday of May?


