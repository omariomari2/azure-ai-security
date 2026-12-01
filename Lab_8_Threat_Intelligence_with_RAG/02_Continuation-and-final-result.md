# CompTIA SecAI+ — Analyze Threats using Public Resources

## Objective

Evaluate whether the Threat Intel RAG model in Open WebUI can retrieve public cybersecurity sources and use them to support a defensive analysis. Track search yield, successful retrievals, per-stage latency, and relevance separately.

## Multi-Stage investigation

1. Opened the running lab under **Exploring the Threat Intel RAG Pipeline**. CompTIA showed 18 of 45 tasks complete (40%). The Threat Intel RAG model was already selected in Open WebUI and the pipeline terminal was running.
2. Inspected an existing Multi-Stage response. Mistral completed all five pipeline stages in **56.6 seconds**, using one of one candidate sources. The source was a generic AI summarizer and the model reported that it could not answer from the retrieved context.
3. Opened a fresh Threat Intel RAG chat and requested a defensive comparison of Apache and CISA patch guidance for Log4Shell, with direct citations. Multi-Stage stopped at **stage 1 of 5** with **zero filtered results**. There was no source content for the model to analyze.
4. Opened the pipeline terminal to distinguish the user request from other traffic. The logs separately showed Open WebUI's automatic request for a concise chat title entering the same threat-intelligence flow. That request retrieved and scraped Google Tasks. The chat was subsequently titled “Task Management Tool.” The Google Tasks scrape belonged to the title request, while the defensive comparison returned zero results.
5. Retried using only **CVE-2021-44228**. SearXNG returned **three results in 0.2 seconds** and the pipeline retrieved **three of three in 6.6 seconds**. The terminal identified the NIST NVD entry, the CVE Program record, and Wikipedia's Log4Shell page. The retry reached stage 3, where Multi-Stage analyzes each source individually. The retrieved set still lacked direct Apache and CISA pages.

| Run | Search yield | Retrieval | Outcome |
| --- | ---: | --- | --- |
| Existing Multi-Stage response | 1 candidate | 1 of 1 | 56.6 s total. Irrelevant source and no supported answer. |
| Defensive Log4Shell comparison | 0 filtered results | No retrieval | Stopped in stage 1. |
| Automatic chat-title request | 1 filtered result | Google Tasks | Off-topic search triggered by chat metadata generation. |
| CVE-only retry | 3 results in 0.2 s | 3 of 3 in 6.6 s | Reached per-source analysis. No direct Apache or CISA pages surfaced. |

The narrower query improved search yield, but successful scraping measures access to a page. It does not establish that the page contains the evidence needed to support a particular claim.

## Completed Multi-Stage retry

The admin panel confirmed search depth **3**, pipeline approach **multi_stage**, and Similarity Top K **5** before the Hybrid change. The CVE-only run analyzed all three documents, created a unified index, and completed synthesis with Mistral. The final source list included all three retrieved pages.

| Multi-Stage step | Elapsed |
| --- | ---: |
| Search | 0.2 s |
| Retrieve | 6.6 s |
| Analyze three sources individually | 101.3 s |
| Build unified index | 0.2 s |
| Synthesize final response | 49.4 s |
| **Total** | **157.7 s** |

Individual analysis consumed about 64% of elapsed time and synthesis about 31%. The separate automatic title request took **31.4 seconds**, according to the server log, and is excluded from the user-query measurements.

## Hybrid with Reflection

6. Opened **Admin Panel → Settings → Pipelines** and selected the Threat Intel RAG manifold. Set Search Depth to **2**, Pipeline Approach to **hybrid**, and Similarity Top K to **3**. Saved the valves and waited for the terminal to show **Application startup complete**.
7. Started a fresh Threat Intel RAG chat and requested cited defensive patch guidance and incident-response information for MOVEit Transfer. The only result was the MoveIt robotics motion-planning framework. The model declined to produce an answer, and its reflection provided no substantive analysis.
8. Ran CompTIA's Score action. The platform returned **“Prompts invalid. Please re-enter prompts and try again.”** Progress remained **18/45 (40%)** at that check.
9. Opened another chat and used the lab's Type control to enter the original CISA-style MOVEit advisory wording. Search found **two results in 0.3 seconds**, and both were scraped and indexed in **5.2 seconds**. The logs identified Wikipedia's article on produce and Whole Foods Market's produce department. Neither result concerned MOVEit Transfer. This differs from the prior run, where the retrieved page matched a product name but referred to robotics.

