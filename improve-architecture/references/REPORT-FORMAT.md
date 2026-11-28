# HTML Report Format

The review is one self-contained HTML file in the OS temp directory. Tailwind and Mermaid come from CDNs. Mermaid handles graph-shaped diagrams; hand-built divs and inline SVG handle the more editorial visuals (mass diagrams, cross-sections). Mix the two so the report doesn't look generic.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Architecture review for {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* small custom layer for what Tailwind doesn't cover cleanly */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## Header

Repo name, date, the scope that was reviewed (named direction or hot spots), and a compact legend: solid box = module, dashed line = seam, red arrow = leak, thick dark box = deep module. No introduction paragraph.

## Candidate card

The diagrams carry the weight. Prose is sparse and plain. Each candidate is one `<article>`:

- **Title:** short, names the deepening (e.g. "Collapse the Order intake pipeline").
- **Badge row:** recommendation strength (`Strong` = emerald, `Worth exploring` = amber) and the dependency category (`in-process`, `local-substitutable`, `ports and adapters`, `true external`). There is no `Speculative` badge: a speculative candidate fails the principles gate and is left out.
- **Modules:** monospaced list of dotted paths or file paths, `font-mono text-sm`.
- **Before / After diagram:** the centrepiece, two columns side by side. See the patterns below.
- **Problem:** one sentence. What hurts.
- **Solution:** one sentence. What changes.
- **Deletes:** what goes away — wrappers, duplicate helpers, replaced tests. A candidate that deletes nothing says why it still earns its place.
- **Wins:** bullets of six words or fewer, in vocabulary terms.
- **ADR callout** (if applicable): one line in an amber-tinted box.

If a diagram needs a paragraph to be understood, redraw the diagram.

## Diagram patterns

Pick the pattern that fits the candidate, and vary them across the report.

### Mermaid graph (dependencies and call flow)

Use a `flowchart` when the point is "X calls Y calls Z, and look at the mess." Wrap it in a Tailwind card. Use `classDef` to colour leaking edges red and the deep module dark. Sequence diagrams suit "before: 6 round-trips; after: 1."

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[order_handler] --> B[order_validator]
      B --> C[order_repo]
      C -.leak.-> D[pricing_client]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```

### Hand-built boxes and arrows

Modules as bordered `<div>`s; arrows as inline SVG `<line>` or `<path>` elements positioned over a relative container. Use this when the "after" should read as one thick-bordered deep module with greyed-out internals, which Mermaid won't render with the right weight.

### Cross-section (layered shallowness)

Stack horizontal bands (`h-12 border-l-4`) to show the layers a call passes through. Before: six thin bands each doing nothing. After: one thick band labelled with the consolidated responsibility.

### Mass diagram (interface as wide as implementation)

Two rectangles per module: interface surface and implementation. Before: the interface rectangle is nearly as tall as the implementation. After: a short interface over a tall implementation. Size the rectangles by what a caller must learn, not by line count.

### Call-graph collapse

Before: a tree of calls as nested boxes. After: the same tree collapsed into one box, with the now-internal calls faded inside it.

## Style guidance

- Editorial, not corporate dashboard. Generous whitespace; `font-serif` headings work well with stone and slate.
- Colour sparingly: one accent (emerald or indigo), red for leaks, amber for warnings.
- Keep diagrams about 320px tall so before and after sit side by side.
- Use `text-xs uppercase tracking-wider` for module labels inside diagrams so they read as schematic.
- The only scripts are the Tailwind CDN and the Mermaid import. No app code and no interactivity.

## Top recommendation section

One larger card: the candidate's name, one sentence on why it comes first, and an anchor link to its card.

## Tone

Plain, concise English, with the architecture nouns taken from [DESIGN-VOCABULARY.md](DESIGN-VOCABULARY.md) and the domain nouns from the repo's `GLOSSARY.md`.

**Use exactly:** module, interface, implementation, depth, deep, shallow, seam, adapter, port, leverage, locality.

**Never substitute:** component, service, unit (for module) · API, signature (for interface) · boundary (for seam) · layer, wrapper (when you mean module).

**Phrasings that fit:**

- "Order intake module is shallow: interface nearly matches the implementation."
- "Pricing leaks across the seam."
- "Deepen: one interface, one place to test."
- "Two adapters justify the seam: HTTP in production, in-memory in tests."

**Wins** name the gain in vocabulary terms: _"locality: bugs concentrate in one module"_, _"leverage: one interface, N call sites"_, _"deletes four pass-through modules"_, _"interface fully typed, no `Any`"_. Don't write "easier to maintain", "cleaner code", or "fewer lines"; none of them is a reason.

No hedging and no throat-clearing. If a sentence could be a bullet, make it one. If a bullet could be cut, cut it.
