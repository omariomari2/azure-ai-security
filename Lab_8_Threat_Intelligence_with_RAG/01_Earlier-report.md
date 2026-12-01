# SecAI+ 2.1.4 — Analyze Threats Using Public Resources

I used Open WebUI and SearXNG to examine what changes when an AI threat-intelligence answer can retrieve public sources. I started with a model-only response, asked for sources, then compared its claims with what direct search and tool-assisted search retrieved.

## 1. Establish a baseline in Open WebUI

I opened Chromium on the lab’s Ubuntu VM. It signed in to Open WebUI v0.6.13 at `localhost:3000`, where `gpt-5.6-sol` was selected. I set **Stream Chat Response** to **On** so I could see the response as it was generated.

I asked about an AI extortion case Anthropic reported in August 2025. The model attributed the case to Anthropic, said it affected at least 17 organizations, and mentioned demands above $500,000. The interface showed no retrieval evidence for that answer. I recorded those figures as model claims awaiting comparison with the primary report.

## 2. Ask the model to separate its sources

I followed up for sources. The model named an August 27 Anthropic report and provided its URL. It also mentioned a separate June study about agentic misalignment. I kept those references separate because the June study covered a different subject. I added a verification-only system instruction and asked again. The model named the August report again. Repeating the attribution showed consistency, but I still needed evidence that the model had retrieved and checked the report.

## 3. Compare direct search with tool-assisted search

I opened the lab’s SearXNG instance at `localhost:8888` and searched directly. The interface displayed about **965,000 estimated results** and a **0.3-second** search time. The visible top results covered broad AI topics from OpenAI, IBM, and Gemini. A large estimated result count told me little about relevance to the specific incident.

I enabled the SearXNG tool in the same Open WebUI conversation and resubmitted a short query about the case. I kept the conversation constant so I could examine what the tool retrieved under the existing prompt and chat context.

The terse response said the retrieval results contained no relevant Anthropic source and the site filter appeared ineffective. I then sent a more explicit research prompt requesting raw URLs. The response listed six generic links and said that none verified the incident. The Anthropic report URL from the baseline did not appear in those results. This was a retrieval relevance problem. The interface returned links, but they did not substantiate the claim I was testing.

I clicked the first score control. At that point, I had not yet seen a result for that check.

## 4. Continue with defensive analysis

I continued with mitigation and trend-analysis prompts. I skipped requests for operational attack instructions or ways to improve an attack. The lab’s forward-navigation warning stated that it would automatically check skipped items. I distinguish that checklist behavior from tasks I performed.

The mitigation response proposed **12 controls**. I focused on patching internet-facing assets, segmenting systems, limiting outbound data transfers, correlating signals in the SIEM, and isolating and testing backups. The backup recommendation addressed recovery and availability. It would not reverse the disclosure of data already taken. The response also called for least-privilege permissions on AI agents and rehearsals for incident response.

The victim analysis named four sectors but gave no counts or verified motive by sector. I treated those examples as categories mentioned in the response. The trend comparison distinguished extortion based on threatened data disclosure from ransomware based on encrypting systems. The response did not establish whether AI autonomously ran the campaign.

## 5. Start the lab’s retrieval pipeline

I opened a terminal in the lab VM, switched to `/home/labuser/pipelines`, and ran the supplied `./start.sh` script. The startup output showed that Python 3.10 and LlamaIndex dependencies were present. I treated that output as a startup checkpoint pending confirmation that Open WebUI could use the pipeline.

For the single-stage test, I queried OWASP’s LLM01 category. The pipeline logs showed Ollama running Mistral with a 120-second timeout and `nomic-embed-text` for embeddings. The run displayed four stages. Search returned **one result in 0.2 seconds**, indexing processed **one of one result in 4.7 seconds**, and the query engine reported ready in **0.0 seconds** at its displayed precision.

The answer named three mitigations: input validation, model monitoring, and secure storage. It cited OWASP generically and appeared to conflate prompt injection with model inference or internal state. I could verify that search and indexing ran. The result count and timings did not establish that the generated explanation accurately represented the source.

## 6. Change the retrieval depth and mode

I opened **Admin Settings → Pipelines** and selected the valves for `threat_intel_rag_pipeline`. The baseline configuration used depth **1** and `single_stage` mode. I saved depth **3** and `multi_stage` mode. The request returned HTTP 200, and I observed the worker restart.
