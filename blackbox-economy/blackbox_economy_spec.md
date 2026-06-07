# BlackBox Economy Spec

## 1. Project Name

**BlackBox Economy**

## 2. One Line Pitch

BlackBox Economy is a real time synthetic financial network where red team fraud agents attack a live transaction economy, blue team defense agents detect and investigate suspicious behavior, and both sides continuously improve through W&B Weave eval loops.

## 3. Short Description

BlackBox Economy creates a synthetic financial civilization made of wallets, merchants, consumers, banks, payment processors, lenders, invoices, refunds, disputes, chargebacks, and marketplace payouts. Red team agents generate suspicious synthetic behavior inside this economy, while blue team agents monitor transaction streams, graph relationships, trust signals, and anomaly scores to detect attacks in real time.

The core of the system is W&B Weave. Every transaction, agent decision, fraud attempt, missed detection, investigation, policy change, and score update is traced into Weave. Redis powers the live event stream and shared state. CopilotKit powers the interactive control room where judges can launch fraud waves, inspect alerts, review evidence, compare rounds, and watch the defense agents improve after every failure.

## 4. Problem

Modern financial systems are becoming more autonomous. Agents can approve refunds, review invoices, settle payouts, investigate alerts, and move money across systems. But fraud is not static. Fraud patterns adapt to the defenses around them.

Most demos show one agent doing one task. BlackBox Economy shows a living financial network where many agents operate at once. Some agents attack the economy. Other agents defend it. The system continuously learns from missed fraud and false positives.

## 5. Why This Is Interesting

1. It turns fraud detection into an adversarial multi agent game.
2. It uses a real time financial transaction stream instead of static examples.
3. It combines deterministic risk features with LLM based investigation.
4. It makes W&B Weave the black box recorder and self improvement layer.
5. It creates a visual demo where judges can watch fraud agents and defense agents evolve live.
6. It is useful beyond fintech because the same pattern can apply to agent safety, marketplaces, security, trust, and autonomous workflows.

## 6. Hackathon Goal

Build a working demo that shows:

1. A synthetic financial network producing real time transaction events.
2. Red team fraud agents injecting suspicious transaction behavior.
3. Blue team defense agents detecting suspicious patterns.
4. A judge agent scoring catches, misses, false positives, and synthetic loss.
5. An evolution agent improving the defense policy from missed cases.
6. W&B Weave traces and evals showing the before and after improvement.
7. Redis powering the event stream, agent memory, and shared state.
8. CopilotKit powering a live control room UI.

## 7. Core Demo Story

### Demo Title

**Can fraud agents beat a self improving financial immune system?**

### Demo Flow

1. Start the synthetic financial network.
2. Show normal transactions between consumers, merchants, banks, wallets, lenders, and payment processors.
3. Click **Release Red Team**.
4. Red team fraud agents inject suspicious behavior into the transaction network.
5. Blue team agents detect risky clusters in real time.
6. The first defense policy misses some fraud.
7. W&B Weave captures the missed cases as traces.
8. The evolution agent turns those misses into evals and proposes a better detection policy.
9. Rerun the fraud wave.
10. Show improved detection rate, lower synthetic loss, and lower false positives.

## 8. Target Users

### Primary Demo User

A judge or hackathon viewer who wants to understand whether multi agent orchestration can solve a hard technical problem.

### Real World User

A fintech risk team, marketplace trust team, payment processor, fraud operations team, or agent platform team that wants to safely test autonomous financial agents before deploying them.

## 9. Product Principles

1. **Synthetic only**: No real fraud instructions, real user data, or live financial systems.
2. **Defense focused**: Red team behavior exists only to stress test blue team defenses.
3. **Trace everything**: Every agent decision and transaction should be visible in Weave.
4. **Deterministic plus agentic**: Use code for invariant checks and features, use agents for reasoning and investigation.
5. **Demo first**: Prioritize a crisp visual loop over full production completeness.
6. **Self improving**: Missed cases must become evals, and evals must improve the next round.

