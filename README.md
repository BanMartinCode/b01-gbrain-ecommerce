        # 🛒 Commerce Intelligence Brain

        ![Domain](https://img.shields.io/badge/Domain-E-commerce%20&%20Retail-orange?style=for-the-badge)
        ![Skills](https://img.shields.io/badge/Skills-8-blue?style=for-the-badge)
        ![Workflows](https://img.shields.io/badge/Workflows-3-orange?style=for-the-badge)
        ![Source](https://img.shields.io/badge/Source-gbrain%20(garrytan/gbrain)-grey?style=for-the-badge)
        ![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

        > **Self-wiring product and customer knowledge graph for e-commerce operations**

        Adapted from **gbrain (garrytan/gbrain)** — _self-wiring AI knowledge graph brain — 29 skills, hybrid search, entity enrichment_

        ---

        ## What This Does

        Product optimisation, conversion rate, customer journey.

        This collection brings the **Commerce Intelligence Brain** approach to E-commerce & Retail work,
        providing **8 domain-specific skills** and **3 end-to-end workflows**
        with structured output and live progress tracking.

        ---

        ## Skills

        | Skill | Description |
        |-------|-------------|
        | `/product-ingest` | Ingest product specs, reviews and sales data — extract attributes and link entities |
| `/customer-graph` | Build customer relationship graph: segments, LTV, purchase patterns, backlinks |
| `/competitor-track` | Track competitor products, prices and promotions with auto-entity linking |
| `/review-ingest` | Process customer reviews → extract sentiment, issues, entity references |
| `/inventory-brain` | Store inventory levels, supplier links, reorder triggers and demand patterns |
| `/campaign-ingest` | Ingest marketing campaign data — link to products, audiences and conversions |
| `/returns-query` | Query brain for return patterns, root causes and product quality signals |
| `/pricing-signal` | Detect pricing opportunities from brain: competitor gaps, elasticity patterns |

        ---

        ## Workflows

        | Workflow | Description |
        |----------|-------------|
        | `commerce-brain-init` | Bootstrap: ingest catalogue → customer segments → competitor data → crons |
| `launch-brief` | Product launch: query competitive landscape → generate positioning brief |
| `seasonal-prep` | Pre-season: query demand patterns → build inventory plan → campaign brief |

        ---

        ## UI Preview


```
╔══════════════════════════════════════════════════╗
║  Commerce Brain  —  "wireless headphones market" ║
╠══════════════════════════════════════════════════╣
║  Product graph …     [██████] 100%  847 entities ║
║  Competitor data …   [████░░]  78%               ║
║  Customer patterns …[██████] 100%                ║
╚══════════════════════════════════════════════════╝

Market intelligence summary:
  Avg price band:  $89–$149  (our SKU: $129 ✓ in range)
  Top complaint:   "battery life" — 34% of 1-star reviews
  Opportunity:     "noise cancelling under $100" — gap in market
  Rising segment:  "sports / workout" +22% MoM search volume
```

        ---

        ## How It Works

        Every skill follows the same 5-step interaction:

        ```
        ① Scope Confirmation   verify target + options
        ② Live Progress        [████████░░] 80%
        ③ Structured Findings  table sorted by impact (🔴🟠🟡🟢)
        ④ Action Plan          quick wins → medium-term → strategic
        ⑤ Next Steps           suggested follow-up skills
        ```

        ---

        ## Install

        ```bash
        # Copy to Claude skills directory
        cp -r . ~/.claude/skills/b01-gbrain--ecommerce/

        # Load in Claude Code session
        /read ~/.claude/skills/b01-gbrain--ecommerce/SKILL.md
        ```

        ## Source

        Derived from **gbrain (garrytan/gbrain)** — self-wiring AI knowledge graph brain — 29 skills, hybrid search, entity enrichment.
        Original patterns adapted and domain-specialised for E-commerce & Retail.

        ---
        MIT License
