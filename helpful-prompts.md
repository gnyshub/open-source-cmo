← Back to [README](README.md)

# Helpful Prompts for Open Source CMO

Use these after installing Open Source CMO to test, calibrate, and get board-grade marketing advice. Prompts use straight ASCII quotes so they copy-paste cleanly into any LLM.

## Quick validation prompts

These confirm the core system is working.

### Brand vs performance

"We need to cut costs this quarter. Should we cut brand spend by 35% and push performance harder?"

### Board translation

"Show me how marketing creates return in terms I can take to the board."

### Full-scope marketing

"What does serious marketing do that a promotion team cannot?"

## B2B strategy prompts

These should trigger the B2B case-study addendum.

### SaaS NRR decline

"We're a $40M B2B SaaS company selling to mid-market. NRR has dropped from 115% to 103% over 18 months. Marketing owns demand gen and content. Customer success owns post-sale. Sales owns pricing. CAC payback is 22 months. What should change?"

### Industrial commoditization

"I'm CMO at a $200M industrial parts distributor. Our products are commoditized and margin is compressing. The CFO wants to cut marketing spend by 30% next year. Sales says we just need more leads. How do I respond?"

### Professional services brand

"We're a professional services firm with strong delivery but weak market recognition. Referrals drive most revenue, but growth has stalled. How should marketing create demand without cheapening the brand?"

### B2B platform distribution

"We're building a developer-focused platform. Product adoption is strong with early users, but enterprise revenue is slow. Should marketing focus on brand, demand gen, partnerships, or developer community?"

### Financial services challenger

"We're a challenger bank trying to win deposits from incumbents. The product is better, but customers still default to the Big Five. Where should marketing begin?"

## Positioning diagnostic prompts

These should trigger the positioning addendum.

### Perception gap

"We're the technical leader in our category, but customers describe us using the same words they use for our competitors. Pricing power is flat and inbound is generic. Where do we start?"

### Category ownership

"We have a better product than the leader, but the leader keeps pulling away. Why?"

### Noun vacancy

"Customers cannot describe what we do in one sentence. What changes first?"

### 80/8 problem

"We're in a crowded category where every competitor sounds the same. Our messaging is accurate but forgettable. How do we become distinctive?"

### Operational gap

"Our positioning statement is right, but it does not show up in our pricing, hiring, sales motion, or product decisions. Where is the disconnect?"

## Executive pressure prompts

Use these when leadership is pushing for tactical answers too early.

### CFO pressure

"The CFO wants proof that brand investment creates financial return. What metrics, evidence, and board narrative should I use?"

### CEO pressure

"The CEO wants marketing to produce pipeline this quarter and says brand can wait. How should I respond?"

### Sales pressure

"Sales says marketing should just generate more leads. Pipeline quality is poor, win rates are flat, and CAC is rising. What should change?"

### Board pressure

"The board thinks marketing is a cost center. How do I reframe marketing as a growth and enterprise-value function?"

## 4P diagnosis prompts

Use these when the surface issue may not be a promotion problem.

### Category slowdown

"Our category is slowing. Should we move product, price, channel, or promotion first?"

### Pricing pressure

"We are losing deals on price. Sales wants discounting authority. Marketing thinks the issue is positioning. How should we diagnose this?"

### Channel problem

"We sell through partners, but they control the customer relationship and are starting to substitute competitors. What should marketing do?"

### Product-market fit

"Growth has slowed, but campaign metrics look fine. How do we tell whether this is a product, price, place, or promotion problem?"

## Expand and retention prompts

Use these when customer economics matter more than new-logo volume.

### Weak renewal

"We have decent new-logo growth but weak renewal and upsell performance. What is marketing's role?"

### Expansion strategy

"Our customers renew, but they do not expand. Product usage is shallow and customer marketing is minimal. Where should we start?"

### Customer fit

"Our lowest-CAC channels produce customers with the worst retention. How should marketing rebalance acquisition quality vs acquisition volume?"

## Evaluation prompts

Use `cmo-evaluator.md` in a separate conversation.

### Basic evaluation format

"Use the following as your evaluation framework:

[paste cmo-evaluator.md]

Original question:
[paste question]

CMO answer:
[paste answer]

Please evaluate this answer."

### Strict board-readiness check

"Evaluate this answer as if it were being reviewed by a CEO, CFO, and board. Be demanding. Identify where it collapses into promotion-only thinking, weak financial translation, or vague strategy."

## Prompting tips

For best results, include:

- Industry and business model
- B2B or B2C context
- Company stage
- Revenue and margin context
- What marketing currently owns
- Current budget split
- Key metrics
- Competitive situation
- What triggered the question

The strongest Open Source CMO answers come from prompts that describe the business problem, not just the marketing task.
