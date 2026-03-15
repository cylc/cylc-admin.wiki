This is an attempt to gather high-level areas for future developments in Cylc, not to list specific development activities individually.

We could do with meeting to discuss the possible developments within these areas, gauge buy-in, relative priorities, quick wins vs epic developments, etc.

We don't have much time in meetings, so I suggest someone makes and shares notes in advance so we can proceed rapidly with the time we have.

## 1. Data driven workflows
Topics pertaining to how inputs/outputs are defined and exchanged between tasks/workflows.

**Context:** As workflow and suite (i.e, "suite" a collection of inter-dependent workflows) complexity increases, the matter of interfaces increases in priority. There is a growing emphasis on data provenance, traceability and observability, all problems which are hard to resolve at present due to poor visibility of data flow within and between Cylc workflows. Data driven paradigms also have benefit to workflow developers and allow for more decoupled workflows.

**Action:** There are several things we can do to formalise inputs/outputs in Cylc and facilitate the exchange of metadata (whilst continuing to offer existing paradigms of course).

## 2. Cloud deployment patterns
Topics pertaining to reducing the barriers to the deployment of Cylc into cloud environments.

**Context:** The cloud has subtly re-defined many aspects of deployment. Cylc doesn't always naturally fit the patterns that cloud engineers are used to which can cause friction (round pegs and square holes).

**Action:** There are several ways (both big and small) in which we can reduce this friction. There may also be ways in which we can reduce the cost of Cylc deployments. Ultimately, it would be brilliant if we could get to the point where we are able to offer a Cylc cloud platform as a configuration (e.g, Helm chart of whatnot) that others could easily modify and deploy.

## 3. CD for Cylc workflows

Providing tooling for the continuous deployment of Cylc workflows and reducing barriers to the automation of workflow lifecycle events.

**Context:** There has been a long-term trend away from operator-lead deployment, towards continually deployed systems with dev-opps overseers. This is the paradigm that many teams approaching Cylc will be expecting, however, Cylc is reliant on manual interventions and does not provide the right guarantees for these purposes. This generates friction and forces teams to develop extensive pipelines to "puppet" Cylc (i.e, orchestrating the orchestrator).

**Action:** Provide tooling within Cylc to manage workflow lifecycle and ensure important operations (namely graph changes) can be actioned in an automated manner.

## 4. Observability
Topics pertaining to improving the observability of Cylc tasks/workflows/suites/deployments.

**Context:** Similar to (1), complexity is going up which means observability is going up, both in importance and also abstraction (e.g, observability within one workflow vs observability within one "suite" of workflows, vs observability within one site). There is a great wealth of mature tooling for observability and telemetry. The "Analysis View" and "Cylc Profiler" also fit this topic which may extend to things like workflow optimisation and cost analysis.

**Action:** Consider how Cylc should integrate with observability tooling (e.g, consider offering Prometheus / Open Telemetry / whatever endpoints?) and how telemetry could be exposed within Cylc tooling (e.g, Grafana on the GUI dashboard?).

## 5. Jupyter integration
Topics pertaining to the integration of Cylc with the Jupyter ecosystem.

**Context:** Jupyter is rapidly evolving, in a couple of cases, we have fallen a step behind them. The question of how to integrate Jupyter Lab / Cylc GUI has yet to be solved. Jupyter provides a lot of power and some very attractive possibilities which we are yet to truly exploit.

**Action:** Play catch-up as needed and improve the inter-operability of Cylc / Jupyter Lab.

## 6. Multi-user access
Topics around how groups of users interact with Cylc workflows.

**Context:** A long running matter, much of the fundamentals are in place now, but there are still some things outstanding.

**Action:** Continuing effort in this area.

## 7. Workflow documentation
Topics pertaining to how we document tasks, families and workflows and how we provide access to this documentation.

**Context:** Workflow documentation has historically been a weakness of Cylc forcing sites to develop external solutions or just live-without, however, we are now in a good position to push this forward with a native Cylc solution.

**Action:** Develop in-GUI and Spinx documentation functionalities for Cylc workflows.

## 8. Offline data
Expanding the GUI view beyond the n-window and extracting data from stopped workflows.

**Context:** The n-window is restrictive and not the best solution for many use cases. Cylc Review is there to mop up the things the GUI can't do, but this isn't the situation we want long-term.

**Action:** Develop an alternative windowing system, generate an SQL backend allowing the UIS to front "offline" data and develop any required robustness / performance enhancements required for the GUI to handle this influx of data.

## 9. Plugin infrastructure

Topics pertaining to Cylc plugins (including main-loop, xtriggers, workflow configuration tools, etc).

**Context:** Plugins are a key tool to boosting the functionality and integration of Cylc without necessarily having to provide all of the development effort ourselves. We have a small set of plugin hard-points, many use cases require the development (and documentation!) of further interfaces. We could also do with some standardisation as some plugins are loaded via entry-points, others are loaded via FS locations, some via either/both. Questions to be answered such as how do we bundle plugins with workflows, and how do we define plugin inter-dependence (required initially for workflow configuration plugins).

**Action:** Develop new plugin interfaces, standardise plugins better and provide more comprehensive documentation to plugin developers.

## 10. UX

Topics pertaining to GUI / Tui.

**Context:** Obvious.

**Actions:** Continued development, dur!

## 11. Stability, performance and caveats

Topics pertaining to ongoing maintenance and robustness improvements.

**Context (performance):** Cylc has certain scaling limits, on the scheduler, UIS and GUI respectively. Some of these limits are pain points already, others will become pain points as we start to receive offline data in the GUI and as workflow complexity continue to increase.

**Context (caveats):** Many Cylc interventions come with caveats making it hard to provide generic instructions. Some of these are things we can iron out. Previous work such as group-trigger has gone a long way in this regard, but there are matters remaining.

**Context (robustness):** Improving the robustness of Cylc from the perspective of workflows (crash tolerance, etc), and workflow deployments (Cylc server management, FS stability, DB issues, etc).

**Context (SoD):** SoD migration has involved a lot of re-jigging, especially in the interventions which had to change drastically to continue to support Cylc 7 use cases. We are mostly there now, but there are some lingering matters left in the woodwork.

**Action:** A few issues already in the pipelines, some interventions may need discussion, ongoing profiling and optimisation, etc.