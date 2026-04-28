        # 🛒 Examples — Commerce Intelligence Brain

        ## Quick Command Example

        ```bash
        /product-ingest my-target --output md
        ```

        **Output:**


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

        ## Workflow Example

        ```bash
        /workflows:commerce-brain-init my-target --scope full
        ```

        ```
        ╔══════════════════════════════════════════════════════════╗
        ║  Step 1/5  Discovery   ✓  Done                          ║
        ║  Step 2/5  Analysis    ✓  Done                          ║
        ║  Step 3/5  Planning    ⟳  Running …                    ║
        ║  [████████████░░░░░░]  60%   ETA ~12 min                ║
        ╚══════════════════════════════════════════════════════════╝
        ```

        ## Tips

        1. Start with `/product-ingest` for a quick overview.
        2. Use `--scope quick` for fast scans, `--scope full` for production.
        3. Chain: run analysis first → use findings as input for planning.
        4. `--output html` generates a stakeholder-ready report.
