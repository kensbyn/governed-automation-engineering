# Governed Automation Engineering (GAE)

An open, practical methodology for designing, building, governing, and operating automation responsibly, from scripts and workflows to AI-assisted systems and autonomous agents.

GAE is a working proposal intended to support shared learning and thoughtful engineering. It is not an industry standard, certification, or compliance framework.

## Why GAE

Automation is often evaluated by what it executes and how efficiently it runs. Responsible automation engineering also needs to account for why it exists, the impact of failure, the authority it is allowed to exercise, and how it is assured and operated over time.

GAE provides a practical way to reason about those concerns across the automation lifecycle.

## The five engineering areas

1. **Intent**: Define the outcome, ownership, boundaries, and success criteria.
2. **Assessment**: Understand risk, impact, dependencies, and the consequences of failure.
3. **Architecture**: Choose an execution model and define permissions, interfaces, safeguards, and human involvement.
4. **Assurance**: Validate behavior, security, policy compliance, and operational readiness.
5. **Operations**: Monitor outcomes, manage change, respond to incidents, and retire automation safely.

Risk and autonomy are considered as separate dimensions. The level of control should reflect the potential impact, while autonomy describes what the system is permitted to do.

### Risk levels

- **R1**: Low impact
- **R2**: Moderate impact
- **R3**: High impact
- **R4**: Critical impact

### Autonomy levels

- **A0, Observe**: Collect or present information without recommending action.
- **A1, Recommend**: Propose an action for a person to consider.
- **A2, Human-authorized execution**: Execute only after an authorized person approves.
- **A3, Governed autonomous execution**: Execute within explicitly approved policy boundaries and safeguards.

These dimensions are not a simple one-to-one mapping. Higher-impact automation requires stronger assurance and tighter boundaries. A3 is not automatically appropriate at any risk level.

## Start here

- [GAE overview](https://ken.sbyn.net/frameworks/gae/)
- [Whitepaper](https://ken.sbyn.net/frameworks/gae/whitepaper.html)
- [Implementation documentation](https://ken.sbyn.net/frameworks/gae/documentation.html)
- [Toolkit](https://ken.sbyn.net/frameworks/gae/toolkit.html)
- [Maturity model](https://ken.sbyn.net/frameworks/gae/maturity-model.html)

## Participate

The methodology is intended to be challenged and improved through practical discussion.

- Use **GitHub Discussions** for questions, ideas, proposals, and field experiences.
- Use **Issues** for specific problems, actionable improvement requests, or documentation gaps.
- Use **Pull Requests** when you have a concrete change to propose.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a change. A proposal or discussion is welcome before you invest time in a pull request.

## Project status and boundaries

GAE is an independent working proposal. It does not claim to be a universally accepted framework, and it should not be treated as a substitute for applicable laws, regulations, organizational policies, security standards, or professional judgment.

The goal is to make automation engineering more deliberate, explainable, and operationally responsible. Adapt the ideas to your context, share what works, and be clear about limitations and trade-offs.

## License

No license has been selected yet. Until one is added, the repository contents remain subject to applicable copyright law. Please do not assume that public availability grants permission to reuse or redistribute the material.
