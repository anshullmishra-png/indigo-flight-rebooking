# One-pager: IndiGo flight rebooking voice agent

**Files:** [Prompt](prompt.md) · [Tool JSON](tools/) · [Test log](test-log.csv) · [Eval set](evals.md) · [Call page](https://anshullmishra-png.github.io/indigo-flight-rebooking/) · [Recording](https://drive.google.com/file/d/19_0FaM4y6mriJ3h5xIoHLYSsOJCt10x7/view) · [Deck](https://docs.google.com/presentation/d/1jGNHR-OP2wcIuQ6EbP_srTBHGRBG3CsfUEn0A3W26v8/edit)

Anshull Mishra, 23 December 2026. A student case study for Mesa School with mock data, not affiliated with IndiGo.

**Kabir is an AI voice agent that calls passengers after a flight is cancelled. It checks the booking, offers new flights, and rebooks or refunds after a clear "yes". It passes all 14 of the pack's tests on their latest run, replies in a median of 0.78 seconds, and costs about ₹11 for a 1.6-minute call.**

## Problem

A cancelled flight leaves about 150 people needing a new plan at once (estimate). At about 212 cancelled flights in a normal 30-day month, that is about 21,000 bookings to call, at about ₹30 for a 4-minute call with a person (estimates).

## How it works

1. Says it is an AI assistant from IndiGo and why it is calling.
2. Asks for the PNR and last name, and shares nothing until they match.
3. Explains the cancellation and offers only flights with free seats.
4. Repeats the chosen flight, waits for a clear "yes", then rebooks and reads back the flight, time and seat.
5. If every flight is declined, offers a refund, which also needs a clear "yes". It is told never to do both.

It speaks English, Hindi and Hinglish. It runs on Bolna with Sarvam speech, gpt-5.4-mini and Mesa's mock airline API.

## Results so far

| Measure | Result |
|---|---|
| Pack tests | 14 of 14 pass on their latest run. Tests 13 and 14 were run on a copy of the agent with a deliberately broken lookup. Failed earlier runs are in the test log |
| Reply delay on phone calls | Median 0.78 s, slowest 2.09 s, over 19 replies in 4 calls. Leaves out the wait to detect that the caller has stopped speaking |
| Cost | ₹11.1 for each of 2 full phone calls, 1.6 minutes on average |

**Still open:** when a passenger needs a person, Kabir now says a team member will connect soon and ends the call. This replaced a live transfer that did not connect. Nothing notifies a human team yet. In one Hindi call the agent rebooked before a clear "yes". After a prompt change, two Hinglish calls booked only after the "yes". Short waiting lines are still in English during Hindi calls.

## Business case (estimates)

At 21,000 calls a month, a call costs about ₹20 with the agent against ₹30 with a person. That saves about ₹2.2 lakh a month and pays back an assumed ₹5 lakh set-up in 2.3 months. At the higher per-minute cost measured in testing, the agent's cost becomes ₹24 a call.

## Risks and guardrails

| Risk | Guardrail |
|---|---|
| Acts without a real "yes" | Told to repeat the flight, ask yes or no, and wait. "Maybe" gets the question again |
| Tells a stranger about a booking | Shares nothing until PNR and last name match. After two misses, it says a team member will connect soon and ends the call |
| A tool fails, or the agent invents something | Told to take facts only from the API, admit a failure and offer a person. Both failure tests passed, on a copy of the agent |

## Pilot

Four weeks at one airport. Week 1: connect a test booking system, and staff make 100 calls. Weeks 2 and 3: call 10% of affected passengers, and a person checks every call. Week 4: call 25% and compare with the human team.

**Go** if 70% or more of verified passengers are rebooked or refunded without a person, with no wrong action. **No-go** if it is lower, or if any action happens without a "yes". The 70% target is a proposal.

Sources: IndiGo results for July to September 2026 (cancellations and passengers); [Inc42](https://inc42.com/features/the-unit-economics-of-indias-voice-ai-boom/) (₹7 to ₹8 a minute for a person); [Bolna FAQ](https://www.bolna.ai/docs/frequently-asked-questions) (₹5.57 a minute). Dollar prices are converted at ₹92.78 to $1. The 4-minute human call, 3-minute agent call, 10% passed to a person and 1.5 people per booking are assumptions.
