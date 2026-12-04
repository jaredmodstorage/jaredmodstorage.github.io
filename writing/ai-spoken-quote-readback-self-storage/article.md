---
title: "The Quote Is Correct. What Did the Storage AI Say?"
author: Jared Mastroianni
intended_slot: 2026-11-29 evening AI architecture
publication_destination: Jared Mastroianni personal authority site
publisher_owner: Master Personal Site Authority
canonical: https://jaredmodstorage.github.io/writing/ai-spoken-quote-readback-self-storage/
hero_image: assets/051-ai-development-ai-product-discovery-workshop.png
description: "An architecture and listening test for storage operators who need AI phone quotes to preserve prices, conditions and deadlines."
---

# The Quote Is Correct. What Did the Storage AI Say?

**By Jared Mastroianni**

![Four people talk beside a counter inside a storage facility.](assets/051-ai-development-ai-product-discovery-workshop.png)

*Staff who answer customer questions can help define what a caller needs to hear in a quote. AI-generated editorial illustration.*

<!-- BODY_START -->

In a fictional self-storage portfolio, the quote service returns forty-nine dollars and fifty cents in rent for the first billing period, eighty-nine dollars and fifty cents every month afterward under the quoted terms, and a fifteen-dollar one-time administration fee. The phone assistant starts with the introductory rent. The caller interrupts to ask how long it lasts. When the assistant resumes, it reads the recurring amount and moves straight to the next question. The caller never hears when the recurring rate takes effect.

The pricing team can open the quote and show every term. The engineering team can pull up a complete script. The employee who takes the next call hears a customer asking why the price changed. Each person is looking at a different part of what happened. The business needs a way to check the terms that actually made it onto the call.

I would give the voice team a release test that starts with the approved quote and ends with someone listening on a phone. Compare the numbers, the conditions that give each number meaning and the parts the caller could have heard before an interruption. Test whether a person can get a clear repeat or reach an employee who can see the same quote. A convincing voice can be useful. The customer still needs to know what they are being offered.

## Give the assistant an approved quote to read

Have an authoritative quote service or approved operating workflow supply the commercial terms. Use a stable quote ID and version. Record the facility and offer, the currency, every required amount, what each charge is for, its frequency and the condition that activates it. Keep expiration as a precise timestamp with the applicable time zone and capture the source of the quote. Use the same version for any readback, staff handoff or approved written confirmation.

Model output can identify the question or choose among approved ways to explain it. Give the quote renderer typed values from the quote service. Use integer minor units where the currency and system support them, and spell out the billing period and the one-time or recurring nature of a fee. A bare number has no place in the voice interface. If the quote service supplies an amount due today, use the amount tagged for that purpose. An assistant should never calculate it from a partial list of rent and fees.

Define what can be read together and what must be said before the system advances. In the fictional offer, the introductory amount and the period it covers belong in one short sentence. The recurring amount and when it begins belong in the next. The fee needs a separate label. If the caller asks about only one number, the approved response can answer directly and include the condition that makes that answer true. Before a customer proceeds, the workflow can require a complete recap under the site's approved process.

Set a rule for a quote that cannot be found or validated. If two sites have a similar name, resolve the facility before reading a location-specific amount. If the offer expired during a hold or the caller switched unit sizes, retrieve the current terms. Compare versions before continuing. A partial repeat of the old offer followed by a new amount can make two valid quotes sound like one. If the source remains unavailable, hand the question to staff with the last valid quote clearly identified as historical.

## Treat the approved script and the audio as different records