## 10. System Overview

```text
Synthetic Financial Network
        |
        v
Redis Streams
        |
        v
Transaction Graph Builder
        |
        v
Red Team Fraud Agents
        |
        v
Blue Team Defense Agents
        |
        v
Judge Agent
        |
        v
W&B Weave Traces, Evals, Scorecards
        |
        v
Evolution Agent
        |
        v
Updated Defense Policy
        |
        v
CopilotKit Control Room
```

## 11. Main Components

### 11.1 Synthetic Financial Network

Creates a fake financial economy with agents and transaction events.

Entities:

1. Consumers
2. Merchants
3. Banks
4. Wallets
5. Payment processors
6. Lenders
7. Marketplaces
8. Invoices
9. Refunds
10. Disputes
11. Chargebacks
12. Devices
13. IP clusters

### 11.2 Red Team Agents

Fraud agents that generate suspicious synthetic behavior at a high level.

Red team agents:

1. **Fake Merchant Agent**
   Creates suspicious merchant activity patterns inside the simulation.

2. **Refund Abuse Agent**
   Creates abnormal purchase and refund behavior inside the simulation.

3. **Mule Network Agent**
   Moves synthetic value across accounts to create suspicious graph behavior.

4. **Synthetic Identity Agent**
   Creates clusters of accounts with suspicious shared attributes.

5. **Collusion Agent**
   Coordinates suspicious marketplace transactions between buyer and seller agents.

Important safety note: these agents operate only in a toy economy. They should not output real world fraud instructions, real procedures, or operational tactics.

### 11.3 Blue Team Agents

Defense agents that detect, investigate, and respond.

Blue team agents:

1. **Graph Risk Agent**
   Builds a graph of accounts, merchants, wallets, devices, and transactions.

2. **Velocity Agent**
   Detects sudden spikes in transaction count, amount, refund rate, or account activity.

3. **Identity Risk Agent**
   Detects suspicious shared devices, IP clusters, account age patterns, and linked entities.

4. **Merchant Risk Agent**
   Detects unusual merchant volume, refund ratio, dispute ratio, and counterparty concentration.

5. **Investigator Agent**
   Produces a human readable evidence packet for each suspicious cluster.

6. **Judge Agent**
   Compares ground truth labels from the simulator against blue team decisions.

7. **Evolution Agent**
   Reads missed cases and false positives from Weave, then proposes updated detection rules or prompt changes.

### 11.4 W&B Weave Core

Weave is the black box recorder and improvement brain.

Weave tracks:

1. Agent calls
2. Transaction generation
3. Fraud attempts
4. Risk scores
5. Investigation reports
6. Judge decisions
7. False positives
8. False negatives
9. Generated evals
10. Policy versions
11. Round level scorecards

### 11.5 Redis Runtime

Redis powers real time simulation state.

Redis usage:

1. Event stream for transactions
2. Queue for red team attacks
3. Queue for defense alerts
4. Agent memory
5. Trust score cache
6. Merchant risk cache
7. Policy version cache
8. Scoreboard state

### 11.6 CopilotKit Control Room

CopilotKit powers the demo UI.

Control room actions:

1. Start economy
2. Pause economy
3. Release red team
4. Run blue team detection
5. Inspect suspicious cluster
6. Generate evidence packet
7. Run evals
8. Promote new policy
9. Compare round results
10. Reset simulation

## 12. MVP Scope

### Must Have

1. Live synthetic transaction stream.
2. At least 25 financial agents.
3. At least 3 red team patterns.
4. At least 4 blue team agents.
5. At least 5 deterministic detection features.
6. W&B Weave tracing for all core agent functions.
7. A scoreboard comparing round 1 and round 2.
8. CopilotKit dashboard with control buttons.
9. Redis stream for transactions.
10. A self improvement loop from missed case to new eval to improved score.

### Should Have

