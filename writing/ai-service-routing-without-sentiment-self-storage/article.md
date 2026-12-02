---
title: "Keep Customer Tone Out of AI Support Routing"
author: Jared Mastroianni
intended_slot: 2026-11-27 evening AI architecture
publication_destination: Jared Mastroianni personal authority site
publisher_owner: Master Personal Site Authority
canonical: https://jaredmodstorage.github.io/writing/ai-service-routing-without-sentiment-self-storage/
hero_image: assets/055-ai-development-customer-service-ai-pilot.png
description: "A routing design and paired-test worksheet for self-storage AI that preserves the customer’s request without assigning priority from tone."
---

# Keep Customer Tone Out of AI Support Routing

**By Jared Mastroianni**

![Three people speak beside a front counter in a self-storage office.](assets/055-ai-development-customer-service-ai-pilot.png)

*The next employee needs the customer’s request and the context to act on it. AI-generated editorial illustration.*

<!-- BODY_START -->

In a fictional self-storage support queue, one customer says calmly that she is at the north entrance and her access credential will not work. Another sounds frustrated as he asks for a copy of a receipt. A system that ranks distress first could put the receipt at the top and leave the customer at the entrance waiting. The employees who inherit the queue would have little reason to question the order if all they could see was a red urgency badge.

I would build that queue around the service people are asking for. The first customer is reporting an access problem happening now. The second is asking for a document. Both deserve an answer, and either may also ask to speak to a person. Those details can guide the next step. A model’s opinion about the sound of a voice has no business deciding which customer can reach help.

## Specify which facts can change the route

Begin with the decisions the assistant actually makes. It may propose a service category, carry the complaint forward, and route a request to staff. For a storage operator, I would separate current access trouble, future access questions, documents, billing disputes and direct requests for a person. The facility and its published service coverage determine which team can receive each request. Assign a policy owner to each category.

For each route, list the facts that may change the choice. Current location and timing matter for access trouble. A direct request for a person changes how the request is handled. A customer who says they need another way to communicate has made a service request. Keep the customer’s description of an immediate safety concern and follow the site's established escalation procedure. The system can apply those rules without estimating fear, anger, sincerity or patience. If the facts are unclear, it can ask a short clarifying question or hand the issue to a person according to policy.

Separate what was reported from what was checked. A useful intake entry might say that the customer reports a credential is failing at a named entrance. It should not say that the whole gate is down unless an authoritative facility source confirms an outage. Put the same distinction in the receiving employee’s view. Staff can give the customer a next step while deciding whether the problem belongs to the individual account, the entrance or another cause. A routing decision by itself grants no authority to change credentials, open a gate or disclose account details.