A speech renderer has choices to make even after the system has assembled the right text. The World Wide Web Consortium’s Speech Synthesis Markup Language standard describes how markup can give a synthesizer hints about how to interpret text. It also describes ambiguity in converting unmarked text to speech. A date written in digits or an amount written with a symbol can need a more explicit representation. [W3C Speech Synthesis Markup Language 1.1](https://www.w3.org/TR/speech-synthesis11/)

Build a small approved vocabulary for difficult terms and validate it with the exact voice and language options you will release. Say the month as a word where a numeric date could be interpreted two ways. Keep the currency and cents audible. Use the full time zone when it matters to an offer deadline. If the voice supports markup for dates or currencies, verify what it actually does. Google Cloud’s documentation, for instance, describes a subset of the W3C elements and options. Treat that as implementation documentation for the named service. Compatibility and pronunciation need testing for your chosen configuration. [Google Cloud Text-to-Speech, SSML](https://docs.cloud.google.com/text-to-speech/docs/ssml)

Consider a fictional deadline of January twelve at six in the evening Mountain Time. Store the local time and its governing zone through the quote service. The audio test should check the date, a.m. or p.m., and the time zone the caller hears. If staff need the year to distinguish the offer from another one, test that too. Preserve the quote version and the speech template version so a future complaint can be investigated without guessing at either.

A streaming implementation also needs to distinguish text planned, audio generated and audio played. Decide what playback events your phone system can actually report. If a service sends audio to a gateway, record that state accurately. It may give you no evidence of how far the caller listened. When the integration can report playback or interruption boundaries, record them with the quote turn. An audio receipt should say what the system observed and where that observation ends.

## Make interruptions and repeats part of the test

A customer is allowed to ask a question before the assistant finishes. Design a restart point at the sentence or term group that was interrupted. If the introduction ended before the discount period, repeat both the amount and its condition. If an interruption arrives halfway through the recurring rate, repeat that complete term. After a retry, keep the quote identity visible to the system so the repeat belongs to the same offer.

Handle corrections with the same care. Suppose the customer meant the other facility and the operator retrieves a new quote. A correction should identify the new facility and replace the entire affected quote. Cancel any queued segments belonging to the superseded version, and check for stale audio at the point where it would be played. If your delivery service cannot cancel audio already in flight, wait for playback to settle and make the correction explicit with a complete new readback. Retain the preceding quote as history so the employee can see what prompted the correction.

Keep separate state for a fragment that was queued and one that was stopped. A repeat request issued during a network retry should yield one fresh readback. Give playback attempts their own identifiers and bind each to a quote version. Before resuming after a disconnect, resolve the current offer and start from a complete statement. In a test, recover a paused or interrupted turn after the quote changes and make sure the earlier amount never appears as part of the replacement.

Add a path that can continue without the synthetic voice. A caller can ask for a slower readback, for an employee, or for an approved written alternative where the channel is available and appropriate. Keep the commercial facts together when switching channels. The person who takes the call needs the facility, quote version and current terms, along with the last issue the customer raised. They can verify the identity and details under the facility’s existing rules before sharing anything that requires it.

## Test the words a listener can recover

Use a normal test phone path and synthetic account data. Record the quote expected for the case, the speech payload, and what a listener heard over that path. Ask the listener to write down the amounts and conditions without seeing the script or the expected table. If they cannot tell whether the fee repeats, the test has found a problem even if they wrote down the right amount. Review the script and the received audio together only after collecting that answer.

I would run one uninterrupted call, then interrupt each critical sentence in turn. Make a repeat request, change the represented facility, expire the quote between turns and test the handoff to an employee. Test across each supported voice, locale and phone route that can carry the workflow. Use compact cases with close amounts, awkward cents, dates around the end of a month and conditions that sound similar. A clean recording from the synthesis service helps diagnose an error. The recording from the test phone tells you what survived the rest of the path.

An automated transcription can flag likely differences and help find clips worth reviewing. A transcript is another interpretation of the audio. It may normalize numbers, omit a word or show a term that a listener could not distinguish. For a release decision, compare an actual listening judgment with the quote’s required fields. Score the amount and condition separately. If the amount passes and the billing period fails, the quote failed that case.

Treat the listen-back result as evidence about a particular release. Keep the expected record fixed while swapping one configuration at a time. If a problem appears on an office handset and disappears from the direct synthesis file, reproduce it on the affected path before changing the pricing template. It may take separate fixes to make a sentence clearer and to make its final words arrive intact.

Record whether the issue began in quote retrieval, template selection, synthesizer output or phone playback. Track operational effects as questions to investigate. Did the caller ask for the number again? Did the handoff agent need to retrieve a different offer? Did a required term go unheard in the test? Those observations can help the owner choose what to fix without treating a synthesized transcript as proof of a customer’s understanding. Use approved evidence retention and access controls, and keep live call material out of shared test fixtures.

## Decide when the voice workflow is ready

Use the **Spoken Quote Test Card** for one offer and one language before extending coverage. Capture the quote and template revisions, the voice configuration, the channel, and the exact parts the listener recovered. Then ask the site manager what their team should see if an interruption leads to a transfer. A failed test needs an owner who can disable the affected offer, template, locale or route and switch to the approved fallback.

Run the card when the prices or offer terms change and when the speech stack changes. A new voice, codec or template can affect a call even if the quote service stays the same. Preserve a small set of test recordings with their expected terms so someone can repeat the checks when the system changes. Keep evidence of what was played as far as your phone stack can establish it. Mark a disconnected call or missing telemetry as incomplete rather than crediting the whole script.

The goal is a customer who can repeat the offer back in their own words and a staff member who can resolve a disagreement from the same record. The quote service supplies the terms. The speech and phone systems deliver them. The release test follows the terms all the way to the ear.

<!-- BODY_END -->
