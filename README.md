# n8n Workflow Studio

Browser-based visual organizer for exported n8n workflow JSON. Ukrainian interface, no AI service or n8n API connection.

## Use

- Open the [GitHub Pages site](https://zlo0y.github.io/n8n-workflow-studio/) once Pages is enabled, or download [index.html](./index.html) using GitHub's Download raw file button and open it locally.
- Try the synthetic demo, or import a workflow JSON (up to 20 MB).
- Review or edit the suggested logical groups, compose, compare before/after, search and adjust node positions.
- Validate and download a new JSON. The original file is not overwritten.

## Privacy and safety

This public repository contains only the generic editor, synthetic demo, tests and documentation. Do not commit actual workflow exports, credentials, pin data, internal addresses or customer records, including in issues and pull requests. The editor reads local files in browser memory, uses a restrictive Content Security Policy, has no telemetry, API calls, external runtime dependencies or persistent storage. Automated tests check the reviewed HTML blob and browser behavior using synthetic data. GitHub Pages itself is a public host; browser extensions, account compromise, future code changes and shared-origin risks are outside these checks. For confidential data use the reviewed downloaded HTML offline, in a clean browser profile. Do not paste or upload real secrets here.

The layout is approximate and grouping uses heuristics, not AI. Structural validation does not guarantee equivalent execution in n8n. Native canvas groups are not supported. Never import into or execute on production without review and separate approval.

## Development

The published HTML is self-contained. Changes to the approved HTML require reviewing the diff, updating the expected Git blob in tests/security.mjs, and passing all CI checks. The public editor is not linked to any private repository or deployment credentials. No automatic merging of third-party contributions is intended. GitHub Pages can serve main / (root); .nojekyll disables Jekyll processing.

Tests: node tests/security.mjs; npm install --ignore-scripts --no-save --package-lock=false playwright-core@1.58.2; node tests/browser.mjs (Chrome installed).

## Canvas v0.2

Connected ports use the actual connection type and index. Known IF, Switch, Merge and Loop ports have labels; AI edges use auxiliary top/bottom handles and dashed lines. Backward connections use rounded return routes; node icons are generic glyphs. Unconnected ports are inferred without the n8n node registry, and obstacle avoidance is approximate. This is a visual organizer, not an n8n execution engine.

## Studio v0.3

Edit group titles and colors visually, move nodes between groups, add or remove empty groups, and import/export grouping plans. Drag a generated block by its header to move its members. Undo/redo retains up to 30 layout changes; it does not undo plan text edits. Original notes remain locked. Empty groups are omitted on compose. Validation still blocks unsafe workflow exports.

## Studio v0.4

Each canvas has a clickable minimap, local vector type symbols, and approximate geometry metrics: node overlap, edges through other nodes, independent crossing edge pairs, and node bounding area. Main routes try deterministic alternate rounded lanes when obstructed or crossing earlier routes. The heuristic is greedy; shared-endpoint crossings and collinear overlaps are not counted. Expensive calculations are limited above 500 nodes / 700 edges; pair crossing calculations above 250 edges are omitted. During dragging, routes are simplified and refined on release. Group suggestions additionally recognize long dashes and common AI/database types. No changes to workflow connections, core verifier, or network policy.

## Studio v0.5 — native-style preview

Replaces the v0.4 artificial obstacle-routing feature: paths now depend only on endpoint positions using n8n-style Bezier and approximate backwards SmoothStep routing. The new coordinate refinement moves nodes, not lines, and verifies the original JSON, branch ordering, and generated group bounds. It is bounded and may leave unresolved intersections. The exact installed n8n release and port metadata are not yet matched, so this is not pixel-perfect parity. References: n8n Canvas getEdgeRenderData (commit 2b3194764b835a27e2c3bf971ec63d58189271dc), Vue Flow geometry (8f609f99842cd97717dfb6e849fecce4a1b8c67f). All processing stays offline. No production changes.

## Studio v0.6 — pinned standard Canvas profile

The preview uses the geometry rules of n8n 2.32.7 (source commit d41997d2d18fae6d73e3aa4f65d4659431f19769): top-left JSON positions, 96px default node size, multi-port height scaling, configuration node size and bottom port spacing. Fit bounds include connection paths. The profile assumes standard, non-experimental Canvas. Unconnected port metadata, exact handle boundary, special render types, icons and browser pixel parity remain approximate. Geometry rules are version-specific; verify actual n8n version and review the result in an isolated instance before importing into production. Bounded coordinate-only refinement and original workflow verification remain unchanged except for the larger trial budget.

## Studio v0.7 — Smart Layout

Compare 12 deterministic combinations of internal block layouts and block ordering against the classic baseline. Uses source coordinates, graph adjacency and horizontal packing to reduce total line length and area. Reject invalid branch ordering and additional node/note overlaps. For nonzero baseline hit/crossing counts, allow a bounded increase of at most 5% (minimum one); zero remains zero. Select by weighted normalized geometry score, then refine coordinates. The UI offers Smart Layout / Classic and a candidate report (before final refinement). Search is bounded to 2–40 groups and existing graph size limits. No global optimality or execution guarantee. Standard n8n 2.32.7 geometry remains approximate. No backend, private data, custom edge routes or live n8n access.

## Studio v0.8 — Native Canvas

Version-scoped port facts for selected n8n 2.32.7 nodes (Manual Trigger, Code, HTTP Request, XML, Postgres, Merge v3, IF, Convert to File, Loop Over Items, Wait, Filter, Stop And Error). Connected ports remain authoritative; conflicts and inferred metadata are marked. Lucide and Simple Icons artwork is included with notices; no proprietary n8n icon redistribution. New cycle/parallel-lane candidates preserve original connections and are validated against original branch ordering. Up to 15 candidates plus baseline; single-group plans evaluate five candidates plus baseline. Incremental metric updates produce the same values as full recomputation, and dragging avoids unnecessary sampling. No runtime integration, no private data, no claim of exact native pixel parity. See THIRD_PARTY_NOTICES.md.
