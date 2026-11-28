# Recipient form rules

Relay is a recipient experience, independent of dashboard conventions.

- Numeric inputs never display example numbers, including placeholders supplied by the server. Other text placeholders containing Latin, Arabic or Persian digits fall back to an action prompt.
- Labels request an action. The known `balance_end_of_period` numeric schema field asks for the balance in the recipient's own records. Do not infer financial meaning from arbitrary labels.
- The primary heading requests a response. Preserve the original request title as secondary context so period information is not lost. Show sender instructions as plain text. This supersedes the earlier instruction-hiding decision in relay-experience.md.
- White, bordered controls are editable. Muted context panels display request information. Provide visible keyboard focus and inline errors linked to controls.
- Explain partial versus required responses before the fields. The submit button remains available for validation and focuses the missing or invalid answer; it cannot send an invalid payload. Disable submission during sending and after request closure.
- Preserve upload progress, retry, removal, ambiguous-submission recovery and success states. Do not expose technical identifiers.
- Expiry is the response deadline, never the accounting period. The current API has no authoritative period-end, currency or support phone property; do not fabricate them.
- Footer identifies the company and directs recipients to the originating conversation. No sample telephone number or unsupported security claim.

## Validation of this change

18 existing Node tests passed; syntax checks passed for relay.js and relay-attachments.js; git diff --check passed. These checks cover validation, API and upload state logic, not visual usability. Existing browser fixtures expecting a disabled empty submit button need their expectations updated before reuse. No new browser or real-device pass was performed.

## Follow-up acceptance

Show the demo to five nontechnical people without explaining it. Ask what the company wants, where to type, whether any balance is asserted by the company, and how to submit a statement image. Verify on WhatsApp browsers and with keyboard/screen reader navigation.

Behavior measurement remains pending: there is no configured analytics destination or event contract. Future events should record only open, first focus, first input, validation failure, submit outcome and incomplete exit. Never include answers, balances, document contents or names, request titles, link tokens or full URLs. Treat incomplete-exit delivery as best effort and do not equate it with the cause of nonresponse.
