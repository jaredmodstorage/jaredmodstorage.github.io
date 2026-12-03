---
title: "Zero Failures in a Storage AI Pilot. How Much Did You Learn?"
author: Jared Mastroianni
intended_slot: 2026-11-28 evening AI architecture
publication_destination: Jared Mastroianni personal authority site
publisher_owner: Master Personal Site Authority
canonical: https://jaredmodstorage.github.io/writing/zero-failure-ai-pilot-evidence-self-storage/
hero_image: assets/052-ai-development-ai-engineering-design-review.png
description: "A statistical and operational review for self-storage teams deciding what a zero-failure AI pilot can support."
---

# Zero Failures in a Storage AI Pilot. How Much Did You Learn?

**By Jared Mastroianni**

![Three people discuss a design around a laptop at a conference table.](assets/052-ai-development-ai-engineering-design-review.png)

*A pilot review should give operators and engineers the same evidence for a release decision. AI-generated editorial illustration.*

<!-- BODY_START -->

In a fictional self-storage portfolio, an AI tool drafts internal maintenance tickets from customer reports about damp walls and wet floors. A supervisor reviews 60 test cases. In every case, the draft preserves the difference between what a customer reported and what someone on site confirmed. The team considers switching on automatic ticket creation at more facilities.

There are two decisions in that conversation. One is whether the tool can save the supervisor some typing. The other is whether it can write a record that staff and vendors will rely on before anyone checks it. Sixty clean cases give the team a reason to keep learning. They leave enough uncertainty that I would keep the drafts under review while the team builds stronger evidence for the second decision.

The important number is the rate of a defined error that can change what someone does next. In this example, suppose a customer reports water near their unit. A draft that says a technician confirmed water entering the unit promotes a report into a finding. A district manager reading the ticket might assume the inspection already happened. That is the failure we care about, even if the rest of the ticket is correct.

## Decide what counts as a failure before testing

Write a short rule that two people can apply to the same draft. For the fictional pilot, a critical error occurs when the generated draft asserts that a finding was verified on site and the input contains no supporting site observation. A maintenance ticket can also be late, incomplete or assigned to the wrong site. Capture those issues in their own fields so the count for this test has a precise meaning.

Select the unit you want to measure. If the decision concerns the first draft a supervisor sees for a new incident, count one eligible first draft per distinct incident. Follow the same intake rules you plan to use in the field. If a case contains two unsupported verification statements, mark that case once for the critical error and retain both examples for diagnosis. A reviewer who corrects the mistake has protected the operation. The original draft still failed the test.

Give abstentions, generation errors and disputed reviews their own outcomes. A draft that says the available information is insufficient can be appropriate. A test that counts every abstention as a clean pass can reward a tool that offers very little help. Retain all eligible incidents in the case ledger and report the number with a draft, an abstention, a technical error or an unresolved review. State which outcomes feed the bound. For this example the claim is conditional on evaluable first drafts for eligible incidents. A separate coverage gate governs whether enough incidents actually receive useful drafts. Wait for material review disagreements to be resolved before deciding whether the error count is zero.

Keep input evidence and reviewer rationale attached to each case. Calibrate reviewers on a small set with known expected judgments before starting the measured test. Keep calibration examples out of the measured set. If reviewers need to establish what a report said, give them the original input alongside the draft. They need the same version of the evidence the model saw, plus any relevant source record used to score the result.

## Work out what zero can support

Suppose each trial is independent and the cases support estimating one stable failure probability for the intended population. If the failure probability is p, the probability of observing zero failures in n trials is (1 − p) raised to the power n. Set that probability to 0.05 and solve for p. The result, 1 − 0.05 raised to the power (1/n), is the exact one-sided 95% upper confidence bound when no failures are observed. NIST documents the exact binomial method and its one-sided form. [NIST Dataplot, Exact Binomial Confidence Limits](https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/exacbici.htm)

For 60 qualifying cases with zero failures, the upper bound is about 4.87%. If the underlying failure probability were at that upper bound, a run of 60 would still come back clean about once in 20 repetitions under the model. The observed rate in this fictional run is zero. The bound answers how large the underlying rate could be while remaining reasonably compatible with that result at the chosen confidence level. It describes the tested operating conditions and assumptions.

Now suppose the fictional release owner writes down a requirement of an upper bound at or below 1% for this narrowly defined error, at one-sided 95% confidence and under a fixed zero-failure plan. The smallest qualifying sample is 299 independent, representative trials with zero failures. A plan for 300 such trials would produce an upper bound of about 0.99% if all 300 passed. That is a sample planning example. Set the threshold for your workflow based on what a bad record could cost a customer, what a reviewer can catch and whether a tighter control can prevent the error outright.

