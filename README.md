# NANDA Town: Message Loss in a Supply Chain

## Pre-run experiment plan

### Choice

I chose NANDA Town's built-in `supply_chain` scenario. It models goods moving through four roles: supplier, manufacturer, distributor, and retailer.

For the experiment, I will change exactly one supported setting:

```yaml
failures:
  message_drop: 0.20
```

The built-in scenario uses `message_drop: 0.0`. All other settings, including seed `42`, will remain unchanged.

### Why this setting

I previously took part in the Beer Game, a supply-chain simulation where we could see the bullwhip effect: a small disruption or delay in information could grow as it moved through the chain. NANDA Town replaces the human participants with AI agents, so I chose message loss to explore whether unreliable communication creates a similar amplification effect in an AI setting.

This question also connects to what I want to build after the course: agentic infrastructure and multi-agent orchestration for resilience, sustainability, and energy problems. These domains are multi-actor and coordination-intensive. The [OECD documents](https://www.oecd.org/content/dam/oecd/en/publications/reports/2023/07/mapping-institutional-arrangements-for-infrastructure-governance-in-oecd-countries_dfe01d89/31825d0d-en.pdf) how infrastructure responsibilities can span sectors and levels of government, while the [IEA recommends](https://www.iea.org/reports/secure-energy-transitions-in-the-power-sector) coordination across jurisdictions and the electricity value chain, supported by shared planning and information tools.

This scenario is therefore a small test of a broader problem: when communication between independent AI agents is interrupted, does uneven access to information create disruption that compounds across the workflow and reduces end-to-end value delivery?

### Hypothesis

With no message loss, I expect every item to complete the four-stage workflow and the scenario validators to pass.

With a 20% message-drop probability, I expect the completion rate to fall by more than 20%. If a communication failure at one stage disrupts later handoffs, its effect will be amplified across the AI-agent supply chain, resembling the pattern I observed in the Beer Game. Because the seed is fixed, I expect each configuration to produce the same trace if it is rerun.

This is a test for a similar amplification pattern, not a claim that the scenario measures the classical bullwhip effect exactly. The Beer Game tracks changing orders and inventory, while this experiment tracks whether messages and goods complete a multi-stage AI workflow. It also does not measure financial value creation or capture directly; successful end-to-end delivery is the narrower proxy used here.

### Method

1. Run the unmodified built-in `supply_chain` scenario once as the baseline.
2. Copy the scenario and change only `failures.message_drop` from `0.0` to `0.20`.
3. Run the modified scenario once.
4. Compare summaries, reports, validators, and relevant trace events.
5. Investigate any result that does not match the hypothesis before drawing a conclusion.

Generated traces and HTML reports will be used as evidence but will not be committed to keep the submission small.

### Use of AI

I am using OpenAI Codex to help interpret the documentation, design a controlled experiment, run the commands, inspect the traces, and draft this explanation. I reviewed the experimental choice and approved it before any run was performed.
