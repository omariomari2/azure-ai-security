# Examine RAG Solutions
## CompTIA SecAI+ CertMaster Live Lab 1.3.4

### Objective and experimental design

I set out to examine how retrieval configuration changes the evidence a language model can use to answer a question. I structured the lab around three comparisons: full-document context versus retrieval over chunks, the effect of chunk size, overlap, and Top-K, and the behavior of Open WebUI's built-in retrieval versus a LlamaIndex workflow. I also treated multi-document queries as a separate test of whether retrieval supplies evidence from every document needed for an answer.

### Method

The experimental method uses the prompts and documents supplied by the lab. My interpretation tracks two distinct stages. Retrieval selects source material, then the language model generates an answer using that material. I will assess retrieval by checking which passages or documents appeared in the available evidence, and I will assess generation by checking whether the answer faithfully reflected those passages. A fluent answer alone does not establish that retrieval succeeded.

| Comparison | What I varied | What I compared |
|---|---|---|
| Full document and chunk-based retrieval | How source text enters the model context | Whether the answer preserves relevant facts when the source exceeds the available context budget |
| Chunk size | Amount of source text in each retrievable unit | Whether the returned passage contains enough surrounding context to interpret the match |
| Chunk overlap | Repeated text between consecutive chunks | Whether a fact split across a boundary is recovered and whether repeated passages consume retrieval slots |
| Top-K | Number of chunks returned for a query | Whether additional chunks contribute distinct evidence or add noise |
| Open WebUI and LlamaIndex | Retrieval workflow | Whether the same question surfaces the same supporting evidence |
| Multi-document queries | Number of sources needed to answer | Whether the answer cites or reflects evidence from every relevant source |

I interpret a setting change as an isolated effect only when the comparison holds the query, source documents, and other relevant settings constant. If two workflows differ in embedding, indexing, filtering, or generation settings, I treat the comparison as an end-to-end observation.

### Results

I opened Open WebUI in Chromium and checked the Data collection before running a retrieval test. It already contained development.md and api-endpoints.md. I uploaded rag.md from the lab's Labfiles folder, then verified that all three documents appeared together in Data.

| File | Size shown in Open WebUI | State |
|---|---:|---|
| development.md | 21.9 KB | Already in the collection |
| api-endpoints.md | 9.1 KB | Already in the collection |
| rag.md | 6.8 KB | Uploaded and visible in the collection |

The lab opened at 0 of 55 tasks complete. The collection view confirmed that Open WebUI registered all three files.

#### Full-document retrieval

I queried rag.md with GPT-5.6-sol. The answer attributed a 2,048-token context setting to the lab source. When I followed up, it cited rag.md again and pointed to the advanced settings, with suggestions of 8,192 or more and over 16,000 tokens. Those numbers came from the model's reading of the lab material. I had no independent measurement of the model's effective context window. When I asked about the benefits using the full Data collection, the answer cited multiple files and the interface showed no context error. The first lab validator returned **Prompts Validated**.

#### Chunked retrieval

I disabled bypass and confirmed the defaults: character-based splitting, a 1,000-character chunk size, a 100-character overlap, and Top-K set to 3. I ran the same benefits query. The response listed general benefits, with no citations visible in the portion I observed. That limited view supports an observation about the displayed response, while evidence about the retrieved chunks remains pending. I then saved a 300-character chunk size and an 80-character overlap. I reingested all three files with the default character splitter and kept Top-K at 3. The benefits response cited four points: access to diverse sources, contextual answers, support for complex conversations, and retrieval precision through hybrid search and reranking. It also made an uncited point about fresh knowledge.

| Detailed Instructions query | Observed response |
|---|---|
| 300-character chunks, 80-character overlap, Top-K 3 | The response reported the heading missing. |
| Same index, Top-K 10 | The response returned two OAuth steps. |
| rag.md reingested at 1,500 characters with 150-character overlap, Top-K 10 | The response returned 13 setup steps. |

The first two runs held the index constant, so I could compare how retrieval depth affected answer coverage. The last run changed both the chunk size and the overlap for rag.md, so the gain in reported steps cannot be attributed to either setting alone. These counts describe what the model returned. The second lab validator returned **Prompts Validated**.