Set the test size, threshold and evaluation stopping point before reading the measured results. If the plan calls for a fixed draw of eligible incidents, keep every outcome from that draw. The final number of scorable drafts may be smaller than planned, and low coverage can itself block expansion. Stop early for an operational incident when needed. If you want to make a statistical release decision at several checkpoints, use a method planned for those multiple decisions. Repeatedly looking at the data and stopping the first time a fixed-sample limit meets the target changes the procedure behind the confidence claim. When a failure occurs, preserve it. Review the cause and use a method appropriate to the observed data. After a material fix, run the changed version against fresh holdout cases.

## Count incidents and check who is missing

Five drafts from one damp-wall report can tell you whether the wording changes between runs. They share one underlying incident and the same opportunity for ambiguity. Keep those repeats as a robustness exercise. Even 300 outputs drawn from 60 incidents leave just 60 incident units before looking at dependence across the incidents themselves.

Look upstream before deciding what is independent. A storm can trigger near-identical reports at one site over two shifts. One form can produce several communications because a customer calls after submitting it online. Several sites may use the same local template. A distinct ticket number alone is weak evidence that the observation is independent. Keep a grouping identifier for related reports. If the resulting clustering matters, use an analysis designed for the sampling arrangement or withhold the simple numerical bound. Arbitrarily dividing a raw count by a guessed factor gives the operator another number with no clear interpretation.

Choose the intended use population directly. If the first expansion covers only typed messages reviewed during staffed hours, those cases belong in scope. If the next expansion adds transcribed calls or another language, audit that population before making the same claim. Cases with conflicting follow-up, unusable photos or uncertain staff verification belong in a deliberate challenge set. That set can uncover serious gaps. To estimate a field failure rate, use a separate probability sample or a defensible design that reflects the population named in the release. NIST’s Generative AI Profile recommends documenting limits to generalizability and cautions against relying on narrow assessments to infer wider performance. [NIST AI 600-1, Measure 2.5](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf#page=35)

Record the build that produced each draft. Capture the model identifier, prompt version, intake mapping, source version and reviewer rubric. If you change how notes from the site enter the prompt, a result from the earlier path may no longer support the same decision. Freeze the release candidate, and decide which material changes require fresh evidence. A large sample from a different version answers yesterday’s question.

## Put the release decision where the work happens

I would put the control in the maintenance record. Let the model propose a short summary and suggest a category. Keep on-site verification as its own structured field, with an authorized person or workflow and a supporting observation. A draft cannot set that field. Give the supervisor a view of the original report when it is time to approve or edit. Make sure the work order seen by the dispatcher or vendor distinguishes a reported problem from an observed condition. An ambiguous heading can undo a carefully designed intake form.

Where volume is low, keeping a person in the release path may be the right long-term design. The model works on the copy and the employee owns the record. If the team wants to expand an unreviewed path, it should establish that the authorized verification field remains protected, the draft cannot masquerade as an inspection in downstream views and the evidence meets the agreed release threshold for the requested scope. Check those controls in the actual workflow. The confidence bound measures the specific failure in the tested build. It cannot prove the publication rules or staff handoff work.

Before expanding, try the full path with a deliberately wrong draft in a test workflow. Have a supervisor reject the unsupported verification and check what an employee on the next shift can see. Then leave the draft untouched and verify that it cannot enter the dispatcher's queue as a confirmed finding. Test whether an approved correction reaches the copy used for the next assignment. These exercises test what happens when the model fails, including cases a probability sample might never contain. Record their results separately from the measured pilot.

Test a way to narrow or pause the feature when the field experience changes. In the fictional pilot, one newly confirmed critical error would keep the affected path under manual review while the team inspects the ticket and any downstream copies. Name the role with authority to pause and the role that corrects the record. For production monitoring, retain every reported critical error and run a planned audit of apparently clean drafts. Otherwise the monitoring record will mostly reflect what someone noticed on a busy shift. Keep monitoring counts distinct from the original release sample.

## Use the pilot review card at the release meeting

Bring the **Zero-Failure Pilot Review Card**, the case ledger and a copy of the actual supervisor screen. Write the requested release in one sentence. The card walks through the counted event, coverage and independence, then checks whether the upper bound supports that request. If the proposed change would remove a person from the workflow, make someone explain what a wrong draft can cause before staff see it. Follow the fictional sample-size calculation once and use the same decision sequence for your own cases.

I would ask the operations lead to sign for the workflow and the evaluation owner to sign for the evidence. If the cases came from too narrow a slice, keep the pilot limited to that slice, gather new evidence or design out the risky action. Preserve the limits in the release record where a future team can find them. The person changing a routing rule six months later should be able to see which decision the evidence actually supported.

A clean test run is worth recording. Write down the number of real opportunities the test gave the system to fail, what was in scope, and what is still subject to review. That gives the next operator grounds to trust a maintenance ticket and a clear place to look when the underlying report changes.

<!-- BODY_END -->