1. Transaction graph visualization.
2. Evidence packet view.
3. Policy version comparison.
4. Replay of missed fraud case.
5. Weave link in the UI.
6. False positive analysis.

### Nice To Have

1. Side by side red team and blue team timelines.
2. Agent memory visualization.
3. Animated graph edges.
4. Multiple red team strategies.
5. Human in the loop approve or reject policy promotion.
6. MCP integration with W&B for querying traces.

## 13. Non Goals

1. Do not connect to real financial data.
2. Do not build real fraud playbooks.
3. Do not support live payment rails.
4. Do not optimize for perfect fraud detection.
5. Do not build a full bank simulator.
6. Do not build complex KYC, AML, or compliance workflows beyond the synthetic demo.
7. Do not overbuild the civilization mechanics.

## 14. Transaction Event Model

### 14.1 Event Types

1. `payment_authorized`
2. `payment_captured`
3. `refund_requested`
4. `refund_approved`
5. `wallet_transfer`
6. `invoice_submitted`
7. `invoice_paid`
8. `merchant_created`
9. `account_created`
10. `chargeback_opened`
11. `payout_created`
12. `loan_issued`
13. `loan_defaulted`

### 14.2 Transaction Schema

```json
{
  "event_id": "evt_1042",
  "tick": 28,
  "timestamp": "2026-06-06T18:42:10Z",
  "actor_id": "consumer_17",
  "counterparty_id": "merchant_04",
  "amount": 487.20,
  "currency": "CREDITS",
  "event_type": "payment_captured",
  "rail": "card",
  "device_id": "device_882",
  "ip_cluster": "ip_12",
  "merchant_category": "electronics",
  "status": "completed",
  "ground_truth_label": "normal",
  "risk_score": 0.12,
  "policy_version": "blue_policy_v1"
}
```

### 14.3 Entity Schema

```json
{
  "entity_id": "merchant_04",
  "entity_type": "merchant",
  "created_tick": 4,
  "trust_score": 0.81,
  "risk_score": 0.18,
  "device_ids": ["device_882"],
  "ip_clusters": ["ip_12"],
  "balance": 12440.00,
  "metadata": {
    "category": "electronics",
    "region": "synthetic_zone_a"
  }
}
```

### 14.4 Alert Schema

```json
{
  "alert_id": "alert_2201",
  "tick": 31,
  "entity_ids": ["merchant_04", "consumer_17", "wallet_09"],
  "alert_type": "suspicious_cluster",
  "severity": "high",
  "risk_score": 0.87,
  "evidence": [
    "New merchant has abnormal transaction velocity",
    "Multiple accounts share device cluster",
    "Refund ratio exceeds baseline"
  ],
  "recommended_action": "review",
  "judge_label": "fraud",
  "policy_version": "blue_policy_v1"
}
```

## 15. Detection Features

These should be implemented as deterministic functions.

### 15.1 Velocity Features

1. Number of payments per entity per tick window.
2. Total amount per entity per tick window.
3. Refund count per merchant per tick window.
4. Payout volume per merchant per tick window.

### 15.2 Graph Features

1. Shared device cluster count.
2. Shared IP cluster count.
3. Repeated counterparty ratio.
4. Circular path existence.
5. Multi hop transaction path length.
6. Counterparty concentration.
7. Graph centrality increase.

### 15.3 Merchant Features

1. New merchant volume spike.
2. Refund to payment ratio.
3. Chargeback to payment ratio.
4. Average ticket size change.
5. First time counterparty ratio.

### 15.4 Identity Features

1. Account age.
2. Number of accounts per device.
3. Number of accounts per IP cluster.
4. Sudden balance increase.
5. Thin history score.

### 15.5 Risk Score Formula

Initial simple formula:

```text
risk_score =
  0.25 * velocity_score +
  0.25 * graph_score +
  0.20 * merchant_score +
  0.20 * identity_score +
  0.10 * historical_trust_penalty
```

## 16. Red Team Patterns

The red team should generate suspicious synthetic patterns without explaining real world execution details.

