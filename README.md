# AI Native PM Stack

Open-source tools and methods for governing AI-native product development.

## Thesis

[AI makes execution cheap. Understanding remains expensive.](https://samsonaligba.com/when-ai-makes-building-easy-surprise-becomes-the-enemy)

As AI lowers the cost of building, the real risk shifts to meaning: unstated assumptions, invisible constraints, and confident implementations of incomplete ideas.

The AI Native PM Stack helps teams:

1. define meaning clearly
2. execute with humans and agents
3. verify production truth
4. make better decisions

## Repositories

### [semantic-authority](https://github.com/ai-native-pm-stack/semantic-authority)

Make system meaning explicit, machine-legible, and enforceable.

Semantic Authority introduces `MEANING.yaml`: a structured artifact for goals, non-goals, constraints, trade-offs, and drift policy so humans, agents, and CI operate within the same semantic boundary.

Best for:
- PMs
- architects
- tech leads
- engineers building with AI coding agents

### [proof-of-production](https://github.com/ai-native-pm-stack/proof-of-production)

Verify whether a product is actually ready for real users and real operating conditions.

Proof of Production is a practical methodology for moving beyond demos, internal confidence, and test-passing code into real production truth.

Best for:
- product leaders
- engineering managers
- founders
- operators deciding whether something is ready to ship

### [ai-native-pm](https://github.com/ai-native-pm-stack/ai-native-pm)

The umbrella repo for the suite narrative, examples, and cross-product workflows.

This is the best place to understand how the pieces fit together as an operating model.

## How The Stack Fits Together

The stack is designed as a simple loop:

1. define what the system must mean
2. build and operate with humans and agents inside that boundary
3. verify what is actually true in production
4. make better decisions with less surprise

In repo terms:

- `semantic-authority` defines the semantic boundary
- `proof-of-production` verifies operational reality
- `ai-native-pm` ties the workflow together for teams adopting AI-native product management

## Why This Exists

AI does not remove the need for product management, architecture, or governance.

It expands the surface area those roles must cover.

As execution gets cheaper, the cost of ambiguity rises. Teams need a better way to:

- make intent explicit
- prevent drift
- coordinate humans and agents
- preserve auditability
- verify readiness in the real world

That is the problem this organization is built to solve.

## Start Here

If you're new here:

1. Start with [semantic-authority](https://github.com/ai-native-pm-stack/semantic-authority) to understand `MEANING.yaml`
2. Explore [proof-of-production](https://github.com/ai-native-pm-stack/proof-of-production) to understand production verification
3. Use [ai-native-pm](https://github.com/ai-native-pm-stack/ai-native-pm) for the suite overview and examples

## For Teams

This organization is for teams building software in environments where governance matters:

- internal business systems
- financial workflows
- operational tooling
- AI-assisted engineering
- products where drift, ambiguity, and false confidence are expensive

## Principle

Tests enforce behavior.

Prompts influence execution.

Meaning defines validity.

Production proves truth.
