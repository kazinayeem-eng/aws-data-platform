<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
    <img alt="aws-data-platform: a branch becomes a pull request, passes checks, deploys to dev, waits for your approval, then deploys to prod" src="docs/assets/banner-light.svg" width="100%">
  </picture>
</p>

<h3 align="center">The AWS setup the free tier never showed you,<br>and AI agents that fix a broken data pipeline before breakfast.</h3>

<p align="center">
  <a href="https://github.com/kazinayeem-eng/aws-data-platform/actions/workflows/deploy-sample.yml"><img alt="Deploy sample workflow status" src="https://img.shields.io/github/actions/workflow/status/kazinayeem-eng/aws-data-platform/deploy-sample.yml?branch=main&label=deploy%20sample&logo=githubactions&logoColor=white&style=flat-square"></a>
  <img alt="AWS: three accounts" src="https://img.shields.io/badge/AWS-3%20accounts-FF9900?style=flat-square">
  <img alt="Infrastructure: CloudFormation" src="https://img.shields.io/badge/infra-CloudFormation-E7157B?style=flat-square">
  <img alt="Sign-in: OIDC, no stored keys" src="https://img.shields.io/badge/sign--in-OIDC%20%C2%B7%20no%20keys-1A7F37?style=flat-square">
  <img alt="Policy rules: cfn-guard" src="https://img.shields.io/badge/policy-cfn--guard-8250DF?style=flat-square">
  <img alt="Budget: $5 a month with a brake" src="https://img.shields.io/badge/budget-%245%20a%20month%20%C2%B7%20brake-CF222E?style=flat-square">
  <img alt="Python 3.13 with uv" src="https://img.shields.io/badge/python-3.13%20%C2%B7%20uv-3776AB?style=flat-square&logo=python&logoColor=white">
</p>

<p align="center">
  <a href="#build-your-own"><b>Build your own</b></a> ·
  <a href="#the-platform"><b>The platform</b></a> ·
  <a href="#how-a-change-ships"><b>How a change ships</b></a> ·
  <a href="#agentic-pipeline-assurance-apa"><b>The AI project</b></a> ·
  <a href="#what-youll-learn"><b>What you'll learn</b></a> ·
  <a href="#add-a-project"><b>Add a project</b></a> ·
  <a href="#further-reading"><b>Docs</b></a>
</p>

So you watched the tutorials. Did the courses. Got AWS certified. And then, heck, you even cracked the interview and landed a job where AWS is most of the work.

Day one, your lead asks you to sign in to dev and create an S3 bucket. Easy. You've made about forty of those.

Then you see the sign-in page. It looks nothing like the one from the course. There's a portal. There's a list of accounts you've never heard of, each with its own list of roles, and not one of them says root. And when you finally find S3, a teammate leans over: *"Oh, we don't click around in the console here. Just open a PR."*

Uh oh.

You read about AWS Organizations once, the night before the exam. You never got to use it, because the free tier gave you one account and you were the root user of it.

Week three, the nightly data load falls over at 02:14. At stand-up someone asks, *"Can't we just get an AI agent to fix these?"* Every head turns to you. You built an agent once, in a weekend tutorial. It checked the weather. You would not let it near a production table.

**This repo is for both of those moments.** It comes in two parts:

