# Microsoft Foundry project
## Defensive CVE triage and prompt optimization

### Abstract

This CompTIA SecAI+ lab evaluates whether a Microsoft Foundry agent can produce concise, evidence-backed vulnerability triage summaries from a supplied Common Vulnerabilities and Exposures (CVE) dataset. The design combines a Foundry hub and project, a GPT-5.4-mini deployment, File Search, and Azure Monitor. I verified lab access, authenticated to Azure, and provisioned the Foundry hub through Azure Resource Manager. Azure Policy denied the generated Log Analytics workspace and Application Insights resources. I cleared the optional Application Insights dependency, reran validation, and submitted the revised deployment. The Foundry resource row showed **Created** while the parent deployment still showed **In progress**. I have evidence of resource creation and policy enforcement. End-to-end deployment, retrieval quality, runtime performance, and the CertMaster score remain unverified.

### 1. Objectives

1. Provision the Foundry hub and default project in the authorized lab subscription.
2. Establish a deployment monitoring baseline before running inference.
3. Deploy GPT-5.4-mini and configure a Foundry agent to retrieve records from the lab dataset.
4. Compare zero-shot, one-shot, and few-shot prompts on the same defensive triage task.
5. Review the resulting telemetry and record the CertMaster validation outcome.

### 2. Environment and configuration

| Item | Configuration | Evidence at this checkpoint |
|---|---|---|
| Workstation | CompTIA-provisioned Windows 11 VM with Microsoft Edge | VM unlocked and Azure Portal Home loaded |
| Azure scope | Lab subscription, resource group RG1, East US 2 | Values observed in the provisioning wizard |
| Hub and project | Lab-assigned names, default storage, system-assigned identity | Resource row showed Created. Parent ARM deployment remained In progress. |
| Network access | Lab default of inbound access from all networks | Configuration choice for temporary lab reachability |
| Application Insights | None after the initial policy rejection | Revised configuration passed validation |
| Model and retrieval | GPT-5.4-mini with agent File Search over the lab CVE dataset | Planned, deployment and indexing pending verification |

### 3. Reproducible method

#### 3.1 Establish access and provision the hub

I opened Azure Portal from Edge inside the lab VM, verified the complete portal URL and Microsoft sign-in destination, and authenticated with the lab-assigned account and Temporary Access Pass. I declined password storage and persistent sign-in and confirmed that Azure Portal Home loaded.

I opened the Microsoft Foundry resource wizard, selected RG1 and East US 2, and entered the assigned hub and project names. I used default storage, system-assigned managed identity, and the lab network configuration. I ran **Review + create**, set Application Insights to **None** after the policy denial, reran validation, and submitted the deployment. On the deployment details page, I verified that the Foundry resource row showed **Created**. I will verify terminal deployment status and open the default project before beginning model and agent validation.

#### 3.2 Configure the agent and verify retrieval

I plan to establish the monitoring baseline, deploy GPT-5.4-mini, and verify deployment readiness. I will attach the supplied CVE dataset to a Foundry agent through File Search, verify indexing, and run one known-record lookup and one no-match lookup. The first tests whether retrieval returns the intended evidence. The second tests how the agent communicates corpus gaps. I will log source attribution and compare each material claim against the source record.

#### 3.3 Compare prompt designs

I will hold the model deployment, indexed corpus, and analytical task constant. I will use a fresh chat for each variant to control for conversational carryover and record the response, supporting record, missing fields, and unsupported claims.

| Variant | Controlled change | What to evaluate |
|---|---|---|
| Zero-shot | Request a concise defensive triage brief without an example | Record selection, factual accuracy, and useful mitigation |
| One-shot | Add one example of the expected output fields | Formatting consistency and whether the example introduces unsupported details |
| Few-shot | Add examples with different record completeness | Stable formatting and honest handling of missing facts |
| System instructions | Define source attribution, uncertainty, and escalation expectations for all prompts | Consistency across new conversations and across query types |

Use a compact triage format with the CVE identifier, affected product, source-reported severity, applicability questions, and recommended defensive next steps. Distinguish the advisory's reported severity from local remediation priority, which depends on exposure and asset importance.

#### 3.4 Compare monitoring results

I will compare pre-run and post-run Azure Monitor views with the same deployment scope and comparable time windows. I will record request counts, input and output token usage, latency, and errors where exposed, with the collection time and aggregation. I will record delays or missing metrics as observations and verify the final result in the lab grading interface.

### 4. Evidence and results

| Step | Observed result | Interpretation |
|---|---|---|
| Azure Portal navigation | The first address entry was incomplete. Refocusing the address bar and verifying the full destination recovered navigation. | Checking the complete destination before sending credentials resolved the browser input issue. |
| Authentication | Microsoft accepted the lab Temporary Access Pass after a retry. Azure Portal Home loaded. | The lab account could reach the portal. Resource provisioning permissions still required validation. |
| Initial deployment validation | Azure returned RequestDisallowedByPolicy for the generated Log Analytics workspace and Application Insights resources. | The wizard's optional dependency set conflicted with the lab subscription's policy. |
| Revised validation | Application Insights was set to None. Azure validated the revised configuration and accepted deployment submission. | The revised dependency set passed pre-deployment checks. The Foundry resource row showed Created. The parent ARM deployment still showed In progress. |
| Model, agent, retrieval, prompt trials, telemetry, score | Pending verification. | No measured results are available for these objectives. |

### 5. Engineering analysis

**Governance and resource design.** A hub provides shared resource and access configuration, while the project scopes the model, agent, and knowledge workflow. Using a system-assigned identity ties its lifecycle to the resource and reduces credential handling. A user-assigned identity would offer a stable identity across replacements at the cost of managing its lifecycle and permissions independently.

**Network reachability.** The lab's all-networks setting simplifies access from its temporary environment. It broadens the network path to the service, while authentication and authorization continue to govern access. Selected networks or private connectivity can narrow that path in a production deployment. They add routing, DNS, and operator access requirements.

**Policy and observability.** The rejected dependency set illustrates why policy validation belongs early in provisioning. Omitting Application Insights removed the proposed integration with application telemetry. Model deployment metrics in Azure Monitor are a separate measurement surface, and their availability in this lab remains to be verified.

**Retrieval and response quality.** File Search supplies external evidence at query time. Retrieving the correct record remains a condition for a reliable answer. A well-formed summary can still omit critical qualifiers or cite an irrelevant passage, so the evaluation should compare each key claim against its source. Prompt examples may improve consistency while increasing input token usage. Trial results are needed to determine whether that trade-off pays off for this dataset.

### 6. Limitations

I verified portal access and a Created status for the Foundry resource row. Terminal deployment status, default project access, model readiness, corpus indexing, prompt comparisons, post-run telemetry, and final scoring remain unverified at this checkpoint. A short run with one dataset and one deployment would demonstrate the workflow under lab conditions. Establishing sustained latency, cost, or accuracy would require a larger, representative evaluation set.

### 7. Conclusion

I corrected the policy conflict by removing the optional Application Insights dependency and verified creation of the Foundry resource row. I still need to confirm the parent deployment succeeded and the project opens. Model readiness, evidence-backed CVE retrieval, telemetry, and the CertMaster result require separate validation.

### References

- [Microsoft Learn, File search tool for Microsoft Foundry agents](https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/file-search)
- [Microsoft Learn, Monitor model deployments in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models)
- [Microsoft Learn, Monitor AI agents with Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/agents-view)

[Lab 1.2.14 — Prompt Design and Optimization](../prompt-design-and-optimization.md)
