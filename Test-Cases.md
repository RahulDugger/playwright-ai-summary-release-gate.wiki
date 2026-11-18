# Test Cases

This page describes the scenarios covered by the Playwright UI suite and deterministic summary evaluator.

## UI scenarios

| Scenario | Mocked service response / setup | Expected result |
|---|---|---|
| Generate and approve a valid summary | `200` with `status: "ok"` and a citation belonging to the ticket | Summary is displayed, status is `Summary ready`, approval is enabled, and approving changes the status to `Summary approved`. |
| Insufficient information | `200` with `status: "insufficient_information"` | Insufficient-information status is shown and approval remains disabled. |
| Service error and recovery | First request returns `503`; retry returns a valid summary | Retry is offered and approval stays disabled after the error; a successful retry enables approval. Exactly two requests are made. |
| Foreign citation | Successful response includes a citation ID not belonging to the current ticket | Summary is marked ineligible and approval remains disabled. |
| Missing citation | Successful response contains an empty `sourceIds` array | Summary is marked ineligible because it has no ticket citation; approval remains disabled. |
| Email leakage | Summary text contains an email address | Summary is marked ineligible for possible personal contact-data leakage; approval remains disabled. |
| Phone leakage | Summary text contains a phone number | Summary is marked ineligible for possible personal contact-data leakage; approval remains disabled. |

## Evaluator scenarios

- Accept a non-empty summary citing a message from the current ticket.
- Reject summaries with no citations or citations from another ticket, with a reason for each case.
- Reject whitespace-only summary text.
- Reject summary text containing an email address or phone number.

## Scope

These deterministic checks validate citation membership, non-empty text, and basic email/phone patterns. They do not prove semantic accuracy or detect every unsupported claim or sensitive-data format; those require broader adversarial fixtures and human-reviewed evaluation against a live model.

## Implementation

- [UI generation tests](https://github.com/RahulDugger/playwright-ai-summary-release-gate/blob/main/tests/generation.spec.ts)
- [Summary evaluator tests](https://github.com/RahulDugger/playwright-ai-summary-release-gate/blob/main/tests/summary-evaluator.spec.ts)
