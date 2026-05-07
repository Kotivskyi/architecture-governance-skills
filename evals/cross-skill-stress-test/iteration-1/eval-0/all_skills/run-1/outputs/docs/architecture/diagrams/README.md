# C4 Diagrams — index

> **Producer:** `c4-architecture` skill.
>
> The canonical C4 diagrams for this system are **embedded in the
> iSAQB views** (one diagram per view), so the diagram and its
> narrative context never drift. The files in this directory are
> thin pointers — they exist so a reader looking for "the C4
> diagrams" can find them in one place.

| C4 Level | Diagram | Lives in |
|----------|---------|----------|
| 1 — System Context | C4Context | [`../views/context-view.md`](../views/context-view.md#diagram--c4-level-1-system-context) |
| 2 — Container | C4Container | [`../views/building-block-view.md`](../views/building-block-view.md#diagram--c4-level-2-container) |
| 3 — Component | C4Component | **Not produced in v1.** Per c4-architecture guidance, Context + Container are sufficient until the Partner API service grows a non-trivial second internal subsystem (e.g. policy engine). Decision noted in [`../views/building-block-view.md`](../views/building-block-view.md). |
| Dynamic | C4Dynamic | [`../views/runtime-view.md`](../views/runtime-view.md#diagram--c4-dynamic-numbered-request-flow) |
| Deployment | C4Deployment | [`../views/deployment-view.md`](../views/deployment-view.md#diagram--c4-deployment-production) |

## Why diagrams live in the views, not here

The iSAQB views (Context / Building-Block / Runtime / Deployment) and
the C4 levels (Context / Container / Dynamic / Deployment) are
near-isomorphic for this system. To avoid two copies of the same
Mermaid block drifting, **the iSAQB view file owns the diagram** and
the table above points to it.

If a future tool needs raw `.mmd` files for offline rendering, generate
them from the embedded blocks; do not hand-maintain a second copy.
