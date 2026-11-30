# Runbooks

Everything you do to the platform by hand, in one place: what to do when something breaks, and the routine work. Find your situation below and follow its steps in order. Don't improvise: improvising is how permissions get widened "just this once".

## Find your runbook

**Something's wrong?** Find what you see. Not sure how urgent it is? Treat it as the more urgent one.

| What you see | When to act | Runbook |
|:--|:--|:--|
| An email says the budget action ran, or AWS calls fail with `explicit deny in a service control policy` | Now | [The budget brake fired](#the-budget-brake-fired) |
| A merged change broke something | Now | [A change made things worse](#a-change-made-things-worse) |
| Workflow runs, commits or AWS sessions you don't recognize | Now | [GitHub might be compromised](#github-might-be-compromised) |
| A fix can't wait, but the pipeline is down or you can't sign in | Now | [Break-glass](#break-glass-when-the-normal-route-is-unavailable) |
| A deploy workflow went red | Today | [A deploy failed](#a-deploy-failed) |
| A resource no longer matches its template | This week | [Drift](#drift-something-was-changed-by-hand) |
| Dependabot flags a package you never installed | This week | [A Dependabot alert](#a-dependabot-alert-names-a-package-you-never-installed) |

**Routine work:** [Regular upkeep](#regular-upkeep) · [Run the checks locally](#run-the-checks-locally) · [Add a project](#add-a-project) · [Remove a project](#remove-a-project) · [Add or remove a person](#add-or-remove-a-person)

**New here?** Read [Before you start](#before-you-start) once.

## Before you start

### House rules

> [!IMPORTANT]
> - `main` is protected. Every change is a branch, a pull request and a squash merge.
> - No keys, passwords or tokens in the repo. Ever. The pipeline signs in with OIDC, so it never needs them.
> - Never widen a role to `*`, not even "just this once".
> - Changed anything in `scripts/`? Run `bash tests/pipeline-test.sh`.
> - Deleting a stack folder never deletes the stack in AWS. That's always a deliberate, manual step.
> - If spend reaches the monthly budget, the brake freezes dev and prod until you release it. [The budget brake fired](#the-budget-brake-fired) talks you down.

### Reading the commands

- **Sign in first:** `aws sso login --sso-session <org>`.
- **Profiles:** `<org>-<env>-readonly` can look, `<org>-<env>-admin` can change things, and `<org>-mgmt-admin` works in the management account. Each command names the one it needs.
- **Placeholders:** `<org>` is your prefix (`acme` in the examples), `<env>` is `dev` or `prod`, `<stack>` is a full stack name like `<org>-<env>-<project>-<name>`, and `<mgmt-account-id>` is the management account's ID. Swap in your own values before you run anything.

## When something breaks

Whatever broke:

1. Find its runbook in [the table above](#find-your-runbook) and follow the steps in order.
2. Make the smallest change that stops the harm.
3. Write down what you did, why and when.
4. Changed anything by hand? Put the same change into code the same day, then [check for drift](#drift-something-was-changed-by-hand).

### The budget brake fired

- **You'll see:** an email saying the budget action ran. Previews, deploys and your workloads' own AWS calls fail with `explicit deny in a service control policy`.
- **What it means:** actual spend reached $5, so the brake froze dev and prod. You can still sign in through Identity Center and clean up.
- **You need:** `<org>-mgmt-admin`, and `<org>-<env>-admin` to delete stacks.

1. **Find what costs money.** In the management account, open **Billing and Cost Management → Cost Explorer**, group by **Service**, and look at the last 7 days.
2. **Stop it.** Delete or scale down the resource. To delete a whole stack, use the console or an admin profile: CloudFormation does the work with the service role, which the brake leaves alone. Empty its buckets first.

   ```sh
   aws cloudformation delete-stack --stack-name <stack> --profile <org>-<env>-admin
   ```

3. **Release the brake** from the management account. The first command prints the action ID and `EXECUTION_SUCCESS`; the second releases it:

   ```sh
   aws budgets describe-budget-actions-for-budget --account-id <mgmt-account-id> --budget-name <org>-monthly --query 'Actions[].[ActionId,Status]' --output text --region us-east-1 --profile <org>-mgmt-admin
   aws budgets execute-budget-action --account-id <mgmt-account-id> --budget-name <org>-monthly --action-id <action-id> --execution-type REVERSE_BUDGET_ACTION --region us-east-1 --profile <org>-mgmt-admin
   ```

**Check it worked:** re-run the workflow that failed. It no longer stops at `explicit deny`.

**Afterwards:** a released brake stays off for the rest of the month. On the first day of the next month, run the first command from step 3 again. It should print `STANDBY`; if it does not, re-arm the brake with `--execution-type RESET_BUDGET_ACTION`.

### A change made things worse

- **You'll see:** something broke, or behaves differently, after a merge.
- **What it means:** roll forward. Undo the change with a new commit through the pipeline, not by hand.
- **You need:** nothing in AWS. The pipeline does the work.

> [!WARNING]
> A revert does not bring deleted data back. A change that replaces a bucket keeps the old one (`UpdateReplacePolicy: Retain`); a deleted stack or bucket is gone for good.

1. **Revert it on a new branch.**

   ```sh
   git switch main && git pull
   git switch -c revert-<commit>
   git revert <commit>
   ```

2. **Open a pull request and read the preview.** `Preview dev` and `Preview prod` should show the change being undone, and nothing else.
3. **Merge, then approve prod.**

**Check it worked:** the deploy runs green in dev and prod, and the problem is gone.

### GitHub might be compromised

- **You'll see:** workflow runs, commits or AWS sessions you don't recognize.
- **What it means:** someone else may be using the pipeline's way into AWS.
- **You need:** `<org>-<env>-admin` in each workload account.

1. **Shut GitHub out of AWS.** In each workload account, change the plan and deploy roles' trust policies to deny all, or delete the OIDC provider.
2. **Rotate your GitHub credentials.**
3. **Find out what it did.** Search CloudTrail for sessions named `plan-<run id>` or `deploy-<project>-<run id>`.

**Check it worked:** re-run any preview. It now fails to sign in to AWS.

### Break-glass: when the normal route is unavailable

- **You'll see:** a fix can't wait, and the pipeline is down or too slow (level 1), or Identity Center is down or you're locked out (level 2).
- **What it means:** you're about to change AWS by hand. Escalate only as far as you must, and clean up afterwards.
- **You need:** an admin profile for level 1. For level 2, the management root user's password and one of its MFA devices, from Bitwarden.

**Level 1: the pipeline is down or too slow.**

1. Sign in with `aws sso login --sso-session <org>`.
2. Make the smallest change that stops the harm.
3. Write down what, why and when.
4. Put the same change into code the same day.
5. Run drift detection, and review your session in CloudTrail.

**Level 2: Identity Center is down, or you are locked out.** A last resort. Read it now; do not rehearse it.

1. Sign in at `https://console.aws.amazon.com/` as the management root user, with its password and one MFA device from Bitwarden.
2. In IAM, create a temporary user named `breakglass-temp` with the `AdministratorAccess` policy and a console password.
3. Sign out, then sign in as `breakglass-temp`.
4. Switch role into the target account: from the account menu choose **Switch role**, and enter the account ID and the role name `OrganizationAccountAccessRole`.
5. Make the smallest fix.
6. Delete `breakglass-temp`, and write down what you did.

### A deploy failed

- **You'll see:** a project's deploy workflow goes red.
- **What it means:** CloudFormation couldn't apply the change. The stack's status says what state it was left in.
- **You need:** `<org>-<env>-readonly` to look, and `<org>-<env>-admin` for some fixes.

1. **Read the failing events.**

   ```sh
   aws cloudformation describe-stack-events --stack-name <org>-<env>-<project>-<name> --query "StackEvents[?contains(ResourceStatus,'FAILED')].[LogicalResourceId,ResourceStatusReason]" --output table --profile <org>-<env>-readonly
   ```

2. **Get the stack's status.**

   ```sh
   aws cloudformation describe-stacks --stack-name <org>-<env>-<project>-<name> --query 'Stacks[0].StackStatus' --output text --profile <org>-<env>-readonly
   ```

3. **Do what the table says for that status.**

| Status | What it means | What to do |
|---|---|---|
| `UPDATE_ROLLBACK_COMPLETE` | An update failed and was undone | The stack is healthy. Fix the cause in a new pull request |
| `ROLLBACK_COMPLETE` | The first creation failed, and the stack cannot be updated | Fix the cause, delete the stack with an admin profile, then use **Run workflow** on the project's workflow |
| `UPDATE_ROLLBACK_FAILED` | The rollback itself failed | Fix the cause, then run `aws cloudformation continue-update-rollback --stack-name <stack>` with an admin profile |
| `DELETE_FAILED` | A resource could not be deleted, often a bucket that is not empty | Empty or keep the resource, then retry |
| `REVIEW_IN_PROGRESS` | An empty shell left by a preview of a new stack | Harmless. The next deploy uses it |

A bucket that holds objects cannot be deleted, so a stack delete, or the rollback of a failed first deployment, can stop at `DELETE_FAILED`. Empty the bucket (S3 console → the bucket → **Empty**), then delete again.

**Check it worked:** the project's next deploy run goes green.

### Drift: something was changed by hand

- **You'll see:** the monthly drift check finds differences, or a resource no longer matches its template.
- **What it means:** someone changed something outside a pull request.
- **You need:** `<org>-<env>-admin`.

1. **Start a drift check.**

   ```sh
   aws cloudformation detect-stack-drift --stack-name <stack> --query StackDriftDetectionId --output text --profile <org>-<env>-admin
   ```

2. **Wait about a minute, then list what changed.**

   ```sh
   aws cloudformation describe-stack-resource-drifts --stack-name <stack> --stack-resource-drift-status-filters MODIFIED DELETED --profile <org>-<env>-admin
   ```

3. **Resolve every difference.** Put the real change into the template, or put the resource back.

**Check it worked:** run steps 1 and 2 again. Step 2 lists no resources.

### A Dependabot alert names a package you never installed

- **You'll see:** a Dependabot alert for a package that isn't in `pyproject.toml`.
- **What it means:** `uv.lock` pins every package your tools depend on, so Dependabot can alert on any of them. They run only in CI and on your Mac, never in AWS: treat an alert as real but not urgent.
- **You need:** nothing in AWS.

1. **See which tool brings the package in:** `uv tree --invert --package <name>`.
2. **Try a normal upgrade:** `uv lock --upgrade-package <name>`. If `uv.lock` changes, open a pull request.
3. **If nothing changes,** the tool pins that exact version. Wait for the tool's next release, or force a fixed version with `override-dependencies = ["<name>==<version>"]` under `[tool.uv]` in `pyproject.toml`, with a comment saying when to remove it.

**Check it worked:** once the pull request merges, Dependabot closes the alert.

## Routine work

### Regular upkeep

| Task | How often | How |
|---|---|---|
| Merge Dependabot pull requests | Weekly | Read the preview, merge, approve. After a Python update, run `git pull && uv sync` |
| Read Dependabot alerts | Weekly | GitHub: **Security → Dependabot** |
| Review IAM Access Analyzer findings | Weekly | Console, management account |
| Check spend against the budget | Monthly | Billing and Cost Management, or the budget emails |
| Check the budget brake is armed | Monthly | The first command in [The budget brake fired](#the-budget-brake-fired), step 3, prints `STANDBY` |
| Detect drift on every stack | Monthly | Steps 1 and 2 of [Drift](#drift-something-was-changed-by-hand) |
| Update your local tools | Monthly | `uv self update` |
| Review Identity Center users and these documents | Quarterly | Remove anything unused |
| Confirm both root MFA devices work | Twice a year | Sign in as the management root user |

### Run the checks locally

The same checks a pull request runs, so you can fail in private first.

- **When:** before you push a branch.
- **You need:** `uv`, plus `cfn-guard`, `actionlint` and `shellcheck`, which are separate installs. CI downloads pinned, checksum-verified copies.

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

### Add a project

- **When:** you want a new project, with its own stacks and its own deploy workflow. In short: copy the sample, rename a few things, open a pull request.
- **You need:** nothing in AWS, unless the note below applies. The pipeline does the work.

> [!NOTE]
> If the project needs a resource type the service role can't create yet, widen `bootstrap/workload/pipeline-identity.yml` in its own pull request first, then redeploy it by hand in dev and prod. By hand, because the pipeline isn't allowed to give itself more power.

1. **Pick a name.** 2 to 20 lower-case letters, digits or hyphens, starting with a letter. It ends up in every stack and resource name, so pick one you like.
2. **Add a stack.** Create `projects/<project>/stacks/00-<name>/` with `template.yml`, `dev.json` and `prod.json`, and follow the [names](#names) below.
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

**Check it worked:** list the project stacks in each account. Among them you should see `<org>-dev-<project>-<name>` and `<org>-prod-<project>-<name>`.

```sh
for env in dev prod; do
  aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query "StackSummaries[?starts_with(StackName,'<org>-$env-')].StackName" --output text --profile <org>-$env-readonly
done
```

#### Names

A stack's name comes from its folder, so you never pick one by hand. It's `<org>-<env>-<project>-<name>`, where `<name>` is the folder without its number: `projects/sample/stacks/00-bucket` becomes `acme-dev-sample-bucket`.

Name every resource a project creates `<org>-<env>-<project>-...` too. This isn't just tidiness: the service role can only create resources whose names start with `<org>-<env>-`. IAM roles also need the permissions boundary `<org>-workload-boundary-<env>`.

### Remove a project

- **When:** a project is finished and should be gone from dev and prod.
- **You need:** `<org>-<env>-admin`.

1. **Empty each of its buckets.** S3 console → the bucket → **Empty** (this removes old versions too).
2. **Delete its stacks in dev and prod**, in the console or with:

   ```sh
   aws cloudformation delete-stack --stack-name <stack> --profile <org>-<env>-admin
   ```

   If one stops at `DELETE_FAILED`, a bucket was not empty yet: empty it and delete again.
3. **Delete its files.** In a pull request, delete `projects/<project>/` and `.github/workflows/deploy-<project>.yml`.

**Check it worked:** list the project stacks in each account. None of the names start with `<org>-<env>-<project>-`.

```sh
for env in dev prod; do
  aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query "StackSummaries[?starts_with(StackName,'<org>-$env-')].StackName" --output text --profile <org>-$env-readonly
done
```

### Add or remove a person

- **When:** someone joins or leaves.
- **You need:** `<org>-mgmt-admin` for Identity Center, and admin rights on the GitHub repository.

**Add someone**

1. **Close the risks first.** Close the [accepted risks](accepted-risks.md) that say "before adding a collaborator".
2. **Give them AWS access.** Create an Identity Center user with only the permission sets they need.
3. **Give them GitHub access.** Add them to GitHub, `CODEOWNERS` and the `prod` reviewers.

**Remove someone**

1. Disable their Identity Center user.
2. Remove them from GitHub.

## What you can rebuild

A lost workload account can be rebuilt from code. The data cannot. Decide how you would recover data before putting anything valuable in a bucket.