#### LlamaIndex pipeline

The VM clipboard was unavailable, so I used cp to copy systems_ops_overview.docx into ~/pipelines/pipelines/data. I started the supplied ./start.sh from ~/pipelines. Uvicorn started on port 9099 with the BAAI/bge-base-en-v1.5 embedding model. I refreshed Open WebUI and verified that llamaindex_pipeline appeared in the model picker.

The lab's generic overview prompt returned information about Structureality's marketing and virtual worlds. I opened systems_ops_overview.docx and checked it against that response. Those topics did not match the systems overview. The pipeline directory already contained Website_content.docx, which I left in place. Its presence and the wording of the answer suggest that retrieval favored website content. I did not independently trace the response to an exact chunk.

I followed up with "Summarize the Systems and Operations Overview." The answer described Kubernetes, PostgreSQL and object storage, and bastion access and single sign-on. I checked those details against systems_ops_overview.docx. The targeted wording recovered facts from the intended document in a directory that held content about two different topics.

#### Cross-document consistency

I copied cloud_risk_q1_2025.docx into the pipeline data directory and confirmed that it appeared alongside systems_ops_overview.docx. The remote browser intercepted Ctrl+C, so I sent SIGINT to the lab's Uvicorn process on port 9099 from a second terminal and relaunched the supplied script. I opened the Q1 source in Writer to compare the model's response directly with the documents.

| Area | What the pipeline surfaced |
|---|---|
| Identity | The Q1 report describes an MFA gap for legacy database drivers. The operations overview describes an analytics-role migration. |
| Recovery | The Q1 report describes nightly backups, incomplete manual restore tests, and an undocumented recovery time objective. The operations overview describes daily full backups, point-in-time recovery, and object versioning. |
| Observability | The Q1 report describes ELK coverage that varies by namespace. The operations overview describes Prometheus, Grafana, and a Filebeat pipeline. |

The comparison recovered facts from both sources. It omitted the monthly object-storage restore drills, so an accurate summary of the main controls still left part of the recovery procedure out. I treat the differences as findings to reconcile against source scope and time, because two descriptions can refer to different services or operating periods.

#### Mitigation recommendations and questions outside the dataset

The mitigation response correctly identified log standardization. It incorrectly linked automated restore drills to the legacy-driver MFA gap and gave the impression that recommended work had already been implemented. In the source, recovery time and recovery point objectives (RTO and RPO) and automated restore drills address recovery. Driver migration addresses the MFA gap. I would verify both the control-to-risk mapping and its implementation status before using a generated recommendation in a security report.

The pipeline declined to answer both the revenue question and the question about France because the documents did not provide the information. These two responses show how the pipeline handled those specific gaps in the collection.

### Final validation

I submitted after all 55 task checkboxes were complete. The Detailed Score Report showed a passing score of **10/10**, with **4/4** on the review and **3 points each** for the two prompt validators.

### Conclusion

Top-K 10 recovered two OAuth steps from the same index that missed the heading at Top-K 3. Reingesting rag.md with larger chunks and greater overlap returned 13 setup steps at Top-K 10. Query wording also changed which source the LlamaIndex pipeline used for its answer. The source checks exposed an omitted restore drill and a mitigation mapped to the wrong risk, even though both validators passed. For defensive triage, I would review retrieved passages and verify each recommendation against its source before acting.

### Technical interpretation

Full-document context preserves adjacent detail, at the cost of consuming context in proportion to source length. Chunk-based retrieval narrows the material sent to the model, but a relevant passage can be lost at indexing, ranking, or selection. Smaller chunks can isolate a precise match. Larger chunks preserve more surrounding detail while making each retrieved unit more expensive in context. Overlap protects boundaries but can fill the Top-K results with near-duplicate chunks. Increasing Top-K can recover an omitted source while also expanding the context budget and introducing unrelated passages.

For multi-document questions, I would check each factual claim against its contributing source. A result from one document can be highly relevant and still leave a question partially answered. I would record incomplete coverage separately from incorrect synthesis so the evidence points to the stage that needs investigation.
