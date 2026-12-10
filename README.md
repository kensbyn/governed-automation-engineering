# Governed Automation Engineering (GAE)

An open, practical methodology for designing, building, governing, and operating automation responsibly, from scripts and workflows to AI-assisted systems and autonomous agents.

GAE is a working proposal intended to support shared learning and thoughtful engineering. It is not an industry standard, certification, or compliance framework.

**Current published draft: v0.4.** The website hosts the canonical version of the methodology and its supporting resources.

## Why GAE

Automation is often evaluated by what it executes and how efficiently it runs. Responsible automation engineering also needs to account for why it exists, the impact of failure, the authority it is allowed to exercise, and how it is assured and operated over time.

GAE provides a practical way to reason about those concerns across the automation lifecycle.

## The five engineering areas

1. **Intent**: Define the outcome, ownership, boundaries, and success criteria.
2. **Assessment**: Understand risk, impact, dependencies, and the consequences of failure.
3. **Architecture**: Choose an execution model and define permissions, interfaces, safeguards, and human involvement.
4. **Assurance**: Validate behavior, security, policy compliance, and operational readiness.
5. **Operations**: Monitor outcomes, manage change, respond to incidents, and retire automation safely.

Risk and autonomy are separate dimensions. R1–R4 classify the credible consequence of failure, not a combined likelihood-and-impact score. Assess likelihood, exposure, and safeguards separately when determining overall and residual risk. Autonomy describes what the system is permitted to do, and the impact tier constrains which autonomy levels are acceptable.

### Risk levels

R1–R4 classify the credible consequence of failure, from low to critical. They are not a combined likelihood-and-impact score. Assess likelihood, exposure, detectability, and safeguards separately.

- **R1**: Low potential impact
- **R2**: Moderate potential impact
- **R3**: High potential impact
- **R4**: Critical potential impact

### Autonomy levels

- **A0, Observe**: Collect or present information without recommending action.
- **A1, Recommend**: Propose an action for a person to consider.
- **A2, Human-authorized execution**: Execute only after an authorized person approves.
- **A3, Governed autonomous execution**: Execute within explicitly approved policy boundaries and safeguards.

These dimensions are not a simple one-to-one mapping. Higher-impact automation requires stronger assurance and tighter boundaries. A3 is not automatically appropriate at any risk level.

## Published documentation and community

The website is the canonical home for the published GAE methodology and resources. This repository is the community space for questions, discussion, issues, and proposed contributions. The repository does not mirror the full website source.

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

The written GAE methodology and documentation published at [ken.sbyn.net/frameworks/gae/](https://ken.sbyn.net/frameworks/gae/) and in this repository are licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the licensed material, including commercially, provided you follow the attribution requirements. See [LICENSE](LICENSE) for the license notice. Website code, design, branding, trademarks, and third-party material are excluded unless a separate notice says otherwise.
