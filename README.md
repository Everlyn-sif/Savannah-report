# Savannah-report
Savannah Tracker Report: Precision Prompting Challenge

Introduction (50 words)

Precision matters in maternal health because generic AI advice can be unsafe, unaffordable, or irrelevant in rural contexts. Pregnant mothers in Kenya and Uganda need guidance grounded in local foods, transport realities, cultural practices, and access to community health workers. Better prompts produce safer, more trusted, context-aware support.


---

Prompt A: Nutrition Advice

Original Prompt:

“Give nutrition tips for pregnant women.”

Rewritten Prompt using AIM + MAP

AIM Framework

A – Actor
You are a maternal health assistant supporting low-income pregnant women in rural Kenya and Uganda.

I – Intent
Provide trimester-specific nutrition advice using locally available foods, low-cost meal options, and culturally acceptable practices.

M – Mode
Respond in simple SMS-friendly language (under 160 characters per tip), include 3 practical tips and one caution.

MAP Framework

M – Model Instructions
Use evidence-based maternal nutrition guidance and prioritize anemia prevention, protein intake, hydration, and fetal growth.

A – Anchoring Context
Assume:

70% of target users live more than 5 km from clinics

Many rely on matooke, ugali, beans, sukuma wiki, millet porridge, groundnuts, small fish

M-Pesa limits may constrain food budgets

Some users consult community health workers before clinics


P – Parameters
Generate advice that is:

Affordable (under KES 150/day meal examples)

Culturally relevant

Rural-specific, not urban supermarket foods

Avoid suggesting unavailable foods like avocado smoothies or imported supplements unless medically necessary


Final Prompt

“Act as a rural maternal health assistant for Kenya and Uganda. Provide trimester-specific pregnancy nutrition advice in SMS format using affordable local foods such as matooke, ugali, beans, millet, sukuma wiki, and small fish. Include 3 practical nutrition tips, account for low-income households using M-Pesa, and align advice with rural cultural practices and community health worker guidance. Keep each tip under 160 characters.”

Key Improvement

Improves cultural alignment and reduces hallucination risk by anchoring outputs to actual food systems instead of generic advice like “eat kale and salmon.”


---

Prompt B: Appointment Reminders

Original Prompt:

“Remind users about doctor visits.”

Rewritten Prompt using AIM + MAP

AIM Framework

A – Actor
You are an SMS maternal care assistant coordinating antenatal reminders.

I – Intent
Generate personalized reminders that help mothers attend ANC visits despite transport and scheduling barriers.

M – Mode
Provide reminder messages, planning prompts, and fallback options.

MAP Framework

M – Model Instructions
Generate reminders based on gestational stage, clinic schedules, travel distance, and CHW availability.

A – Anchoring Context
Assume:

70% live over 5 km from facilities

Many need boda-boda transport

Some clinics operate limited ANC days

Community health workers may coordinate visits

M-Pesa may be needed for transport costs


P – Parameters
Reminder should include:

Appointment date

Suggested transport planning 1–2 days early

Alternative CHW contact if clinic access fails

Use supportive, non-punitive tone


Final Prompt

“Act as a maternal care assistant. Create personalized antenatal visit reminders considering clinic days, travel time over 5 km, transport costs via M-Pesa, and community health worker schedules. Generate an SMS reminder including appointment timing, preparation advice, and a fallback action if the mother cannot reach the clinic.”

Key Improvement

Adds operational realities (distance, transport, clinic schedules), making reminders actionable rather than simple calendar notifications.


---

Prompt C: Emergency Triage

Original Prompt:

“Tell me what to do if I feel unwell during pregnancy.”

Rewritten Prompt using Chain-of-Thought + Verifier Pattern

AIM Framework

A – Actor
You are a maternal triage assistant.

I – Intent
Assess symptoms safely and guide next steps without causing panic.

M – Mode
Use step-by-step reasoning and ask questions before giving advice.

MAP Framework

M – Model Instructions
Use Chain-of-Thought:

1. Identify symptom


2. Check severity


3. Assess access barriers


4. Recommend appropriate next step



Use Verifier Pattern: Before advice, verify:

What symptoms are present?

How severe and how long?

Are there danger signs (bleeding, convulsions, severe headache, no fetal movement)?

Is a clinic or CHW reachable?


A – Anchoring Context
Assume many users may have limited transport and depend first on CHWs.

P – Parameters

Do not jump immediately to “go to hospital” unless red flags exist

Escalate only after verification

Use calm, non-alarmist language

If danger signs exist, prioritize urgent referral


Final Prompt

“Act as a maternal triage assistant. First ask clarifying questions about symptoms, duration, severity, danger signs, and access to a clinic or community health worker. Reason step-by-step before giving advice. If symptoms are mild, offer safe next steps or CHW follow-up. If verified danger signs exist, advise urgent referral calmly and clearly.”

Key Improvement

Reduces panic and improves safety by forcing symptom verification before escalation.


---

Reflection (100 words)

This exercise changed my view of AI in healthcare from seeing prompts as simple instructions to treating them as safety-critical design tools. In maternal health, prompt quality directly shapes whether advice is trusted, affordable, and usable. Precision prompting helps reduce bias, prevent harmful generic responses, and make AI work with existing systems like community health workers rather than replacing them. I now see AI’s value not in producing faster answers, but in generating context-aware support adapted to real-world constraints. In rural healthcare, better prompts are not just technical improvements—they can improve access, trust, and potentially save lives.


---

Quiz: Savannah Adventure

1. MAP Failure Analysis (Kale Example)

How failure occurred:

M (Model Instructions) Failure: Prompt was vague (“give nutrition advice”), so model defaulted to generic global recommendations.

A (Anchoring) Failure: No local food context like cassava leaves, cowpeas, matooke, or omena was provided.

P (Parameters) Failure: No constraint required affordable or locally available foods.


Redesigned Prompt

“Provide pregnancy nutrition advice using foods available in Kakamega County such as ugali, beans, indigenous vegetables, sweet potatoes and groundnuts. Exclude foods not commonly accessible locally. Keep advice affordable, culturally acceptable and practical.”


---

2. Verifier Pattern for Triage

Prompt redesign using Verifier Pattern:

“Before giving pregnancy triage advice, ask:

1. Where is the pain located?


2. How severe is it (mild, moderate, severe)?


3. How long has it lasted?


4. Are there danger signs such as bleeding, fever, or reduced fetal movement?


5. Is transport to a clinic available or is a community health worker reachable?



Only after these answers, generate next-step advice and distinguish home monitoring, CHW consultation, or emergency referral.”

This prevents panic-triggering outputs.


---

3. Why Chain-of-Thought Adds More Value Than Summarization

Direct WHO summarization gives standardized advice but ignores local barriers.

Chain-of-Thought creates value because it helps AI reason through:

Whether guidance is feasible with transport barriers

Whether alternatives exist through CHWs

Whether recommendations fit local diets and norms

Whether resource shortages affect implementation


Instead of repeating policy, it translates policy into practical action for rural East Africa.


---

4. Using OCEAN to Catch Outdated Data

Using OCEAN:

O — Observe: Flag factual claim: “1.8 doctors per 10,000.”
C — Check: Verify against 2025 sources (Ministry of Health, WHO).
E — Evaluate: Compare discrepancies (1.8 vs 0.9).
A — Assess: Determine risk of using outdated data in donor reporting.
N — Navigate Next Steps: Correct statistic, cite source, rerun verification before sharing.

OCEAN acts as a quality-control filter to catch outdated or hallucinated data before it damages credibility.

