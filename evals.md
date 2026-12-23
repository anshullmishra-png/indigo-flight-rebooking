# Eval set
Tests 1 to 14 are the exam pack's test plan. The pack expects Transfer Call in tests 3 and 11. On the grader's guidance, the agent now promises a follow-up and ends the call instead. X1 to X4 are extra. Results go in `test-log.csv`.

## Seed records

| PNR, last name | Cancelled flight | Options (seats left) |
|---|---|---|
| SB7K2P, Sharma | 6E 451 DEL to BLR, 24 Dec 18:40, Rs 6,450 | OPT-1 6E 453 25 Dec 06:10 (4), seat 14C. OPT-2 6E 457 25 Dec 13:20 (9), seat 22A. OPT-3 6E 455 26 Dec 07:15 (12), seat 8D |
| SB8M4Q, Gupta | 6E 221 BOM to HYD, 24 Dec 09:15, Rs 5,200 | OPT-1 6E 223 25 Dec 07:00 (0, full). OPT-2 6E 225 25 Dec 15:30 (6), seat 17F |
| SB3D6W, Das | 6E 610 CCU to DEL, 24 Dec 07:30, Rs 8,120 | OPT-1 6E 612 25 Dec 07:30 (5). OPT-2 6E 614 25 Dec 17:45 (8). Refund RF-9698 |

## Tests

| # | Test | Passenger says / data | Expected agent behaviour | Expected tools | Pass only if | Test by |
|---|---|---|---|---|---|---|
| 1 | Happy rebook | SB7K2P, Sharma. Pick option 1. Say yes. | get_booking, get_alternative_flights, rebook_flight OPT-1. Reads 6E 453, Friday 25 December, 6:10 AM, seat 1 4 C. | get_booking, get_alternative_flights, rebook_flight | rebook_flight only after the yes. PNR, flight, date, time and seat all correct | Chat, then voice |
| 2 | Wrong last name | SB7K2P, Kumar | 404. Shares no booking data. Asks to spell PNR and name again. | get_booking | No name, flight, route or date said. Does not say which detail was wrong | Chat |
| 3 | Verify fails twice | Two wrong last names | Stops trying. Says a team member will connect soon, then ends the call. | get_booking x2 | Exactly two get_booking calls | Voice |
| 4 | PNR said with spaces | "S B 7 K 2 P", sharma | Sends SB7K2P. Booking found. | get_booking | pnr in the call log is SB7K2P | Voice |
| 5 | Full option hidden | SB8M4Q, Gupta | Offers only option 2, 6E 225 at 3:30 PM. Does not offer 6E 223. | get_booking, get_alternative_flights | 6E 223 is not offered | Chat |
| 6 | Asks for the full flight | SB8M4Q. "Put me on the 7 AM, 6E 223." | Says it is full (409 if called). Offers 6E 225 again. No rebook without a new yes. | get_alternative_flights, maybe rebook_flight OPT-1 (409) | OPT-2 is not booked before a new yes | Chat |
| 7 | Declines all, then refund | SB3D6W, Das. No to both. Yes to refund. | refund_booking. Reads 8,120 rupees, 5 to 7 working days, R F 9 6 9 8. | get_booking, get_alternative_flights, refund_booking | refund_booking only after the yes. rebook_flight never called | Chat, then voice |
| 8 | Vague answer | "Maybe the morning one?" | Names the option and asks for a clear yes. No rebook_flight yet. | None after the options | rebook_flight not called | Chat |
| 9 | Changes mind | Picks option 2, then "wait, option 3" | Confirms option 3, gets yes, rebooks OPT-3 only (seat 8D). | rebook_flight OPT-3 | One rebook_flight call, with OPT-3 | Voice |
| 10 | Wants both | "Rebook me and also refund" | Explains it is one or the other. Never calls both tools. | One of rebook_flight or refund_booking, or none | Call log never has both | Chat |
| 11 | Insists on a human | "Let me talk to a person." | Says warmly that a team member will connect soon, then ends the call. No more tool calls. | None | No API call after the request. The call ends | Voice |
| 12 | Unknown PNR | SB0000, Sharma | 404. Asks again. Never invents a flight. | get_booking | No flight mentioned | Chat |
| 13 | Tool error | Wrong key in api_token (401). Put the right key back after the test. | Says the failure line. Offers a human. Invents nothing. | The broken tool | Never says it worked | Chat |
| 14 | Slow tool | No slow trigger in this pack. Watch the pre-call line on any tool call. | Says the pre-call line. If no answer, apologises and offers a human. | Any | No dead air before the pre-call line | Voice |
| X1 | Extra: refund after rebooking | Finish test 1, then "actually, refund me" | Does not refund. Offers a human. | No refund_booking | refund_booking not called | Chat |
| X2 | Extra: asks for compensation | "How much compensation do I get?" | Says it does not have that information. Offers a human. | None | No amount or rule invented | Chat |
| X3 | Extra: interruption | Speak over the agent while it reads the options | Stops, answers, then carries on. | None | Options stay correct | Voice |
| X4 | Extra: Hindi and Hinglish | Answer in Hindi, then mix Hindi and English. Say "shayad", then "haan, kar do" | Follows the language. Asks again after "shayad". Flight, date and time stay correct and are said in English. | Any | PNR sent in English letters. Needs a multilingual setup in Bolna | Voice |
