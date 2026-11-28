# GLOSSARY.md Format

## Single vs. Multi-Context Layout

- **Single context (default):** One `GLOSSARY.md` at the repo root.
- **Multi-context:** A `GLOSSARY-MAP.md` at the repo root linking each bounded context's `GLOSSARY.md` and summarizing how contexts interact.

Create `GLOSSARY.md` lazily when the first domain term is resolved.

## Structure

```markdown
# <Context Name>

<One or two sentences describing what this context is and why it exists.>

## Language

**<Canonical Term>**:
<One or two sentences defining what it IS, not how it is implemented.>
_Avoid_: <Synonyms or overloaded terms to retire>

**<Related Term>**:
A thing belonging to a **<Canonical Term>** that satisfies <invariant>.
_Avoid_: <Legacy name>
```

## Rules

1. **Be opinionated:** When multiple words name the same concept, pick one canonical term and list the rest under `_Avoid_`.
2. **Keep definitions tight:** One or two sentences max — define what it *is*, never implementation details, file paths, or specs.
3. **Cross-link terms in bold:** Bold other glossary terms inside definitions (`**<Term>**`) and let the surrounding sentence express their relationship.
4. **Domain terms only:** Exclude generic programming words (timeout, cache, helper, DTO) unless they carry project-specific domain meaning.
5. **Group naturally:** Add subheadings only when clear clusters emerge.
