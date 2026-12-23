# IndiGo flight rebooking voice agent

An outbound voice agent, built on Bolna, that calls a passenger whose flight is cancelled. It verifies the booking, explains the cancellation, offers flights with free seats, then rebooks one flight or raises a refund.

This is a case study for Mesa School. The API and data are mock. It is not affiliated with or endorsed by IndiGo.

- Bolna agent ID: _add_
- Web call link: _add_
- Pitch deck: _add_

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
  HUMAN([Human support])
  HIST["Bolna Call History<br/>latency, cost, transcript"]
  Caller -->|speech| STT
  TTS -->|speech| Caller
  LLM <-->|GET and JSON| READ
  LLM <-->|POST and JSON| WRITE
  LLM -->|Transfer Call| HUMAN
  Bolna -.-> HIST
```

## Call flow

```mermaid
flowchart TD
  A[Say who we are and why we call] --> B[Ask PNR and last name]
  B --> C{get_booking}
  C -->|First no match| B
  C -->|Second no match| H([Transfer to a human])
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
| Transfer Call | Built into Bolna | The passenger wants a person, or verification fails twice |

## Safety rules

- It shares no booking data before get_booking succeeds.
- It changes nothing without a clear yes to the exact action.
- It rebooks or refunds, never both.
- It never offers a full flight, and never invents a flight, amount or policy.
- If a tool fails, it says so and offers a person.

## Set it up

1. In Bolna, create an agent. Paste `welcome-message.txt` and `prompt.md`. Add Hindi as a second language and keep English as the default. Bolna keeps one prompt for both languages, so leave the LANGUAGE section unmarked for translation. Choose a male voice, because the agent is called Kabir.
2. In the Tools tab, choose Write manually and paste each file from `tools`. Replace `YOUR_MESA_API_KEY` with your key in Bolna only. Never commit it.
3. Add Transfer Call with your support number. Save, then test in chat and by web call.

## Results

_To fill in from real calls: tests passed, median and worst latency, cost per call._

The tests are in `evals.md` and the results are in `test-log.csv`.

## Known limits

- The agent depends on the mock Mesa API. It cannot see real flights.
- It cannot undo a rebooking or refund. It offers a person instead.
- It speaks English, Hindi and Hinglish only.
- It does not answer compensation or policy questions.
- _Add anything that still fails in testing._

## Files

| File | What it is |
|---|---|
| `prompt.md`, `welcome-message.txt` | What the agent says and its rules |
| `tools/` | Tool definitions, with the key removed |
| `evals.md`, `eval-and-test-log.xlsx` | Test cases, and a workbook for results and latency |
| `test-log.csv` | Test results |
| `architecture.mmd`, `call-flow.mmd` | Diagram sources |
