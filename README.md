# IndiGo flight rebooking voice agent

## Start here

| What | Link |
|---|---|
| **Call the agent** from your browser | https://anshullmishra-png.github.io/indigo-flight-rebooking/ |
| **One-pager** | [ONE-PAGER.md](ONE-PAGER.md) |
| **Prompt** | [prompt.md](prompt.md) and [welcome-message.txt](welcome-message.txt) |
| **Tool JSON** | [tools](tools) (four files, keys removed) |
| **Test log** | [test-log.csv](test-log.csv), or the [workbook](eval-and-test-log.xlsx) |
| **Eval set** | [evals.md](evals.md) |
| **Call recording** | [One English rebooking by phone](https://drive.google.com/file/d/19_0FaM4y6mriJ3h5xIoHLYSsOJCt10x7/view) |
| **Pitch deck** | [Google Slides](https://docs.google.com/presentation/d/1jGNHR-OP2wcIuQ6EbP_srTBHGRBG3CsfUEn0A3W26v8/edit) |

Bolna agent ID: `ec64696e-8395-4d25-ac32-c4ddf6259e3d`

## What it does

An outbound voice agent, built on Bolna, that calls a passenger whose flight is cancelled. It verifies the booking, explains the cancellation, offers flights with free seats, then rebooks one flight or raises a refund.

This is a case study for Mesa School. The API and data are mock. It is not affiliated with or endorsed by IndiGo.

## Architecture

```mermaid
flowchart LR
  Caller([Passenger])
  subgraph Bolna["Bolna voice agent"]
    STT["Speech to text<br/>Sarvam saaras v4"]
    LLM["LLM with prompt and rules<br/>OpenAI gpt-5.4-mini"]
    TTS["Text to speech<br/>Sarvam bulbul v3"]
    STT --> LLM --> TTS
  end
  subgraph Mesa["Mesa airline API"]
    READ["Read<br/>get_booking<br/>get_alternative_flights"]
    WRITE["Change, only after a clear yes<br/>rebook_flight or refund_booking"]
  end
  END([Says a team member will connect soon,<br/>then ends the call])
  HIST["Bolna Call History<br/>latency, cost, transcript"]
  Caller -->|speech| STT
  TTS -->|speech| Caller
  LLM <-->|GET and JSON| READ
  LLM <-->|POST and JSON| WRITE
  LLM -->|Passenger needs a person| END
  Bolna -.-> HIST
```

## Call flow

```mermaid
flowchart TD
  A[Say who we are and why we call] --> B[Ask PNR and last name]
  B --> C{get_booking}
  C -->|First no match| B
  C -->|Second no match| H([Says a team member will connect soon,<br/>then ends the call])
  C -->|Verified| D[Explain the cancellation]
  D --> E[get_alternative_flights<br/>Offer only flights with free seats]
  E -->|Picks one| F{Clear yes to that flight?}
  F -->|No or vague| E
  F -->|Yes| G[rebook_flight]
  G -->|Option full| E
  G -->|Success| I[Read back flight, time and seat]
  E -->|Declines all| J{Clear yes to a refund?}
  J -->|Yes| K[refund_booking]
  J -->|No| H
  K --> L[Read back amount and refund number]
  E -.->|Asks for a person, or a tool fails| H
```

## Tools

| Tool | Request | When the agent calls it |
|---|---|---|
| get_booking | GET /v1/airline/bookings | First, once it has the PNR and last name |
| get_alternative_flights | GET /v1/airline/alternatives | After the booking shows as cancelled |
| rebook_flight | POST /v1/airline/rebook | Only after a clear yes to one flight |
| refund_booking | POST /v1/airline/refund | Only after all options are declined and a clear yes to a refund |
| End of call | Bolna setting "Hangup using a prompt", not a tool | The passenger wants a person, or verification fails twice. Kabir says a team member will connect soon, then ends the call |

## Safety rules

- It shares no booking data before get_booking succeeds.
- It changes nothing without a clear yes to the exact action.
- It rebooks or refunds, never both.
- It never offers a full flight, and never invents a flight, amount or policy.
- If a tool fails, it says so and offers a person.

## Set it up

1. In Bolna, create an agent. Paste `welcome-message.txt` and `prompt.md`. Add Hindi as a second language and keep English as the default. Bolna keeps one prompt for both languages, so leave the LANGUAGE section unmarked for translation. Choose a male voice, because the agent is called Kabir.
2. In the Tools tab, choose Write manually and paste each file from `tools`. Replace `YOUR_MESA_API_KEY` with your key in Bolna only. Never commit it.
3. On the Agent tab, turn on "Hangup using a prompt". This gives the agent an `end_call` action, which the prompt uses. Tell it to end the call after the line that a team member will connect soon, or after a goodbye, and never while waiting for an answer.
4. Save the agent, then test in chat and by web call.

## Results

As of 1:40 PM IST on 23 December 2026:

- **Tests:** all 14 tests in the exam pack pass on their latest run, plus 2 of the 4 extra tests. Tests 13 and 14 were run on a copy of the agent with a deliberately broken lookup, not on the live agent. Tests 3 and 11 failed with the old live transfer and passed after the handoff was changed. Failed runs are kept in the log. Test 13 used a wrong URL, not a wrong key. Tests X1 and X3 were not run.
- **Handoff:** the first version used a live transfer. Two phone attempts were cut off, and a third reached a busy line. On the grader's guidance it was replaced: Kabir now says a team member will connect soon, then ends the call. The new version passed tests 3 and 11 on web calls and in chat.
- **Reply delay on the first 4 phone calls (19 replies):** median 0.78 seconds, slowest 2.09 seconds. This runs from the finished transcript to the first audio, and leaves out the wait to detect that the caller has stopped speaking.
- **Cost on Bolna:** about ₹11.1 for each of the two completed phone calls (93 and 102 seconds), converted at ₹92.78 to the dollar.

The tests are in `evals.md` and the results are in `test-log.csv`.

## Known limits

- The agent depends on the mock Mesa API. It cannot see real flights.
- It cannot undo a rebooking or refund. It offers a person instead.
- It speaks English, Hindi and Hinglish only.
- It does not answer compensation or policy questions.
- Once, on a web call, the agent said the details did not match after hearing only part of the PNR, without checking. It then asked again and checked properly.
- When a passenger needs a person, Kabir promises a follow-up and ends the call, but nothing notifies a human team yet. A pilot would need to create a callback request.
- In one Hindi web call, the agent rebooked before the caller said yes to the named flight. The prompt was changed, and in two later Hinglish web calls it booked only after a clear yes.
- Bolna can switch language when it mishears the caller. In one Hinglish call it gave the booking result in English. After a fix, the next Hinglish voice call gave it in Hindi.
- The short waiting lines before each tool are always in English, even in a Hindi call.
- When a tool never answers, the caller hears about 13 seconds of silence between the waiting line and the apology.
- After a tool failure in chat, the agent offered a team member but did not end the chat by itself. On a voice call it did end the call.

## Files

| File | What it is |
|---|---|
| `prompt.md`, `welcome-message.txt` | What the agent says and its rules |
| `tools/` | Tool definitions, with the key removed |
| `evals.md`, `eval-and-test-log.xlsx` | Test cases, and a workbook for results and latency |
| `test-log.csv` | Test results |
| `ONE-PAGER.md` | Problem, results, business case, risks and pilot on one page |
| `index.html` | The demo page with the web call button |
| `architecture.mmd`, `call-flow.mmd` | Diagram sources |
