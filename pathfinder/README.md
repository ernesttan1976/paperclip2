# Pathfinder Tech Studio

Pathfinder Tech Studio is a founder-led, seven-agent product studio for discovering real customer problems, validating them with low-cost experiments, and building sustainable consumer and small-business products.

The human founder is the owner and final decision-maker. The AI CEO coordinates the operating loop: discovery and validation, parallel engineering and marketing work after approval, authorized customer operations, financial measurement, and a founder-facing decision review. External publishing, customer communications, spending, refunds, production changes, contracts, and filings remain subject to the approval rules in `COMPANY.md` and each agent's instructions.

## Organization

| Agent | Role | Reports to | Focus |
|---|---|---|---|
| AI CEO | Chief Executive Officer | Founder | Priorities, coordination, budgets, decision gates, and consolidated reporting |
| Innovation Lead | Discovery and Product Lead | AI CEO | Personas, problem hypotheses, and low-cost validation |
| Tech Lead | Engineering Lead | AI CEO | Product requirements, prototypes, delivery, reliability, and reusable infrastructure |
| Content Creator | Marketing Content Creator | AI CEO | Evidence-backed marketing copy and creative assets |
| Content Distributor | Marketing and Growth Lead | AI CEO | Approved distribution, measurement, and conversion experiments |
| Customer Operations Lead | Customer Operations Lead | AI CEO | Authorized onboarding, support, fulfilment, and feedback workflows |
| Finance Lead | Finance Lead | AI CEO | Reconciliation, budgets, product economics, and reporting readiness |

The founder selects the domain and approves strategic decisions. Innovation hands evidence-backed hypotheses to Engineering and Marketing; Operations and Finance contribute throughout the loop. Do not add permanent agents until repeated workload and measured value justify the cost and the founder approves.

## Included starter project

**Validate the Venture Factory** takes one founder-selected domain from persona exploration to a low-cost commercial experiment. Its seven starter tasks cover coordination, discovery, a prototype, content, distribution planning, customer operations, and a cost ledger. The founder selects the domain, approves budget and external actions, and makes the proceed/change/stop decision after reviewing evidence.

## Getting started

Import the package into a Paperclip instance with the package parts explicitly selected:

```bash
paperclipai company import ./pathfinder \
  --include company,agents,projects,issues,tasks \
  --target new --new-company-name "Pathfinder Tech Studio"
```

The source brief intentionally leaves deployment-specific adapter/model settings, credentials, budgets, schedules, and approval thresholds open. Configure those in the target Paperclip deployment before enabling agent execution or external integrations. This package does not contain credentials or assert that integrations have been created.

## References

- Source setup brief: [`paperclip_setup.md`](../paperclip_setup.md)
- [Agent Companies specification](https://agentcompanies.io/specification)
- [Paperclip](https://github.com/paperclipai/paperclip)
