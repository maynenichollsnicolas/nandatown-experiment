# NANDA Town: Message Loss in a Supply Chain

## Experiment

### Choice

I chose NANDA Town's built-in `supply_chain` scenario. It models goods moving through four roles: supplier, manufacturer, distributor, and retailer.

For the experiment, I changed exactly one supported setting:

```yaml
failures:
  message_drop: 0.20
```

The built-in scenario uses `message_drop: 0.0`. All other scenario content, including seed `42`, is unchanged. A direct diff against the packaged YAML contains only this line.

### Why this setting

I previously took part in the Beer Game, a supply-chain simulation where we could see the bullwhip effect: a small disruption or delay in information could grow as it moved through the chain. NANDA Town replaces the human participants with AI agents, so I chose message loss to explore whether unreliable communication creates a similar amplification effect in an AI setting.

This question also connects to what I want to build after the course: agentic infrastructure and multi-agent orchestration for resilience, sustainability, and energy problems. These domains are multi-actor and coordination-intensive. The [OECD documents](https://www.oecd.org/content/dam/oecd/en/publications/reports/2023/07/mapping-institutional-arrangements-for-infrastructure-governance-in-oecd-countries_dfe01d89/31825d0d-en.pdf) how infrastructure responsibilities can span sectors and levels of government, while the [IEA recommends](https://www.iea.org/reports/secure-energy-transitions-in-the-power-sector) coordination across jurisdictions and the electricity value chain, supported by shared planning and information tools.

For a Latin American interpretation, a dropped message is a proxy for a planning or operational update that is missing, late, or incompatible at an institutional boundary—not merely an internet outage. The [Inter-American Development Bank](https://publications.iadb.org/en/unlocking-grid-how-ensure-reliable-and-sustainable-energy-latin-americaand-caribbean) identifies institutional fragmentation and weak coordination as persistent obstacles in regional transmission planning.

This scenario is therefore a small test of a broader problem: when communication between independent AI agents is interrupted, does uneven access to information create disruption that compounds across the workflow and reduces end-to-end value delivery?

### Pre-run hypothesis

I recorded and committed this hypothesis before either run:

With no message loss, I expect every item to complete the four-stage workflow and the scenario validators to pass.

With a 20% message-drop probability, I expect the completion rate to fall by more than 20%. If a communication failure at one stage disrupts later handoffs, its effect will be amplified across the AI-agent supply chain, resembling the pattern I observed in the Beer Game. Because the seed is fixed, I expect each configuration to produce the same trace if it is rerun.

This is a test for a similar amplification pattern, not a claim that the scenario measures the classical bullwhip effect exactly. The Beer Game tracks changing orders and inventory, while this experiment tracks whether messages and goods complete a multi-stage AI workflow. It also does not measure financial value creation or capture directly; successful end-to-end delivery is the narrower proxy used here.

### Method

1. Run the unmodified built-in `supply_chain` scenario once as the baseline.
2. Copy the scenario and change only `failures.message_drop` from `0.0` to `0.20`.
3. Run the modified scenario once.
4. Compare summaries, reports, validators, and relevant trace events.
5. Investigate any result that does not match the hypothesis before drawing a conclusion.

Generated traces and HTML reports were used as evidence but are not committed, keeping the submission small.

### Reproduce

The experiment used Python 3.12.13 and `nest-core[plugins]==0.1.4`.

```bash
python3.12 -m venv .venv
.venv/bin/pip install "nest-core[plugins]==0.1.4"
.venv/bin/nest doctor
.venv/bin/nest run supply_chain -o /tmp/supply_chain_baseline.jsonl
.venv/bin/nest run scenarios/supply_chain_message_drop.yaml -o /tmp/supply_chain_message_drop.jsonl
.venv/bin/nest inspect /tmp/supply_chain_baseline.jsonl
.venv/bin/nest inspect /tmp/supply_chain_message_drop.jsonl
```

### Evidence

| Observation | Baseline | 20% message loss |
| --- | ---: | ---: |
| Materials delivered | 15/15 | 3/15 |
| Item completion rate | 100% | 20% |
| Attempted sends | 60 | 29 |
| Messages received | 60 | 17 |
| Messages dropped | 0 | 12 |
| NANDA message delivery rate | 100% | 58.6% |
| `supply_chain_pipeline` | PASS | PASS |
| `supply_chain_no_lost` | PASS | FAIL |

The modified validator reported that 12 of 15 materials were not delivered: two losses in round 1, one in round 2, and all three materials lost in each of rounds 3–5.

### Investigation

The result was more severe than I expected. The 20% setting is an independent probability for every attempted send; it does not guarantee that exactly 20% of a small run will be dropped. With seed `42`, nine of the first 15 messages were lost between the supplier and manufacturer. Under a simple binomial model, nine or more losses out of 15 attempts at a 20% rate occur about 0.08% of the time. The fixed seed made this unusual cluster repeatable.

The losses then cascaded. Only six materials reached the manufacturer, five products reached the distributor, and three shipments reached the retailer. Because failed items generated no later messages, the modified run attempted only 29 sends rather than the baseline's 60; 12 of those 29 attempts were dropped.

The reported 58.6% `delivery_rate` initially looked inconsistent with only 20% of items completing. Reading the metric implementation resolved this: it is the fraction of attempted messages received (`17/29`), not the fraction of materials delivered. The validator's `3/15` result is the relevant end-to-end completion measure. Likewise, `supply_chain_pipeline` passed because every item that did arrive had evidence of the required hops; it does not claim that every starting material arrived.

### Conclusion

The hypothesis was supported in this seeded run: adding a 20% per-message failure probability reduced completed deliveries by 80%, from 15 to 3. The serial workflow amplified early communication losses because a missing handoff prevented all downstream work for that item. However, the unusually large cluster of first-hop drops means this run does not estimate the typical effect of a 20% loss rate. A larger follow-up would compare many seeds, but that is intentionally outside this one-change exercise.

This resembles the amplification I observed in the Beer Game, but it is not the classical bullwhip effect. NANDA Town does not model changing orders, inventory, retries, message delays, financial value capture, or the institutional details of Latin American infrastructure. It demonstrates a narrower point: missing information can compound across an interdependent AI-agent workflow.

### Use of AI

I used OpenAI Codex to help interpret the documentation, verify the supported settings, research the infrastructure and energy framing, create the controlled scenario, run the commands, inspect simulator and validator behavior, calculate comparisons, and draft this explanation. I reviewed and approved the experimental choice and hypothesis before either run was performed.
