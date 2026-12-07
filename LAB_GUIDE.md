# Lab: Build an AI-Assisted Pull Request Pipeline

**COMP 4976 · AI-Driven Code Review · about 25 minutes · browser only**

In this lab you will take a small web app, switch on the automated checks that run on every pull request, add two AI code reviewers, and open a pull request that contains several problems. Then you will compare what each layer catches, tune one of the AI reviewers, and fix what they found.

```
Pull request ──► GitHub Actions gates ──► AI reviewers ──► You approve ──► Merge
                 tests, UI smoke test,     Gemini Action
                 dependency review,        CodeRabbit app
                 CodeQL, secret scan
```

**What you will practise**

- Running AI review inside a CI/CD pipeline instead of copying code into a chat window.
- Writing a GitHub Actions workflow safely: least-privilege permissions, a pinned action, and an API key stored as a secret.
- Telling an AI reviewer what *not* to flag, the main lesson from Cloudflare's production system.
- Checking AI output yourself, because one problem in this pull request will get past every tool.

---

## Before you start

You need:

1. **A GitHub account.** Sign in at github.com.
2. **A free Google AI Studio API key.** Go to **aistudio.google.com**, sign in with a Google account, choose **Get API key**, then **Create API key**. Copy it somewhere temporary.
3. **A modern browser.** You will not install anything.

> **Keep your API key private.** You will paste it into one place only: your repository's **Secrets** page. Never put it in a file, a commit, or a pull request comment.

**Model name for this lab:** `gemini-3.5-flash-lite` *(your instructor will confirm this on the day; free-tier models change).* Use this exact name, not an alias like `gemini-flash-latest`: aliases can move to a model with a much lower free limit (Gemini 3.8 Flash allows only about 20 requests a day).

---

## Step 1: Fork the repository and switch on the checks (3 min)

1. Open the lab repository your instructor shared and click **Fork**.
2. **Untick "Copy the `main` branch only".** You need the `lab-feature` branch too. Click **Create fork**.
3. In **your fork**, open the **Actions** tab and click **I understand my workflows, go ahead and enable them**. Forks start with workflows switched off.
4. Go to **Settings → Code security** (or **Advanced Security**). Under **CodeQL analysis**, choose **Set up → Default**, then **Enable CodeQL**.

**You should see:** the Actions tab lists a workflow called **PR checks**, and Settings shows CodeQL as enabled.

---

## Step 2: Install CodeRabbit on your fork (2 min)

1. Go to **coderabbit.ai** and choose **Sign in with GitHub**.
2. When asked which repositories to allow, choose **Only select repositories** and pick **your fork**.
3. Approve the permissions.

> **Signing up starts a 14-day free trial** of CodeRabbit. That covers this lab with time to spare. After the trial, CodeRabbit stays free on public repositories like your fork.

**You should see:** CodeRabbit's dashboard lists your fork.

---

## Step 3: Add the AI review workflow (5 min)

First, store your key as a secret:

1. In your fork, go to **Settings → Secrets and variables → Actions → New repository secret**.
2. Name: `GEMINI_API_KEY` (exactly). Value: your AI Studio key. Click **Add secret**.

Now create the workflow. Press the **`.`** key on your fork's main page to open the web editor, or use **Add file → Create new file**.

1. Open `lab/ai-review.yml` and copy its contents.
2. Create a new file at **`.github/workflows/ai-review.yml`** and paste.
3. Fill in the two `TODO_FILL_IN` values:
   - **TODO 1, permissions.** Replace the single placeholder line with two lines that give the job read access to the code and write access to pull requests:
     ```yaml
     permissions:
       contents: read
       pull-requests: write
     ```
   - **TODO 2, model.** Use the model name from "Before you start".
4. Commit directly to `main`.

**Why it looks like this:** the action is pinned to an exact commit, not `@latest`, because a third-party action runs with your token and your API key. The `permissions` block gives it only what it needs. Your key is read from Secrets at run time and never appears in the file.

**You should see:** `.github/workflows/ai-review.yml` on `main`, with no `TODO_FILL_IN` left in it.

---

## Step 4: Open the pull request (3 min)

1. Go to **Pull requests → New pull request**.
2. Make sure **base repository is your fork** and base is `main`. Compare: `lab-feature`.
3. Click **Create pull request**. Use any title.

> If the base says the original repository instead of your fork, change it. Pull requests to the original repo won't get your secret, so the Gemini review will fail.

**You should see:** checks start running at the bottom of the pull request within a minute.

---

## Step 5: Read the results and fill in the table (5 min)

Open `lab/who-caught-what.md` in another tab (or copy the table below). Then look at:

| Where to look | What it is |
|---|---|
| **Checks** at the bottom of the pull request, and the **Actions** tab for logs | The deterministic gates: tests, UI smoke test, dependency review, workflow and secret scanning |
| **Security → Code scanning**, or annotations in **Files changed** | CodeQL alerts, sometimes with a **Copilot Autofix** suggestion |
| Comments from **github-actions** | The Gemini Action's review, plus one "Conversation Context" summary comment it keeps updated |
| Comments from **coderabbitai** | CodeRabbit's summary and line comments |