1. **The platform.** How companies set up AWS, more or less: several accounts in one Organization, single sign-on, guardrails that even admins can't argue with, and a pipeline that ships every change through a pull request.
2. **The projects you build on it.** The first big one is [Agentic Pipeline Assurance](#agentic-pipeline-assurance-apa), a data pipeline that heals itself. Almost. When the nightly load breaks, a team of AI agents finds the cause, fixes it in a test copy and proves the fix, then waits for a human to say yes. Building it teaches the agent skills the tutorials skip: tools and MCP, RAG and memory, guardrails, human approval, evals and multi-agent orchestration.

You [build both yourself](#build-your-own), step by step, on your own AWS account. The budget is $5 a month, and if spend ever gets there, a brake freezes dev and prod.

## Is this for you?

**Yes, if** you know your way around the AWS console, maybe have a cert or two, and want to see how the pieces fit together before anyone hands you the keys to prod. (Figuratively. There are no keys here. You'll see.)

**Also yes, if** you've built an AI agent in a tutorial and want to know what it takes to trust one with real data: tools it can't misuse, guardrails it can't talk its way past, evals that prove it works, and a human who gets the final say.

**No, if** you want a production landing zone to deploy and forget. This is a learning setup run by one person. It skips GuardDuty, AWS Config, Security Hub and a log archive account, because they cost money or accounts it doesn't need yet ([D11](docs/decisions.md#d11-not-now-guardduty-aws-config-security-hub-a-log-archive-account)). It skips AWS Control Tower too: Control Tower builds a similar foundation for you, but it switches on AWS Config, and Config bills for every change it records.

Every gap like that is written down in [accepted risks](docs/accepted-risks.md), with the reason and when to close it. Knowing exactly what you left out, and why, turns out to be a very enterprise thing to do.

## Build your own

Two guides, in this order. Nothing in them builds itself: every step says what to do, why, and how to know it worked, and you type every command.

1. **[The setup guide](docs/Agentic_AI_Pipeline/0_Repo_Setup.html) builds the platform.** Three accounts, single sign-on, guardrails, the budget brake, and your first pull request deploying to prod. Do sections 2 to 8 in order. It costs close to nothing: Organizations, Identity Center, SCPs and CloudFormation are free, and the buckets and audit logs cost cents a month.
2. **[The learning guide](docs/Agentic_AI_Pipeline/3_Guide_Agentic_AI_Pipeline.html) builds APA on top**, one phase at a time. Allow about 20 weeks at 2 to 3 hours a week, and about $1 to $3 a month while you build, mostly in Bedrock tokens. The [build plan](docs/Agentic_AI_Pipeline/2_Plan_Agentic_AI_Pipeline.html) beside it explains every decision.

- **What you need:** a Mac (the setup guide also works in WSL2 on Windows), a GitHub account, a password manager and an email inbox for the AWS accounts.
- **How to open them:** GitHub shows `.html` files as code, so clone the repo and open the guides in your browser. The setup guide remembers which steps you've ticked off, and once you type in your own account IDs, every command on the page uses them.
- **About that $5:** it's a ceiling, not a target.

## The platform

### Free tier vs. day one

Most of what trips you up on day one isn't a new service. It's everything wrapped around the services you already know.

| On the free tier | On day one at work | In this repo |
|:--|:--|:--|
| You sign in as root, or as an IAM user with an access key | You sign in once, with MFA, then pick an account and a role from a list | IAM Identity Center · [D2](docs/decisions.md#d2-people-sign-in-with-iam-identity-center) |
| Everything lives in one account | Lots of accounts in one Organization, and dev can't reach prod | Management, dev and prod accounts · [D1](docs/decisions.md#d1-three-aws-accounts-in-one-organization) |
| You're the admin, so everything's allowed | Some things are off limits to everyone, admins included | Service control policies and a permissions boundary · [D6](docs/decisions.md#d6-roles-created-by-stacks-must-carry-a-permissions-boundary) |
| You click **Create bucket** | You open a pull request, read the preview, and someone approves prod | CloudFormation change sets, run by GitHub Actions · [D4](docs/decisions.md#d4-cloudformation-with-change-sets-run-by-a-script-in-the-repository) |
| Your CI keeps an access key in its secrets | Nothing keeps a key. CI borrows a short-lived token for each run | GitHub OIDC · [D3](docs/decisions.md#d3-github-signs-in-with-oidc-one-role-per-purpose) |
| You find out what it cost when the bill arrives | Budgets, alerts, and a finance team with questions | A $5 budget with an automatic brake · [D10](docs/decisions.md#d10-a-5-monthly-cost-ceiling-with-an-automatic-brake) |

### How a change ships

Remember that S3 bucket from day one? Here you'd add it to a template and open a pull request. Nobody clicks around in the console. This is the whole trip:

```mermaid
%%{init: {"sequence": {"mirrorActors": false}}}%%
sequenceDiagram
  actor You
  participant GH as GitHub Actions
  participant Dev as dev account
  participant Prod as prod account
  Note over You,Prod: Every pull request
  You->>GH: open or update a pull request
  GH->>GH: lint, policy rules, tests
  GH->>Dev: plan role: preview the change set
  GH->>Prod: plan role: preview the change set
  Note over You,Prod: After the merge
  You->>GH: squash merge to main
  GH->>Dev: deploy role: apply the change set
  GH-->>You: prod waits for your approval
  You->>GH: approve
  GH->>Prod: deploy role: apply the change set
```

1. **Branch, then pull request.** `main` is protected, so every change starts on a branch and lands as one squash merge. Yes, even yours.
2. **Robots check your homework.** `cfn-lint` and the Guard rules read every template, `actionlint` and `zizmor` read the workflows, and `shellcheck` and `tests/pipeline-test.sh` look after the scripts.
3. **You see the preview.** For each project the pull request touches, the plan role asks CloudFormation for a change set in dev and in prod. The `Preview dev` and `Preview prod` checks show exactly what would be added, changed or replaced, before anything is. A change under `scripts/`, `bootstrap/` or `.github/` previews every project. A Markdown-only change, like a fix to this README, previews nothing.
4. **Merge, and it ships.** The merge runs that project's own workflow. Dev deploys straight away. Prod waits until you approve the `prod` environment.

### What's in the box

Three AWS accounts and two ways in. You sign in through IAM Identity Center with MFA, and GitHub signs in with OIDC. Neither of you holds a key, so there's no key to leak.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/platform-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/platform-light.svg">
    <img alt="You sign in through IAM Identity Center with MFA and approve prod deploys in GitHub. GitHub Actions signs in to the dev and prod accounts with OIDC. In each account a plan role and a deploy role both work through the CloudFormation service role, the only role that creates the project stacks. The management account holds Identity Center, the guardrails, the budget brake and the audit trail." src="docs/assets/platform-light.svg" width="100%">
  </picture>
</p>

| Piece | What it does |
|:--|:--|
| **Accounts** | Management, dev and prod, in one AWS Organization. Dev and prod sit in separate organizational units, so when you break dev (you will), prod doesn't notice. [D1](docs/decisions.md#d1-three-aws-accounts-in-one-organization) |
| **People** | IAM Identity Center with MFA. Admin sessions last an hour and read-only ones four, then they expire on their own. No IAM users, no access keys. [D2](docs/decisions.md#d2-people-sign-in-with-iam-identity-center) |
| **Guardrails** | Service control policies that say no to the root user, to leaving the organization, to tampering with security controls and to unapproved regions. They say no to administrators too, which is rather the point. [`guardrails.yml`](bootstrap/management/guardrails.yml) |
| **Pipeline roles** | In dev and prod: a plan role that can only preview (pull requests get this one), a deploy role reachable only through a GitHub Environment, and a CloudFormation service role, the only one allowed to create anything. Each GitHub role trusts one exact token subject, pinned to this repo's numeric IDs, so even someone who later takes over the repo's name can't match it. [`pipeline-identity.yml`](bootstrap/workload/pipeline-identity.yml) · [D3](docs/decisions.md#d3-github-signs-in-with-oidc-one-role-per-purpose) |
| **Permissions boundary** | The service role can create IAM roles, but only ones named `<org>-<env>-*` that carry the boundary `<org>-workload-boundary-<env>`, which denies any change to identities, the organization or the account. Without it, a template could mint itself an admin role. [D6](docs/decisions.md#d6-roles-created-by-stacks-must-carry-a-permissions-boundary) |
| **Policy rules** | Every template has to pass the cfn-guard rules in `guard/`. Today they insist that every S3 bucket is encrypted, private, and kept when a change would replace it. [`guard/`](guard/) · [D8](docs/decisions.md#d8-policy-rules-with-cfn-guard-not-checkov) |
| **Budget brake** | A $5 monthly budget emails you at 50%, 80% and 100% of actual spend, and when the forecast passes 100%. At $5 of actual spend the brake pulls, and dev and prod freeze until you release it. You can still sign in and clean up. [D10](docs/decisions.md#d10-a-5-monthly-cost-ceiling-with-an-automatic-brake) |

Every choice above comes with its reason, and a note on when to revisit it, in [`docs/decisions.md`](docs/decisions.md). The gaps left open on purpose are in [`docs/accepted-risks.md`](docs/accepted-risks.md). Both are short, and between them they answer most of the "wait, why?" questions.

## Projects

The platform is the plumbing. Projects are why you installed it. Each one lives in `projects/<project>/` with its own stacks and its own deploy workflow, so a change to one never redeploys another, and a failed deploy in one never blocks the rest.

<!-- To add a project: add a row to this table, then a "### <Project name>" section below, like the APA one. -->

| Project | What it is | What it teaches |
|:--|:--|:--|
| [**sample**](projects/sample/) | One hardened S3 bucket per environment. Boring on purpose | How a change gets from a pull request to prod. It's also the one to copy when you [add a project](#add-a-project) |
| [**Agentic Pipeline Assurance**](#agentic-pipeline-assurance-apa) | A data pipeline that heals itself, almost: AI agents find, fix and prove a broken nightly load, then wait for your OK | Building agents, MCP tools, RAG and memory, guardrails, human approval, evals, multi-agent orchestration and tracing |

### Agentic Pipeline Assurance (APA)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/apa-card-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/apa-card-light.svg">
    <img alt="APA: the nightly load fails at 02:14. Briefed by the Orchestrator, the Detector, Diagnoser, Fixer and Verifier find the cause, fix it in a test copy and check it. You approve once, and the dashboard is correct by 08:00." src="docs/assets/apa-card-light.svg" width="100%">
  </picture>
</p>

It's 02:14 and the nightly customer load has just fallen over. The upstream file renamed `cust_status` to `customer_status` and, as usual, nobody told anyone. The dashboard has to be right by 08:00.

APA is a small team of AI agents that deals with this the way a careful on-call engineer would. They find the break, work out why, fix it in a test copy and prove the fix works. Then they stop and wait for a person before anything touches live data. (The customers are fake, all 1.2 million of them, so nothing real is ever at risk.)

| Agent | Its job |
|:--|:--|
| **Orchestrator** | Briefs each specialist and checks every handoff before passing the work on |
| **Detector** | Finds what failed and where, from the job logs and the table schema |
| **Diagnoser** | Explains why, with evidence: it searches the runbook and the data contract (RAG) and remembers lessons from past incidents (memory) |
| **Fixer** | Builds the fix in a test copy of the table. It can't write to the live table even if it wanted to: a hook, the tool server and the database role each block it |
| **Verifier** | Runs four checks on the test copy, then runs them again on live after the swap |

You get one email with the evidence. Nothing changes in live until you approve it; then the test copy is swapped in and the dashboard is republished. The approval link works once, and if nobody approves within 30 minutes, the live table stays exactly as it was.

<p>
  <img alt="Strands Agents" src="https://img.shields.io/badge/Strands%20Agents-232F3E?style=flat-square">
  <img alt="Amazon Bedrock, Nova Micro" src="https://img.shields.io/badge/Amazon%20Bedrock-Nova%20Micro-01A88D?style=flat-square">
  <img alt="Model Context Protocol" src="https://img.shields.io/badge/MCP-tool%20servers-1F2328?style=flat-square&logo=modelcontextprotocol&logoColor=white">
  <img alt="AWS Step Functions" src="https://img.shields.io/badge/Step%20Functions-E7157B?style=flat-square">
  <img alt="PostgreSQL with pgvector" src="https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Amazon DynamoDB" src="https://img.shields.io/badge/DynamoDB-C925D1?style=flat-square">
  <img alt="OpenTelemetry and X-Ray" src="https://img.shields.io/badge/OpenTelemetry-X--Ray-425CC7?style=flat-square&logo=opentelemetry&logoColor=white">
</p>

#### What you'll learn

You build APA one agent at a time, and each phase teaches what that agent needs. Every one of the 20 agentic AI concepts in the [build plan](docs/Agentic_AI_Pipeline/2_Plan_Agentic_AI_Pipeline.html) gets code and a test that proves it works. A concept with no test doesn't count.

| Phase | What you build | What you learn | Weeks |
|:--:|:--|:--|:--:|
| 0 | Foundations: tools, repo, roles, three spikes and a hello-world deploy | uv and lockfiles, least-privilege roles, Bedrock model IDs | 1 |
| 1 | The pipeline, no agents: make the nightly load fail properly | S3, Step Functions, EventBridge Scheduler, ETL | 2 |
| 2 | The first agent: the Detector | the agent loop, MCP tools, tool allow-lists, context engineering, Strands Agents | 2 |
| 3 | The Diagnoser | embeddings and pgvector, RAG, short- and long-term memory, grounding | 2 |
| 4 | The Fixer, and everything that keeps it away from live data | sandboxing, guardrail hooks, policy enforcement, agent identity, human-in-the-loop, negative testing | 4 |
| 5 | The Verifier and the eval set: proof instead of "it worked" | verification checks, evals, regression testing in CI | 2 |
| 6 | The Orchestrator: four specialists become a team | orchestration, multi-agent systems, the A2A protocol, handoff validation | 2 |
| 7 | Observability, and a fair fight between two models | OpenTelemetry and X-Ray, CloudWatch dashboards, measuring model choice | 3 |
| 8 | Ship it: the cloud demo, the portfolio, and switching off | Lambda in a VPC, RDS, demos and write-ups, retrospectives | 2 |

Each phase ends with a gate, a short checklist that has to pass before the next one starts. No skipping ahead. Phase 4 is the longest on purpose: keeping an agent away from live data is the skill that matters most.

**Where it runs.** While you build (phases 1 to 7), the agents and the database run on your Mac and use real AWS services: Step Functions, Bedrock, S3 and DynamoDB. Phase 8 deploys the same code as Lambda functions for a one-day cloud demo, then switches it all off again. The whole build stays inside the platform's $5 monthly budget.

**Where it's at.** Phase 0 is under way. The [architecture](docs/Agentic_AI_Pipeline/1_Architecture_Agentic_AI_Pipeline.html), [build plan](docs/Agentic_AI_Pipeline/2_Plan_Agentic_AI_Pipeline.html) and [learning guide](docs/Agentic_AI_Pipeline/3_Guide_Agentic_AI_Pipeline.html) are written, and the code lands one gated phase at a time.

## Add a project

Copy the sample, rename a few things, open a pull request. In more detail:

1. **Pick a name.** 2 to 20 lower-case letters, digits or hyphens, starting with a letter. It ends up in every stack and resource name, so pick one you like.
2. **Add a stack.** Create `projects/<project>/stacks/00-<name>/` with `template.yml`, `dev.json` and `prod.json`.
3. **Give it a workflow.** Copy the sample's and swap the name:
   ```sh
   sed 's/sample/<project>/g' .github/workflows/deploy-sample.yml \
     > .github/workflows/deploy-<project>.yml
   ```
4. **Check it before CI does.**
   ```sh
   uv run cfn-lint projects/<project>/stacks/*/template.yml
   cfn-guard validate --rules guard/ --data projects/<project>/stacks/00-<name>/template.yml
   ```
5. **Open a pull request.** `Preview dev` and `Preview prod` show what will be created.
6. **Merge.** The new workflow deploys dev, then waits for your approval before prod.

> [!NOTE]
> If the project needs a resource type the service role can't create yet, widen `bootstrap/workload/pipeline-identity.yml` in its own pull request first, then redeploy it by hand in dev and prod. By hand, because the pipeline isn't allowed to give itself more power.

### Names

A stack's name comes from its folder, so you never pick one by hand. It's `<org>-<env>-<project>-<name>`, where `<name>` is the folder without its number: `projects/sample/stacks/00-bucket` becomes `acme-dev-sample-bucket`.

Name every resource a project creates `<org>-<env>-<project>-...` too. This isn't just tidiness: the service role can only create resources whose names start with `<org>-<env>-`. IAM roles also need the permissions boundary `<org>-workload-boundary-<env>`.

## Remove a project

1. Empty its buckets, then delete its stacks in dev and prod, in the console or with an admin profile. Deleting a stack removes everything in it, buckets included. If a bucket isn't empty, the delete stops at `DELETE_FAILED`: empty it and try again.
2. In a pull request, delete `projects/<project>/` and `.github/workflows/deploy-<project>.yml`.

The full steps are in [the runbook](docs/runbooks.md#removing-a-project).

## House rules

> [!IMPORTANT]
> - `main` is protected. Every change is a branch, a pull request and a squash merge.
> - No keys, passwords or tokens in the repo. Ever. The pipeline signs in with OIDC, so it never needs them.
> - Never widen a role to `*`, not even "just this once".
> - Changed anything in `scripts/`? Run `bash tests/pipeline-test.sh`.
> - Deleting a stack folder never deletes the stack in AWS. That's always a deliberate, manual step.
> - If spend reaches the monthly budget, the brake freezes dev and prod until you release it. [The runbook](docs/runbooks.md#the-budget-brake-fired) talks you down.

## Where things live

```text
.
├── projects/
│   ├── sample/                 the starter: one hardened S3 bucket
│   └── <project>/
│       ├── stacks/<NN-name>/   template.yml, dev.json, prod.json
│       └── …                   code, tests and docs
├── .github/workflows/
│   ├── pr-validate.yml         checks and previews on every pull request
│   ├── deploy-project.yml      shared deploy steps
│   └── deploy-<project>.yml    one deploy workflow per project
├── scripts/                    the pipeline scripts
├── tests/pipeline-test.sh      tests for those scripts
├── guard/                      policy rules for every template
├── bootstrap/                  guardrails, budget brake, pipeline roles
├── docs/                       decisions, risks, runbooks, guides, README images
└── pyproject.toml, uv.lock     pinned Python tools (uv run …)
```

Stacks deploy in folder order, so `00-foundation` goes before `01-pipeline`. Everything in `bootstrap/` is deployed by hand, never by the pipeline.

## Run the checks locally

The same checks a pull request runs, so you can fail in private first:

```sh
# Install the pinned cfn-lint and zizmor
uv sync --locked

# Templates: lint them, then check them against the policy rules
uv run cfn-lint bootstrap/*/*.yml projects/*/stacks/*/template.yml
cfn-guard validate --rules guard/ --data <template.yml>

# Workflows
actionlint
uv run zizmor --offline --min-severity medium .github/workflows/

# Pipeline scripts
shellcheck scripts/*.sh tests/*.sh
bash tests/pipeline-test.sh
```

`cfn-guard`, `actionlint` and `shellcheck` are separate installs. CI downloads pinned, checksum-verified copies.

## Further reading

| Document | Read it when |
|:--|:--|
| [Setup guide](docs/Agentic_AI_Pipeline/0_Repo_Setup.html) | You want to build the platform yourself, from scratch |
| [APA learning guide](docs/Agentic_AI_Pipeline/3_Guide_Agentic_AI_Pipeline.html) | You're building the agents, one phase at a time |
| [APA build plan](docs/Agentic_AI_Pipeline/2_Plan_Agentic_AI_Pipeline.html) | You want APA's decisions, costs and risks, and the map of all 20 concepts |
| [APA architecture](docs/Agentic_AI_Pipeline/1_Architecture_Agentic_AI_Pipeline.html) | You want the whole agent system on one page |
| [Decisions](docs/decisions.md) | You're wondering why the platform is built this way, or whether a choice is due a rethink |
| [Accepted risks](docs/accepted-risks.md) | You're about to add a collaborator, real data, or more spend |
| [Runbooks](docs/runbooks.md) | A deploy fails, the brake fires, or it's time for the regular chores |

<br>

<p align="center"><sub>Built by one person on a $5 budget, with a healthy fear of surprise AWS bills and of agents with write access · <a href="#top">Back to top ↑</a></sub></p>