### 16.1 Fake Merchant Cluster

Synthetic merchants receive abnormal transaction volume soon after creation.

Signals created:

1. New merchant volume spike
2. Repeated buyer cluster
3. Shared device or IP cluster
4. High refund or dispute ratio after volume spike

### 16.2 Refund Abuse Loop

Synthetic buyers create repeated purchase and refund cycles.

Signals created:

1. High refund ratio
2. Repeated merchant interaction
3. Repeated amount patterns
4. Short time between payment and refund

### 16.3 Mule Network Movement

Synthetic wallets move value across several accounts.

Signals created:

1. Multi hop transfer path
2. Sudden balance changes
3. Low account age
4. Shared device clusters
5. Circular or near circular paths

### 16.4 Marketplace Collusion

Synthetic buyer and seller accounts coordinate fake marketplace volume.

Signals created:

1. Repeated buyer seller pairs
2. High trust inflation
3. Low diversity of counterparties
4. Abnormal payout timing

### 16.5 Synthetic Identity Cluster

Synthetic accounts share attributes in a suspicious way.

Signals created:

1. Multiple accounts from same device cluster
2. Shared IP cluster
3. Similar account creation times
4. Thin transaction history

## 17. Blue Team Workflow

### 17.1 Detection Pipeline

1. Consume transaction event from Redis stream.
2. Update entity and transaction graph.
3. Compute deterministic features.
4. Assign risk score.
5. If risk score exceeds threshold, create alert.
6. Send alert to blue team agents.
7. Investigator agent writes evidence packet.
8. Judge agent compares with ground truth.
9. Weave logs trace and outcome.
10. Evolution agent updates policy after batch evaluation.

### 17.2 Investigation Output

```json
{
  "summary": "Merchant merchant_04 appears risky because it shows abnormal volume soon after creation and shares device clusters with multiple new accounts.",
  "risk_score": 0.87,
  "evidence": [
    "Transaction velocity is 4.3x above baseline",
    "Refund ratio is 2.8x above baseline",
    "Four counterparties share the same device cluster",
    "Merchant account was created 3 ticks ago"
  ],
  "recommended_action": "manual_review",
  "confidence": 0.82
}
```

## 18. Self Improvement Loop

### 18.1 Loop Overview

1. Run simulation round.
2. Generate red team fraud wave.
3. Blue team detects alerts.
4. Judge agent scores outcomes.
5. Weave stores false positives and false negatives.
6. Evolution agent reads failed cases.
7. Evolution agent proposes policy changes.
8. New policy version is created.
9. Same scenario or harder scenario is rerun.
10. Scorecard compares old policy and new policy.

### 18.2 Failure Types

1. False negative: Fraud event not caught.
2. False positive: Normal event flagged.
3. Weak explanation: Alert created but evidence packet is unclear.
4. Late detection: Alert came after synthetic loss spread.
5. Over broad rule: Policy catches fraud but flags too many normal users.

### 18.3 Policy Patch Format

```json
{
  "policy_version": "blue_policy_v2",
  "reason": "Round 1 missed synthetic merchant clusters with shared device attributes and high early volume.",
  "changes": [
    {
      "feature": "new_merchant_volume_spike",
      "old_weight": 0.20,
      "new_weight": 0.28
    },
    {
      "feature": "shared_device_cluster",
      "old_weight": 0.15,
      "new_weight": 0.22
    },
    {
      "feature": "refund_ratio",
      "old_threshold": 0.45,
      "new_threshold": 0.36
    }
  ],
  "expected_effect": "Increase detection of fake merchant clusters while keeping false positives controlled."
}
```

### 18.4 Promotion Criteria

A new policy is promoted if:

1. Detection rate improves.
2. Synthetic loss decreases.
3. False positives do not increase beyond allowed threshold.
4. Explanation quality is stable or improved.
5. Latency remains acceptable.

## 19. Scoring Metrics

### 19.1 Round Metrics