Fill in one row per problem you find. Read the changed code yourself too: `src/pricing.js`, `src/server.js` and `src/public/index.html`.

| Issue | Tests | UI smoke | Dep. review | CodeQL | Gemini | CodeRabbit |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

**You should see:** at least one red check, AI comments from both reviewers, and at least one place where the two reviewers disagree or one missed something the other caught.

> CodeQL's first scan takes a few minutes. Carry on with the AI comments while it runs.

> **CodeQL says "No new alerts"?** That is a real result, not a mistake on your part. Rule-based scanners only recognise code patterns they have rules for. Record it in your table and check whether an AI reviewer caught something CodeQL missed.

---

## Step 6: Tune the reviewers (5 min)

AI reviewers are noisy until you tell them what matters. Cloudflare's reviewers are told exactly what *not* to flag.

1. Copy `lab/coderabbit.starter.yaml` to the repository root as **`.coderabbit.yaml`** on the **`lab-feature`** branch.
2. Read the `path_instructions`. They limit reviews of `src/` to security and correctness and tell CodeRabbit to skip style.
3. **Add one rule of your own** where it says `YOUR RULE`. For example, a rule for `src/public/**` about user-visible text, or a rule for `test/**`.
4. Commit to `lab-feature`. Then comment on the pull request:
   ```
   @coderabbitai full review
   ```
   Use `full review`, not `review`. Plain `review` only looks at new commits, and your config commit contains no code, so CodeRabbit would reply "Already reviewed".
5. In `.github/workflows/ai-review.yml` on `main` you can also widen Gemini's `exclude` list to cut noise. Gemini re-reviews on every new commit to the pull request.

**You should see:** a new CodeRabbit review with fewer style comments. Note in your table what changed.

---

## Step 7: Fix and re-check (4 min)

1. Fix **at least two** of the problems on `lab-feature`. You may accept an AI suggestion directly with **Commit suggestion**.
2. Watch the checks re-run and the AI reviewers update their comments.

**You should see:** the checks for the problems you fixed turn green, and the reviewers' new comments reflect your changes.

---

## Success checklist

- [ ] Workflows enabled and CodeQL on in your fork
- [ ] `GEMINI_API_KEY` stored as a secret (not in any file)
- [ ] `ai-review.yml` with least-privilege permissions and the pinned action
- [ ] A pull request inside your fork with reviews from **both** the Gemini Action and CodeRabbit
- [ ] One CodeRabbit review before tuning and one after
- [ ] "Who caught what" table filled in, including where the AIs disagreed
- [ ] At least two problems fixed and re-checked

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| No workflows run at all | Actions are off in forks by default. Step 1, item 3. |
| `lab-feature` branch is missing | You forked with "main branch only". Delete the fork and fork again, or download the changed files from the original repo's `lab-feature` branch and upload them to a new branch. |
| Gemini job fails at once with `GEMINI_API_KEY environment variable is required` | The secret is missing or not named exactly `GEMINI_API_KEY`. |
| Gemini job is **green but posts no comments** | The action logs API errors and still passes. Open the job log and look for a line starting with `✗ Error calling Gemini AI`. A `400`/`403` means a bad key (re-create the secret, no spaces); `404` means the model name is wrong or retired; `429` means a free-tier limit: if the message says *per day*, the key is used up until the time it gives, so ask a neighbour to pair with you. Otherwise wait a minute and re-run the job. |
| Log shows `503` and *"experiencing high demand"* | Google's servers are busy. Wait a few minutes, then re-run the job once. Each failed run retries several times and uses up part of your daily free limit, so don't keep re-running. |
| Gemini posts nothing and the log shows no error | The pull request is a draft, or `permissions` is missing `pull-requests: write`. |
| No CodeRabbit comment after 5 minutes | Check CodeRabbit is installed on *this* fork and that the pull request targets your fork's `main`. Then comment `@coderabbitai review`. |
| CodeRabbit is down | Continue with the Gemini review only and skip the instruction part of step 6. |
| Pull request opened against the original repository | Close it and open a new one with your fork as the base. |

---

## Stretch goals

- **Require a human.** Settings → Rules → Rulesets → New branch ruleset for `main`: require the PR checks to pass and one approval. Swap pull request links with a neighbour and review theirs.
- **Teach the reviewer a business rule.** One problem in this pull request is a business-rule error that no tool flags, because nothing in the repository describes the rule. Add the rule to `AGENTS.md`, comment `@coderabbitai full review`, and see whether it catches it now.
- **Break the pin.** Change the action in `ai-review.yml` from the commit SHA to `@latest` in a pull request and see what the workflow security check reports.
- **Your language.** Add `language: <your first language>` under `with:` in `ai-review.yml` and read the Gemini review in it.

---

## Why this matters

AI now writes a growing share of pull requests, and studies show human reviewers responding by approving more and commenting less. An AI reviewer in the pipeline gives fast first feedback on every change, but it misses context, it can be wrong, and it only gets useful once you tell it what matters. The deterministic gates catch what rules can catch, the AI catches more, and a person still decides what merges.
