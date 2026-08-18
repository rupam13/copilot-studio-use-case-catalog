# Contributing

This catalog is more useful the more real experience it contains.

## What is most valuable

**Failures, above everything else.** A use case that did not work, and why, saves other people months. If you tried something and it failed on adoption, content quality, a platform limit or a stakeholder problem, that is the most valuable contribution you can make here.

Also welcome:

- New use cases from departments not yet covered
- Corrections to platform limits (with a link to current documentation)
- Real measured outcomes to replace estimated ranges
- Escalation patterns that worked well in production
- Industry-specific variants - healthcare, financial services, public sector, education

## Format

Every use case follows the same five-line contract. Please keep to it:

```markdown
### N. Use Case Name
- **Problem:** What hurts today, specifically. Include scale if you know it.
- **Agent does:** The actual flow, concretely.
- **Escalates when:** The guardrail. Be specific about what must never be automated.
- **Systems:** Real systems and connectors required.
- **Value:** Measurable outcome. Ranges are fine; vague claims are not.
```

The escalation line is not optional. A use case without a defined guardrail is not a use case, it is a wish.

## Style

- Be specific. "Improves efficiency" tells the reader nothing.
- Give ranges rather than single figures unless you measured it yourself.
- Mark estimates as estimates and measured results as measured.
- No vendor marketing language.
- Avoid claiming a saving you cannot explain the arithmetic behind.

## How to contribute

1. Fork the repository
2. Add or edit in the relevant department section
3. Keep the five-line format
4. Open a pull request explaining the real-world context behind the change

If you are contributing a failure, please say plainly what you would do differently. That sentence is usually the most read line in the whole entry.