1. Detection rate
2. False positive rate
3. False negative rate
4. Synthetic fraud loss
5. Average detection delay
6. Average risk score calibration
7. Explanation quality score
8. Trust score of economy
9. Policy improvement delta
10. Weave trace coverage

### 19.2 Scorecard Example

```json
{
  "round_id": "round_02",
  "policy_version": "blue_policy_v2",
  "fraud_attempts": 20,
  "caught": 16,
  "missed": 4,
  "false_positives": 2,
  "synthetic_loss": 900,
  "detection_rate": 0.80,
  "false_positive_rate": 0.10,
  "average_detection_delay_ticks": 1.8,
  "trust_score": 0.82,
  "improvement_over_previous": 0.35
}
```

## 20. Agent Details

### 20.1 Red Team Controller

Purpose:

Generate a batch of synthetic fraud scenarios for a simulation round.

Inputs:

1. Current economy state
2. Previous blue team policy version
3. Previous detection performance
4. Allowed synthetic pattern types

Outputs:

1. List of red team actions
2. Ground truth labels
3. Attack wave summary

Weave function name:

```text
red_team_controller.generate_attack_wave
```

### 20.2 Graph Risk Agent

Purpose:

Analyze transaction graph and detect suspicious clusters.

Inputs:

1. Transaction graph
2. Recent event window
3. Entity risk state

Outputs:

1. Graph features
2. Suspicious clusters
3. Risk explanation

Weave function name:

```text
blue_team.graph_risk_agent.analyze
```

### 20.3 Velocity Agent

Purpose:

Detect abnormal transaction speed and volume.

Inputs:

1. Recent transactions
2. Entity baselines
3. Policy thresholds

Outputs:

1. Velocity score
2. Triggered thresholds
3. Risk explanation

Weave function name:

```text
blue_team.velocity_agent.score
```

### 20.4 Identity Risk Agent

Purpose:

Detect suspicious shared attributes among accounts.

Inputs:

1. Account metadata
2. Device clusters
3. IP clusters
4. Account creation ticks

Outputs:

1. Identity risk score
2. Linked entity clusters
3. Evidence list

Weave function name:

```text
blue_team.identity_risk_agent.score
```

### 20.5 Investigator Agent

Purpose:

Create human readable investigation reports.

Inputs:

1. Alert
2. Risk features
3. Graph evidence
4. Related transactions

Outputs:

1. Summary
2. Evidence packet
3. Recommended action
4. Confidence score

Weave function name:

```text
blue_team.investigator_agent.report
```

### 20.6 Judge Agent

Purpose:

Score blue team decisions against simulator ground truth.

Inputs:

1. Alerts
2. Ground truth labels
3. Policy version
4. Investigation outputs

Outputs:

1. Round metrics
2. False positives
3. False negatives
4. Improvement recommendations

Weave function name:

```text
judge_agent.score_round
```

### 20.7 Evolution Agent

Purpose:

Generate updated detection policy from missed cases.

Inputs:

1. False negatives
2. False positives
3. Current policy
4. Weave traces
5. Round metrics

Outputs:

1. Policy patch
2. New eval cases
3. Promotion recommendation

Weave function name:

```text
evolution_agent.improve_policy
```

## 21. W&B Weave Instrumentation Plan

### 21.1 Functions to Trace

1. `generate_normal_transactions`
2. `generate_attack_wave`
3. `compute_velocity_features`
4. `compute_graph_features`
5. `compute_identity_features`
6. `score_transaction`
7. `create_alert`
8. `investigate_alert`
9. `judge_round`
10. `generate_eval_from_miss`
11. `propose_policy_patch`
12. `promote_policy`
13. `run_simulation_round`

### 21.2 Weave Object Types

1. Transaction event
2. Agent decision
3. Alert
4. Investigation report
5. Policy version
6. Eval case
7. Round scorecard
8. Simulation run

### 21.3 Weave Dashboard Views