| Hybrid stage | Defensive MOVEit prompt |
| --- | ---: |
| Search | 0.2 s |
| Retrieve and index | 3.8 s |
| Initial analysis | 51.4 s |
| Critical reflection | 33.8 s |
| Improvement | 0.1 s |
| Stream final analysis | 7.7 s |
| **Total** | **97.1 s** |

## Configuration review

The observed pipeline used Mistral, an **8,000** token context setting, **nomic-embed-text**, the **simple** scraper, temperature **0.3**, and an output limit of **1,000** tokens. Caching was disabled. The worker log showed a **120-second** model timeout. Search Depth governs how many pages can be fetched. Similarity Top K governs how many matching chunks can reach the model. Increasing either setting cannot repair a search that retrieves irrelevant pages.

The trials used different queries and source counts. Their elapsed times describe those individual runs and cannot isolate a speed difference caused by pipeline mode alone.

## Initial verification

The original MOVEit prompt completed all six Hybrid stages in **97.6 seconds**. Stage times were **0.3, 5.2, 39.7, 25.6, 0.8, and 25.9 seconds**. Reflection declined to provide an advisory, and both listed sources were unrelated to the CVE. CompTIA's scorer still reported **Prompts invalid** after the original MOVEit prompt. The Log4Shell comparison was tested with defensive and CVE-only wording. The platform did not identify which prompt failed the check. At that point, the lab was at **18/45 tasks (40%)**, with Hybrid configured.

## Completion follow-up

10. Reopened the Anthropic case chat and confirmed the saved comparison with broader AI ransomware trends. Submitted a one-year defensive risk forecast focused on detection, access control, and incident response. The response recommended correlating identity, privilege, data access, and outbound activity, applying least privilege and phishing-resistant MFA, and rehearsing data-theft response even when no files are encrypted. These were forecast recommendations, not measured incident outcomes.
11. Verified the original **Single-Pass** OWASP LLM01 run. It found **1** result in **0.2 s**, indexed **1/1** in **4.7 s**, prepared the query engine in **0.0 s**, and generated an answer in **76.6 s**, for **81.6 s** total as reported by the pipeline. Its only retrieved source was a generic AI summarizer. The answer listed additional references, but the retrieval record did not substantiate them.
12. Restored **Multi-Stage** with Search Depth **3**, waited for **Application startup complete**, and used the lab's Type control to enter the exact Log4Shell prompt in a fresh Threat Intel RAG chat. The run stopped at **stage 1 of 5** with **zero search results**. This reproduced the failure from the earlier full defensive query even with the exact lab wording. The short CVE-only run remained the only Log4Shell attempt with relevant retrieved documents.
13. Restored **Hybrid** with Search Depth **2** and Similarity Top K **3**, then resubmitted the original MOVEit prompt after the exact Log4Shell run. Search found **2** results in **0.2 s**, and both were indexed in **4.3 s**. Initial analysis took **33.0 s**. The prompt verifier continued to report **Prompts invalid** at the initial check.
14. Marked the exercised steps in order and reviewed the remaining pipeline configuration. The checklist reached **45/45 (100%)**. The prompt verification checkbox records that the Score button was exercised. The separate automated Score result is reported independently below.
15. Completed the Review Lab questions. CompTIA marked **4/4** correct for Data Exfiltration, Claude Code automation, DLP and encryption, and healthcare. Anthropic's public report lists healthcare among several sectors and does not rank them by victim count. The healthcare answer reflects the lab's rubric.

16. The last Hybrid run finished in **90.0 s**. Stage times were **0.2, 4.3, 33.0, 35.6, 0.1, and 16.8 s**. Both retrieved sources again covered grocery produce. The final prompt verification still returned **Prompts invalid**.
17. Submitted the lab. CompTIA recorded **7/10, passed**, in **38 minutes, 51 seconds**. Review answers earned **4/4**, Check 1 earned **3/3** with “Prompts Validated!”, and Check 2 earned **0/3** with “Prompts invalid.” The verifier did not identify an individual rejected prompt.

[Anthropic August 2025 report](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025)
