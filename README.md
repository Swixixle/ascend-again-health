# Maksimovich Medical Center

**The lab released Mabel’s blood count. Has anyone reviewed it?**

Maksimovich Medical Center is a fictional hospital where learners practice the handoffs between people, departments and shifts. Follow a felt possum from a bedside call into the chart, then switch roles to see what the next person actually knows.

[![Three felt patients in the Live Bedside library with their simulated vital signs](images/cast.jpg)](https://abg-machine-production.up.railway.app/suite/)

**[Open Maksimovich Medical Center](https://abg-machine-production.up.railway.app/suite/)** · **[Take a bedside call](https://abg-machine-production.up.railway.app/bedside/#cases)** · **[Open Mabel’s chart](https://abg-machine-production.up.railway.app/patient-chart/master.html)** · **[Run a guided handoff](https://abg-machine-production.up.railway.app/patient-chart/master.html?pilot=1)**

> Educational prototype. Independent clinical validation is pending. Use fictional data only. Never use this for patient care or enter real patient information.

## Try the handoff in one minute

<img src="images/concierge.webp" align="right" width="104" alt="The Help Desk possum wearing a headset">

1. Open **Mabel Possum · Teaching case** in the [shared chart](https://abg-machine-production.up.railway.app/patient-chart/master.html). Start in a fresh browser session if you’ve worked through the case before.
2. Set **View as** to **Laboratory**. Under **Next actions**, open **Release verified CBC** and choose **Simulate this step**.
3. Switch to **Medicine**. Find **Review CBC**. What would you tell the next shift about the difference between those two steps?

The headset-wearing Help Desk can switch views and prepare drafts. It runs in the browser and asks for confirmation before signing a simulated entry or advancing a case.

[![Mabel’s shared chart showing the pending blood count, earlier reviewed result and assigned next actions](images/chart.jpg)](https://abg-machine-production.up.railway.app/patient-chart/master.html)

## Build a hospital or practice one skill

| Open a demo | Try this |
| --- | --- |
| [Hospital Command Center](https://abg-machine-production.up.railway.app/patient-chart/master.html?hospital=1) | Explore six departments and 106 beds. Place a patient, transfer them and inspect the census. |
| [Patient generator](https://abg-machine-production.up.railway.app/patient-chart/master.html?generate=1) | Separate history from today’s problem. Review the parsed visit before creating a chart or a bedside admission. |
| [Live Bedside](https://abg-machine-production.up.railway.app/bedside/#cases) | Take a call, examine the available evidence and decide what to do before the next update. |
| [ABG Machine](https://abg-machine-production.up.railway.app/?open=study) | Interpret an arterial blood gas and explain the reasoning behind your answer. |
| [Don’t Touch the Vent](https://nursing-vent-production.up.railway.app/?open=study) | Practice nursing decisions around ventilator alarms and reassessment. |
| [Don’t Wake the Baby](https://dont-wake-the-baby-production.up.railway.app/?open=study) | Explore pediatric and neonatal scenarios. |

## How the hospital fits together

A **patient** can have several **visits**. A learner can make more than one **attempt** at a case. The chart keeps those distinctions so a return visit can raise a new question about an old record.

- **Before admission** the generator creates a reproducible visit with timed events. Missing baselines stay unknown.
- **During a linked admission** Live Bedside controls when evidence becomes available. The shared chart records entries against the current attempt. Changing roles changes task priority without advancing the clock.
- **On return** earlier records remain available for reconciliation. An old order or measurement needs review before anyone treats it as current.
- **During debrief** instructors can compare signed handoffs and reconstruct what was visible at the time of a decision.

Practice records stay in the local browser. Use the same browser profile and site for linked sessions. Clearing site data can erase records. Role views are teaching tools, not access controls. The standalone specialty apps have their own practice sessions.

<details>
<summary>See the Command Center and bed board</summary>

![Hospital administration showing bed availability, placement requests and assigned rooms](images/hospital.jpg)

</details>

## For educators and collaborators

[Run the three-case pilot](EDUCATORS.md) to look for a specific change in reasoning. Can learners revise a handoff when new evidence arrives, explain what remains uncertain and name who owns the follow-up?

[See how cases are checked and what still needs review](REVIEW.md). The next priorities are independent case review, observed classroom testing and a multi-patient shift prototype.

**[Propose a classroom pilot or report a confusing step](https://github.com/Swixixle/ascend-again-health/issues/new/choose)**. Include the exercise, discipline and what you expected to happen. Issues are public. Leave out identifying information, private contact details and learner records.

Created by [Alex Maksimovich](https://github.com/Swixixle), respiratory therapist. This repository contains the public showcase and educator materials. The application source stays private.