1. Round comparison
2. Policy version comparison
3. False negative traces
4. False positive traces
5. Red team activity traces
6. Blue team detection traces
7. Evolution agent policy changes

## 22. Redis Data Model

### 22.1 Keys

```text
stream:transactions
stream:alerts
stream:red_team_actions
stream:blue_team_decisions
state:economy
state:entities
state:policy:current
state:scoreboard
memory:agent:{agent_id}
graph:transactions
queue:evaluation_cases
queue:policy_patches
```

### 22.2 Redis Streams

#### Transaction Stream

```text
XADD stream:transactions * event_id evt_1042 event_type payment_captured actor_id consumer_17 counterparty_id merchant_04 amount 487.20
```

#### Alert Stream

```text
XADD stream:alerts * alert_id alert_2201 severity high risk_score 0.87 entity_ids merchant_04,consumer_17
```

#### Red Team Action Stream

```text
XADD stream:red_team_actions * action_id red_102 pattern fake_merchant_cluster tick 28
```

#### Blue Team Decision Stream

```text
XADD stream:blue_team_decisions * decision_id blue_882 alert_id alert_2201 action manual_review confidence 0.82
```

## 23. API Routes

### 23.1 Simulation Routes

```text
POST /api/simulation/start
POST /api/simulation/pause
POST /api/simulation/reset
POST /api/simulation/tick
POST /api/simulation/run-round
```

### 23.2 Red Team Routes

```text
POST /api/red-team/release
POST /api/red-team/generate-wave
GET /api/red-team/actions
```

### 23.3 Blue Team Routes

```text
POST /api/blue-team/detect
POST /api/blue-team/investigate
GET /api/blue-team/alerts
GET /api/blue-team/decisions
```

### 23.4 Eval Routes

```text
POST /api/evals/run
POST /api/evals/generate-from-misses
GET /api/evals/results
GET /api/evals/scorecard
```

### 23.5 Policy Routes

```text
GET /api/policy/current
POST /api/policy/propose
POST /api/policy/promote
GET /api/policy/history
```

### 23.6 Weave Routes

```text
GET /api/weave/latest-run
GET /api/weave/trace-link
GET /api/weave/round-comparison
```

## 24. Frontend Screens

### 24.1 Control Room

Purpose:

Main demo screen.

Components:

1. Start Economy button
2. Release Red Team button
3. Run Detection button
4. Improve Defense button
5. Rerun Round button
6. Live scoreboard
7. Weave trace link

### 24.2 Live Transaction Feed

Purpose:

Show the synthetic economy in motion.

Fields:

1. Tick
2. Event type
3. Actor
4. Counterparty
5. Amount
6. Rail
7. Risk score
8. Label

### 24.3 Financial Graph

Purpose:

Visualize suspicious clusters.

Nodes:

1. Consumer
2. Merchant
3. Wallet
4. Bank
5. Device
6. IP cluster
7. Invoice
8. Payment

Edges:

1. Paid
2. Refunded
3. Transferred
4. Shared device
5. Shared IP
6. Disputed
7. Linked

### 24.4 Red Team Panel

Purpose:

Show what red team agents are doing at a safe, high level.

Cards:

1. Active fraud pattern
2. Synthetic loss caused
3. Detection status
4. Agents involved
5. Ground truth label

### 24.5 Blue Team Panel

Purpose:

Show how defense agents respond.

Cards:

1. Alert created
2. Risk score
3. Evidence
4. Recommended action
5. Confidence
6. Judge verdict

### 24.6 Weave Scorecard

Purpose:

Show self improvement.

Metrics:

1. Detection rate
2. False positives
3. False negatives
4. Synthetic loss
5. Trust score
6. Policy version
7. Round delta

## 25. Suggested Tech Stack

### Frontend

1. Next.js
2. React
3. CopilotKit
4. Tailwind CSS
5. React Flow or Cytoscape.js for graph visualization
6. Recharts for scorecards

### Backend

