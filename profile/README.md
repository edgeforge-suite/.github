# EdgeForge Suite

Replacing an application starts with the systems that depend on it. Review the
APIs, files, tables or messages those systems expect in **Studio**. The **Engine**
generates a standalone Spring Boot project from one reviewed application
definition using deterministic rules. Your team supplies the business logic and
access rules and owns deployment, migration and cutover.

- **Try a generated app locally:** run the [Engine quickstart](https://github.com/edgeforge-suite/EdgeForge/blob/main/docs/quickstart.md) to create a workspace and an item.
- **See how contracts become an app:** open the [illustrated Studio Guide](https://edgeforgesuite.com/guide/) to inspect and run the synthetic Account sample.
- **Evaluate a use case:** the [Suite website](https://edgeforgesuite.com/) explains what you receive, what your team owns and which applications fit.
- **Contribute or report a problem.** Choose the repository below that owns the change and follow its `CONTRIBUTING.md`. For a suspected vulnerability, use the private reporting instructions in its `SECURITY.md`.

| Repository | Role |
| --- | --- |
| [Engine](https://github.com/edgeforge-suite/EdgeForge) | Generates the application from a reviewed definition. Run it from the CLI or as a local MCP server. |
| [Studio](https://github.com/edgeforge-suite/EdgeForgeStudio) | Provides the review UI, exports the definition and invokes the Engine. |
| [Knowledge Server](https://github.com/edgeforge-suite/EdgeForgeKnowledgeServer) | Optional local document search and evidence-backed suggestions for Studio. Knowledge Assist is off by default. |

EdgeForge is available as [Apache-2.0 source](https://github.com/edgeforge-suite/EdgeForge/releases/tag/v5.0.0).
The Suite uses no LLM. Generated applications run independently of EdgeForge.
