        ---
        name: "b01-gbrain--ecommerce"
        description: >
          🛒 Commerce Intelligence Brain — Self-wiring product and customer knowledge graph for e-commerce operations.
          Derived from gbrain (garrytan/gbrain). Product optimisation, conversion rate, customer journey.
        version: "1.0.0"
        domain: ecommerce
        tags: ["ecommerce", "retail", "shopify", "conversion", "ux"]
        source_concept: "Commerce Intelligence Brain"
        license: MIT
        ---

        # 🛒 Commerce Intelligence Brain

        > **Self-wiring product and customer knowledge graph for e-commerce operations**
        > Derived from _gbrain (garrytan/gbrain)_ — self-wiring AI knowledge graph brain — 29 skills, hybrid search, entity enrichment

        ## Available Skills

        - `/product-ingest` — Ingest product specs, reviews and sales data — extract attributes and link entities
- `/customer-graph` — Build customer relationship graph: segments, LTV, purchase patterns, backlinks
- `/competitor-track` — Track competitor products, prices and promotions with auto-entity linking
- `/review-ingest` — Process customer reviews → extract sentiment, issues, entity references
- `/inventory-brain` — Store inventory levels, supplier links, reorder triggers and demand patterns
- `/campaign-ingest` — Ingest marketing campaign data — link to products, audiences and conversions
- `/returns-query` — Query brain for return patterns, root causes and product quality signals
- `/pricing-signal` — Detect pricing opportunities from brain: competitor gaps, elasticity patterns

        ## Interaction Pattern

        ```
        ① Scope    — confirm target, depth and output format
        ② Execute  — live progress with block-character bar
        ③ Findings — structured table sorted by impact
        ④ Actions  — quick wins → medium-term → strategic
        ⑤ Next     — suggested follow-up skill
        ```

        ## UI Conventions

        | Symbol | Meaning          |
        |--------|------------------|
        | ✓      | Pass / complete  |
        | ✗      | Fail / critical  |
        | ⚠      | Warning / review |
        | ⟳      | In progress      |
        | 🔴🟠🟡🟢 | Severity levels |

        Progress: `[████████░░] 80%`

        ## Quick Install

        ```bash
        cp -r . ~/.claude/skills/b01-gbrain--ecommerce/
        # In Claude Code:
        /read ~/.claude/skills/b01-gbrain--ecommerce/SKILL.md
        ```
