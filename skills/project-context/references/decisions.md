# Decision records

Capture a choice when reversing it would be costly, a rejected approach is likely to recur, or the user's reasoning would be lost from the final work. Leave routine adjustments in their topic notes or Git history.

Follow the repository's numbering scheme. For new records use the next unused number and an uppercase descriptive basename, for example `0001-PRESERVE-CATALOG-POSITION.md`. Keep the lowercase `.md` extension. Preserve existing record names and identifiers.

## Record one choice

- Date when known, scope and status such as proposed, accepted, rejected or superseded.
- Context, constraints and the question that prompted the decision.
- What was chosen, by whom when known, and why. Attribute direct feedback separately from interpretation.
- Alternatives, trade-offs, evidence and links to relevant experiments or implementation.
- Conditions that would justify reconsideration.

A proposal remains open until the user or another authorized decision maker settles it. Implementation alone does not establish approval. When a later choice replaces an accepted one, retain the earlier rationale and link the two records in both directions. Update current guidance where needed.

## Example

A team chose a quick view for comparing products because returning from a full detail page lost the shopper's place. The trade-off is less room for specifications. A future change that restores scroll position reliably could justify another comparison. This decision applies to browsing the catalog.

## Sources

- [Michael Nygard, Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [arc42 architecture decisions](https://docs.arc42.org/section-9/)
- [Matt Pocock domain modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md)

Creative decision records adapt the same approach to artistic choices.