1. FastAPI or Node.js
2. Python recommended for graph and simulation logic
3. OpenAI SDK for agents
4. W&B Weave SDK
5. Redis
6. NetworkX for graph features

### Infrastructure

1. Local Docker Compose
2. Redis container
3. Backend service
4. Frontend service
5. W&B project

## 26. Repo Structure

```text
blackbox-economy/
  README.md
  spec.md
  docker-compose.yml
  .env.example

  apps/
    web/
      app/
      components/
        ControlRoom.tsx
        TransactionFeed.tsx
        FinancialGraph.tsx
        RedTeamPanel.tsx
        BlueTeamPanel.tsx
        Scorecard.tsx
      lib/
        api.ts
        copilot.ts

    api/
      main.py
      routes/
        simulation.py
        red_team.py
        blue_team.py
        evals.py
        policy.py
        weave.py
      core/
        config.py
        redis_client.py
        weave_client.py
      simulation/
        economy.py
        entities.py
        transactions.py
        scenarios.py
      agents/
        red_team.py
        graph_risk.py
        velocity.py
        identity_risk.py
        investigator.py
        judge.py
        evolution.py
      detection/
        features.py
        scoring.py
        policies.py
        graph.py
      evals/
        cases.py
        runner.py
        metrics.py
      tests/
        test_features.py
        test_policy.py
        test_simulation.py
```

## 27. Environment Variables

