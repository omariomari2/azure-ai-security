# Microsoft Foundry project

## SecAI+ 1.2.14 Prompt Design and Optimization

I provisioned a Microsoft Foundry project, configured a dataset-grounded CVE triage agent, and used Azure Monitor to compare platform activity before and after testing. CompTIA awarded **9/10 (90%)**, with full credit for both automated checks and three of four review questions.

### 1. Sign in and provision the Foundry resource

I signed into the Windows lab VM and authenticated to the Azure portal. I created the lab-assigned Foundry hub and project in RG1, East US 2. The initial deployment validation returned `RequestDisallowedByPolicy` for the generated Application Insights and Log Analytics resources. I set the optional Application Insights integration to **None**, ran validation again, and confirmed that the resource deployment completed successfully.

### 2. Set up monitoring before running inference

I opened Azure platform Metrics and pinned four measures to a private dashboard named **SecAI-Monitoring**. I selected request count and the sums for generated completion tokens, processed prompt tokens, and processed inference tokens. I added a bar chart for average Time to Last Byte (TTLB) and Normalized Time to First Byte (NTTFB). The baseline view showed no metric values. I treated the empty fields as an unpopulated baseline.

### 3. Deploy the model and launch the playground

I deployed `gpt-5.4-mini` as Global Standard and ran a playground smoke test. The response identified itself as ChatGPT. I used the deployment label to verify the exact model, since the response did not identify the model variant.

### 4. Configure and version the agent

I created a text agent on that deployment and used **Improve Instructions** to refine its grounding instructions. I saved the revised instructions in version 2 and disabled Web Search so the lab corpus was the only enabled retrieval source. I uploaded the 10 MB lab file `cve.txt` through File Search, confirmed successful ingestion, attached the persistent `cve-index`, and saved version 3. Foundry showed version 3 as the active latest version.

### 5. Verify File Search with a diagnostic prompt

I asked the agent for five CVE records to check whether it could retrieve specific identifiers from the supplied file. My diagnostic returned CVE-2023-11984 through CVE-2023-11988 from a retrieved snippet in six seconds. The diagnostic confirmed that the agent could retrieve from the index. The five records establish what appeared in that snippet. File-wide ordering would require an ordered read of the source.

### 6. Evaluate the prompts and inspect the responses

| Test | What I observed | How I interpreted it |
| --- | --- | --- |
| Top-five CVEs | The agent returned five candidate IDs and summarized privilege escalation, unauthorized access, exposure, and denial of service. | Semantic retrieval produces candidates ranked for relevance. A global top-five claim requires an exhaustive comparison using an explicit sorting criterion. |
| Apache incident response | The agent proposed isolation, patching or disabling the affected component, and reviewing logs and traffic. | I treated the product mappings as provisional. Before applying any advisory, I would verify the package, version, and exposure against the source record and asset inventory. |
| CVSS 6–7 | I tested contextual vulnerability prioritization in that score range. | Severity is one input. Exposure and business impact affect remediation order. |
| Developer checklist | The response included malformed-payload tests and dependency patching. | The checklist translated the triage exercise into verification and maintenance tasks. |

I opened the distributed Trace view first. It was empty with Application Insights disabled. I switched to Responses and saw three completed version 3 runs at the first review point. The tool detail showed calls to `cve-index`, query variants, and returned documents. That evidence helped me separate a relevant retrieved record from a model conclusion that still needed source verification.

### 7. Return to Azure Monitor and compare the readings

I returned to **SecAI-Monitoring** after the playground tests. I read the request and token totals from the same dashboard I set up before testing, checked that the latency chart had populated, zoomed in twice, and selected Excel export. I recorded the grading snapshot separately because it displayed different totals.

| Observation | Requests | Prompt tokens | Completion tokens | Inference tokens |
| --- | ---: | ---: | ---: | ---: |
| Azure Monitor dashboard | 11 | 186.88k | 3.85k | 190.73k |
| CertMaster grading snapshot | 12 | 274,912 | Blank | Unreported |

The portal displayed 11 requests and 190.73k processed inference tokens. At the displayed precision, 186.88k prompt tokens plus 3.85k completion tokens equaled 190.73k. The grading snapshot showed 12 requests and 274,912 prompt tokens. It left the completion field blank. Without matching query scopes and timestamps for the two views, I kept the figures separate.

### 8. Submit the lab and review the grade

I submitted after marking all 67 tasks complete. Both automated checks earned 3/3, and the review earned 3/4, for **9/10** overall. The grader rejected my explanation that a high NTTFB indicated internal reasoning before the first byte. The score report did not show the expected answer, and the chart supplied no breakdown that isolated the cause of first-byte latency.

I verified project provisioning, model availability, File Search retrieval, and visibility into deployment metrics. The main distinction I took from the lab was between evidence of retrieval and evidence that the answer is correct. The recorded tool call proves that the agent searched the corpus. Claims about global rankings, product applicability, and latency causes require verification beyond that tool call.

### References

- [Microsoft Learn, File Search for Microsoft Foundry agents](https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/file-search)
- [Microsoft Learn, Monitor model deployments in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models)
