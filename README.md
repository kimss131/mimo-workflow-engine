# MiMo Workflow Engine

An event-driven automation engine that lets AI agents define and execute complex workflows.

## Workflow Format (YAML)
```yaml
name: "Gas Alert"
trigger:
  type: chain_event
  chain: ethereum
  event: gas_price_below
  threshold: 20  # gwei
conditions:
  - wallet_balance_eth > 0.01
actions:
  - type: agent_task
    prompt: "Bridge 0.005 ETH to Base using Relay.link"
  - type: notify
    platform: telegram
    message: "Gas low — bridged to Base"
```

## Features
- YAML-based workflow definitions
- Multiple trigger types (cron, chain event, webhook, price)
- MiMo-powered condition evaluation
- Parallel action execution
- Workflow versioning and rollback

## Tech Stack
- Node.js + TypeScript
- SQLite for state
- MiMo LLM for complex condition evaluation

## License
MIT