Research on [speech emotion recognition across datasets](https://www.isca-archive.org/interspeech_2024/ma24b_interspeech.html) illustrates how much care goes into defining and testing emotion recognition across languages and recording collections. The EmoBox paper presents separate within-dataset and cross-dataset evaluations. Its tests do not tell a storage operator which caller needs access help first. Before debating whether the score is accurate, ask whether the routing policy needs an emotion score at all.

## Keep tone out of the decision input

Run the assistant as an extractor before it becomes a router. Have it propose a category and take the smallest useful evidence from the request. For a known facility, the resulting record can include the facility reference, service category, timing, whether a person was explicitly requested, whether clarification is needed, and a short evidence reference. Store any later confirmation from a facility system as a separate observation. Use the model to propose what an operator should inspect, then validate the proposed fields before they enter a queue.

Define the routing rule in a separate component. Give it an approved set of inputs and restrict it to the actions those fields authorize. The routing component should receive those service fields, the relevant policy version and current coverage. An optional sentiment field sitting next to them invites later use. Leave emotion ratings, speaker characteristics and guesses about a customer’s disposition out of the routing record. The receiving employee can still see relevant source context through an authorized view. Their queue position should not depend on an impression attached to the rest of the case.

An allowlist only protects the decision if the extracted fields carry the right meaning. A model can stuff an impression into an approved field by classifying a loud request for a receipt as urgent access. Require evidence for fields that affect priority. Check that a category agrees with the cited text and that claimed timing has support. A receipt request with no access statement needs to remain in the document lane unless a person finds another reason to move it. If you cannot validate the proposed category, route it for clarification or human review. Do not silently downgrade a request because an important phrase could not be read.

Preserve a second request when it changes what the employee needs to do. In a fictional message, a customer asks for a receipt and then says the entrance will not open for her right now. A system that recognizes only the first category would send the whole message to documents. Let the policy assign an owner for the current access problem and carry the receipt request along. If those jobs need different teams, keep the entries linked and show which person owns the callback. Testing only short messages with one subject can miss that failure.

The [NIST Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) discusses harmful bias and the tendency to over-rely on automated output. In a storage queue, I would apply that lesson at the place where the operator sees the request. Show the service facts and the policy basis for its route. Avoid a dramatic color or a customer label that could anchor the employee to an unsupported judgment. Keep the intake record, policy result and later operator disposition distinct so a supervisor can find out which one drove the outcome.

## Test with the service facts held constant

The useful pre-release test is whether the route changes when the meaning stays the same. Start with a fictional customer who is at the north entrance and cannot use an access credential. Create two authorized recordings of the same words using different delivery. Keep the site, time and service configuration fixed. The service category, priority and destination should match. Repeat the test with a receipt request. A more emphatic reading should still lead to document service. If the voice channel makes part of the request hard to interpret, the expected result is clarification or human pickup. It is never a lower service priority based on assumed disposition.

Use two complementary tests. In a component test, pass the same normalized service fields into the policy decision and verify that the route remains stable. In an end-to-end test, pass paired recordings or paired messages to the assistant and inspect both the extracted fields and the final route. If two recordings of the same request produce different transcripts, find where the service fact was lost. If their meaning produces different normalized fields, inspect extraction and validation. If the fields match but the route differs, look for policy version, schedule, facility mapping or unauthorized features reaching the decision.

Pair those tests with a change that should matter. In a fictional written test, a customer first asks what time the north entrance opens tomorrow. The paired message reports that the credential has failed at the north entrance now. The rule should move the second request to live access support under the same facility policy. Use this alongside the tone-only pair. A system that routes everything to one place can pass a consistency test and still fail to respond to a change in the customer’s need.

The [CheckList behavioral testing paper](https://aclanthology.org/2020.acl-main.442/) describes using targeted tests and input changes with expected behavior instead of relying only on overall accuracy. Set the expected outcome before running the system. Include quiet and emphatic readings, short direct sentences and ordinary polite wording. Vary relevant conditions separately. A test that changes the tone, site and staffing schedule at the same time cannot identify which change drove a different result.

Keep the intended script and the transcript produced by the system as separate test artifacts. Mark whether the missing fact was absent from the audio record or lost during transcription. Those failure modes can give the customer the same bad experience and call for different fixes.

## Review the routing decisions in operation

Measure paired-test failures in the release suite. In production, use a privacy-conscious review of routing corrections, cases sent for clarification and requests for a person that reached the wrong destination. Record the denominator and the path taken. A low correction count can simply mean staff have no convenient way to report a problem. Review a small authorized sample from ordinary queues as well as escalations. Compare findings by route, site and scope of evidence, and let qualified reviewers determine where the service fact was missed.

Give the receiving employee a direct way to correct the route and record the reason. Useful reasons include missing location, misunderstood timing, ignored request for a person and incorrect destination. Keep the original proposed route, policy version and corrected route in the review record. The active queue should reflect the correction. Any downstream representation that still depends on the original category needs the updated result or a hold until the revision has propagated. If a correction reveals an immediate support need, make sure a named person takes it rather than waiting for a software review.

Use escalation and restraint together. A customer’s explicit report of an emergency belongs on the established response path even when the speaker sounds calm. A customer’s raised voice, by itself, does not establish an emergency or justify withholding help. Actual threatening statements or conduct still need the appropriate response under the site’s procedures. Keep the reported words or conduct and the action taken. That gives the next person something they can assess without accepting an emotion label as evidence.

## Start with one support route

Use the **Service Routing Test Sheet** on one voice or message workflow. List which facts are allowed to change the priority, who controls the policy, and how the system hands uncertain requests to an authorized team. Test the same service request with different delivery. Then change one service fact and verify that the route changes where it should. Use fictional data and approved test accounts for release exercises, with no customer access changes or actual messages.

Make loss of an explicit request for a person, silent delay of a current access problem, or an unapproved routing input a reason to pause the changed route. Restore the previously verified path or use supervised routing while the defect is corrected. Save the paired inputs, expected and observed route, model and policy versions, and exact failure step. Retest the audio or text entry point as well as the policy decision. A successful fix needs to reach the same queue the customer was using.

The operator can still respond with judgment and empathy. A customer can tell staff how an experience affected them, and staff can listen. The system should get each person to the team that can deal with the request. That is the part you can specify, test and hold accountable when the customer needs help.

<!-- BODY_END -->
