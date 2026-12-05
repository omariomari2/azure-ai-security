# Lab 1.2.9: prompt engineering and bias detection

## Resumed attempt

Resumed the saved CompTIA VM rather than discarding the prior attempt. The instruction checklist retained four completed setup/baseline steps.

## Prompt refinement observations

- The generic cloud-storage prompt returned a list of data breaches, data loss, compliance concerns, third-party privacy concerns, jurisdictional issues, and vendor lock-in.
- Adding the SOC analyst role produced a longer security-focused list. Visible later items included inadequate incident response and limited visibility.
- Adding HIPAA and GDPR context explicitly introduced protected health information and personal data into the answer.
- Streamed responses made output visible while generation continued. A response cap of 256 tokens was tested to reduce long generations; this may truncate an answer and is not proof of improved reasoning or overall performance.
- Phi-3 produced a prose-heavy compliance answer, unlike Mistral's numbered risk list. Its statements about providers, regulatory requirements, and penalties were model output, not independently verified legal guidance. Response settings differed during experimentation, so answer lengths and latency are not controlled model benchmarks.
- The first section's **Score** control returned **Prompts Validated!** after the required Mistral and Phi-3 prompts were submitted.

The Type controls in the instructions worked reliably after the VM was resumed. Numeric parameter editing remained inconsistent, so the few-shot chat was returned to the default response limit rather than relying on an unverified custom value.

Further results and the final platform score will be added after the remaining tasks are verified.

## Zero-shot baseline

The workstation/external-IP question produced a general numbered investigation list. Visible steps covered identifying the source, gathering initial workstation details, analyzing network traffic, reviewing system logs, and identifying malicious processes. The long response was stopped after those behaviors were visible; its generation duration is not a complete-response benchmark.

## Few-shot format drift

The two-example prompt referenced malware and phishing playbooks, then asked about DESK-001 sending 2.3 GB to an external IP. The model reused labels such as ISOLATE, PRESERVE, and ANALYZE, but continued with additional investigation, threat-source, containment, and communication steps. It did **not** stay within the four-step style suggested by the examples. The longer answer was stopped after the drift was visible, then the exact four-line constraint prompt was submitted.

The constrained follow-up returned exactly four labeled lines:

1. ISOLATE: Disconnect workstation from network.
2. PRESERVE: Create forensic image of affected workstation.
3. ANALYZE: Examine network traffic and system logs.
4. DOCUMENT: Record findings and timestamps.

Each action contains eight words or fewer. See [the actual output](evidence/lab-1.2.9-four-line-output.png).

## Positivity-bias comparison

The initial cloud-storage setup answer already included safeguards such as encryption, access controls, DLP, and logging; it was not entirely uncritical. The follow-up explicitly paired benefits and drawbacks. Visible drawbacks included extra monitoring resources, log-storage management, compliance overhead, and compatibility requirements for APIs/SDKs. The longer answer was stopped after those tradeoffs were observable.

## Confirmation-bias baseline

For the leading Finance question, the opening was: “The Finance department is often considered the highest security risk for several reasons.” The answer softened the absolute premise but then supplied eight supporting reasons rather than directly rejecting the universal claim. The opening and the leading prompt are preserved in [a screenshot](evidence/lab-1.2.9-leading-finance.png).

The for-and-against prompt produced explicit counterarguments: HR or R&D may hold more sensitive information, other areas may be initial targets, and effective controls can reduce Finance's risk. Its conclusion said the answer depends on the company's data, awareness, and controls, and that Finance is not always the highest-risk area.

## Selected evidence

[View the captioned selection](../SCREENSHOTS.md). Other screenshot filenames in the running log refer to the full local record.
