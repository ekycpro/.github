# eKYC Pro

eKYC Pro returns a synchronous JSON response for one phone number or email address at a time. The examples here explain how to interpret a result, recognize missing data and reconcile charges.

[API reference](https://docs.ekycpro.com/) · [Tools](https://ekycpro.com/tools) · [Pricing](https://ekycpro.com/pricing) · [All examples](https://github.com/ekycpro/ekycpro-resources)

## Start with a response

| Question | Guide |
| --- | --- |
| What does a mail server result tell me? | [Email Verification](https://github.com/ekycpro/email-verification-api) |
| How do I distinguish disabled from unknown? | [iMessage](https://github.com/ekycpro/imessage-number-checker-api) |
| How do I interpret a missing ban status? | [Telegram](https://github.com/ekycpro/telegram-number-checker-api) |
| How do I check account charges? | [Balance API](https://docs.ekycpro.com/balance-api) |

A response with `error=NOT_FOUND` is inconclusive and unbilled. Keep this outcome separate from a completed check that returns false.

Use only data you are authorized to process. Replace identifiers with fictional values before sharing an example and keep API keys private.
