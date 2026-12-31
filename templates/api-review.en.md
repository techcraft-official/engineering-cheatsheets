# API design review

[Tiếng Việt](./api-review.md)

Copy this sheet per run. Record the version, environment, date and reviewer. Check an item after saving the evidence.

- [ ] Record endpoint, version, owner and a sanitized request.
- [ ] Specify required fields, omissions and null semantics. Test an older client against the new response.
- [ ] Use two synthetic users to confirm only an owner or authorized delegate can read the resource.
- [ ] Retry after a timeout and document how the operation detects duplicates.
- [ ] Give an overload response example, retry policy, rate limit and deadline.
- [ ] Verify tracing by request ID and redaction of sensitive fields.

## Result

- Evidence ___
- Remaining risk ___
- Next action ___ · Owner ___ · Due ___