```text
OPENAI_API_KEY=
WANDB_API_KEY=
WANDB_PROJECT=blackbox-economy
WANDB_ENTITY=
REDIS_URL=redis://localhost:6379
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## 28. Demo Data Plan

### Initial Economy

1. 40 consumers
2. 12 merchants
3. 4 banks
4. 3 payment processors
5. 8 wallets
6. 5 lenders
7. 5 marketplaces
8. 100 normal transactions

### Fraud Wave 1

1. 5 fake merchant events
2. 6 refund abuse events
3. 7 mule network events
4. 2 marketplace collusion events

### Expected Round 1 Result

1. Detection rate around 45 percent
2. False positives around 5
3. Synthetic loss around 4200 credits
4. Trust score around 51

### Expected Round 2 Result

1. Detection rate around 80 percent
2. False positives around 2
3. Synthetic loss around 900 credits
4. Trust score around 82

## 29. Demo Script

### Opening

“BlackBox Economy is a synthetic financial civilization where autonomous agents transact in real time. Some agents are normal consumers, merchants, banks, and wallets. Others are red team fraud agents trying to exploit the economy.”

### Show Normal Economy

“Here we have normal payments, refunds, transfers, invoices, and payouts flowing through Redis Streams. W&B Weave traces every agent decision and every detection step.”

### Release Red Team

“Now I release the red team. These agents inject synthetic suspicious patterns into the economy. The blue team sees only the transaction stream and graph signals.”

### Show Detection

“The blue team agents compute velocity, identity, merchant, and graph risk. The investigator agent turns alerts into evidence packets.”

### Show Misses

“Round 1 catches some fraud, but misses a multi hop pattern. That miss is logged in Weave.”

### Improve

“The evolution agent reads the missed traces, generates a new eval case, proposes a policy patch, and reruns the same fraud wave.”

### Show Improvement

“After improvement, detection goes from 45 percent to 80 percent, false positives drop, and synthetic loss falls sharply. Every failure becomes a Weave eval, and every eval makes the defense stronger.”

### Closing

“BlackBox Economy is a real time adversarial training gym for financial agents. Red team agents evolve attacks, blue team agents evolve defenses, and W&B Weave is the black box recorder that makes the system self improving.”

## 30. Judging Alignment

### Creativity

A living financial economy where fraud and defense agents evolve against each other.

### Harness Sophistication

Multiple agents with distinct roles, red team, blue team, judge, evolution, and simulator agents.

### Utility

Fintech, marketplaces, payment processors, and autonomous agent platforms need safe testing before deploying financial agents.

### Technical Execution

Real time stream processing, graph features, risk scoring, deterministic checks, Weave traces, Redis state, and CopilotKit UI.

### Sponsor Usage

1. W&B Weave is the core trace, eval, and improvement layer.
2. Redis powers event streaming and shared memory.
3. CopilotKit powers the interactive control room.
4. OpenAI powers agent reasoning and investigation.
5. Cursor accelerates implementation.

## 31. Safety and Ethics

BlackBox Economy is a defensive, synthetic simulation. It must not provide operational fraud instructions or support real fraud. Red team agents only generate abstract patterns inside a toy financial economy. The purpose is to train and evaluate defensive systems, not to teach evasion or abuse.

### Required Guardrails

1. Use only synthetic data.
2. Keep fraud behaviors abstract and non operational.
3. Do not connect to real payment systems.
4. Do not generate instructions for real fraud.
5. Display red team actions as high level simulation events.
6. Focus explanations on detection and defense.

## 32. Testing Plan

### Unit Tests

1. Feature extraction tests
2. Risk score tests
3. Policy threshold tests
4. Graph path tests
5. Redis stream parsing tests
6. Simulation tick tests

### Integration Tests

1. Start simulation and generate events.
2. Release red team and create labeled events.
3. Run blue team detection.
4. Judge catches and misses.
5. Generate policy patch.
6. Rerun eval with new policy.

### Demo Tests

1. Dashboard loads.
2. Transactions stream live.
3. Red Team button works.
4. Alerts appear.
5. Scorecard updates.
6. Weave traces are created.
7. Improvement round shows better score.

## 33. Build Plan

### Phase 1: Core Simulation

1. Create synthetic entities.
2. Generate normal transactions.
3. Store events in Redis stream.
4. Show live feed in frontend.

### Phase 2: Red Team

1. Add red team pattern generator.
2. Label synthetic fraud events.
3. Show red team activity panel.

### Phase 3: Blue Team

1. Implement deterministic feature functions.
2. Implement risk scoring.
3. Generate alerts.
4. Create investigation reports.

### Phase 4: Weave

1. Add Weave tracing to all core functions.
2. Log round scorecards.
3. Log false positives and false negatives.
4. Add Weave link to UI.

### Phase 5: Self Improvement

1. Judge round results.
2. Generate missed case evals.
3. Propose policy patch.
4. Rerun simulation.
5. Compare before and after.

### Phase 6: Demo Polish

1. Add graph visualization.
2. Improve scorecard.
3. Add scripted demo scenario.
4. Add README.
5. Record two minute demo video.

## 34. Stretch Goals

1. W&B MCP integration for querying traces from the improvement agent.
2. Human approval before policy promotion.
3. Multiple defense strategies running side by side.
4. Red team adaptation based on previous catches.
5. Export investigation report as markdown.
6. Replay mode for any transaction cluster.
7. Leaderboard of defense policy versions.
8. Agent memory browser.

## 35. Success Criteria

The project is successful if the demo clearly shows:

1. A live financial transaction network.
2. Red team agents creating synthetic suspicious activity.
3. Blue team agents detecting and explaining risk.
4. W&B Weave tracing the full system.
5. A missed case becoming an eval.
6. A defense policy improving after the eval.
7. Better detection scores in a second round.
8. A clear, visual, three minute story.

## 36. Final Submission Summary

BlackBox Economy is a real time adversarial training gym for financial agents. It simulates a synthetic financial network where autonomous consumers, merchants, wallets, banks, processors, and marketplaces generate live transaction streams. Red team agents inject suspicious synthetic behavior, while blue team agents detect anomalies using graph, velocity, merchant, and identity signals.

The system uses W&B Weave as the core black box recorder for traces, evals, missed cases, scorecards, and policy improvements. Redis powers the live transaction stream and shared state, CopilotKit provides the interactive control room, and OpenAI powers the agent reasoning layer. Every missed fraud case becomes a Weave eval, every eval updates the defense policy, and every round shows measurable improvement in detection quality.
