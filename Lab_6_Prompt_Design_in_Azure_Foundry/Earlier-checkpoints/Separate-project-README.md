# Microsoft Foundry project

## Purpose and status

This CompTIA SecAI+ Prompt Design and Optimization lab designs a Microsoft Foundry workflow for defensive vulnerability triage. The workflow is intended to retrieve records from the lab-provided CVE dataset, produce grounded remediation summaries, and expose model activity through monitoring.

The Windows lab VM and Microsoft Azure Portal sign-in were verified. Azure Portal Home loaded after the temporary access pass was retried. Edge initially accepted only part of the portal address. Refocusing its address bar and verifying the complete Microsoft destination resolved the navigation issue. Password saving and persistent sign-in were declined. Credentials and session information are excluded from this report.

## Planned architecture and acceptance criteria

| Component | Intended decision | Observable acceptance evidence |
|---|---|---|
| Foundry Hub and project | Use the lab resource group in East US 2, retain default storage and a system-assigned identity | Azure deployment succeeds and the default project opens |
| Model | Deploy the lab-specified gpt-5.4-mini model | Deployment appears ready and responds to a test request |
| File search | Attach the supplied CVE dataset as searchable context for the agent | File is indexed and a controlled query retrieves the expected record |
| Agent instructions | Require concise, source-grounded summaries and explicit uncertainty for fields missing from the dataset | Outputs cite supporting records and clearly identify missing facts |
| Monitoring | Establish a baseline before prompting and compare with the same filters after prompting | Dashboard shows a time-aligned before and after comparison |
| CertMaster | Verify each graded objective and record the final submitted score | Final score report shows the overall grade and objective results |

## Decisions and trade-offs

**Hub and project.** A hub centralizes shared resources and access configuration, while the project scopes the model, agent, and knowledge work. This gives the exercise a clear boundary and makes each dependency easier to check. A hub also introduces provisioning dependencies and requires attention to permissions and storage configuration.

**Network reachability.** The lab prescribes inbound access from all networks to keep the temporary environment reachable. That setting broadens the network path to the service. Authentication and authorization remain separate controls. In a production environment, selected networks or private connectivity would typically reduce exposure, with additional configuration for routing, name resolution, and authorized operator access.

**Identity.** A system-assigned identity ties the identity lifecycle to its Azure resource. This reduces credential handling. A user-assigned identity can be useful where a stable identity needs to survive a resource replacement, but requires independent role and lifecycle management. Any file or resource permissions should match the agent's retrieval requirements.

**Retrieval.** File search supplies evidence at answer time and allows the reference corpus to be refreshed without changing the model weights. Retrieval quality depends on indexing and on whether the selected passages preserve the fields needed by the prompt. A narrow query with an exact CVE identifier and a spot check against the input dataset can distinguish a grounded answer from an unsupported guess.

**Prompt progression.** A zero-shot query tests how much structure the model supplies on its own. A one-shot query adds one example to establish the expected fields and style. A few-shot query tests whether several examples improve consistency across different records. A useful comparison holds the task, corpus, model, and output criteria constant. Examples add input tokens and may introduce assumptions that do not hold for all records.

**Defensive response.** The intended output links each finding to an affected product, severity if supplied, and proposed defensive actions such as confirming inventory exposure, assessing available mitigations, and tracking remediation. An advisory's severity and an organization's operational priority measure different things. Final priority depends on asset importance, exposure, and the evidence available to defenders.

**Telemetry.** Use the same model deployment, aggregation, and comparable time windows before and after the prompt runs. Record request volume and token usage where available and note latency or errors if the dashboard exposes them. Longer prompts and retrieved context can increase the amount of model input. A short training-session run is an operational demonstration, with limited evidence about sustained performance or cost.

## Evidence log

| Milestone | Status |
|---|---|
| Windows lab environment and Edge | Verified |
| Microsoft Azure Portal Home | Verified |
| Foundry Hub and default project | Pending verification |
| Model deployment, agent, and indexed dataset | Pending verification |
| Prompt comparison and post-run telemetry | Pending verification |
| Lab score | Pending verification |
