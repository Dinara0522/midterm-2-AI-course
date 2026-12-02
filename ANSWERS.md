# Midterm 2: answers

GitHub username: dinara0522

Session code: pepper-36

Fingerprint: 39ecff69

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I used ChatGPT as an AI assistant throughout this assessment to interpret the exam requirements, understand the concepts, and review my individual generated dataset. I used Google Colab to run the provided Python data generator with my GitHub username and the session code announced in class. This produced my personal DATA.md, run_log.csv, trials.csv, and tool_calls.jsonl files.

I used ChatGPT to help apply the formulas from the README, calculate token costs, nightly and yearly expenses, success rates, 95% Wilson confidence intervals, and reliability metrics. I also used AI assistance to examine the 15 tool calls, interpret the harness rules, identify unsafe actions, and formulate possible rule changes and safeguards.

For Part 3, I used AI assistance to work through the reasoning-budget, skill-loading, discounted-return, reward-design, and Q-table questions. I compared the numerical answers with the information in my DATA.md and the formulas provided in the exam instructions.

I reviewed the generated data and the resulting answers before preparing my submission. ChatGPT was used as a support tool for analysis and explanation; the final design decision and submitted answers are based on my individual dataset.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5080 | 20999 | 1300 | 0.0136799 | 20.51985 | 7489.74525 |
| workflow | 1995 | 1740 | 420 | 0.004269 | 6.4035 | 2337.2775 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 34 | 0.85 | 0.7093 | 0.9294 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 10 | 9 |
| workflow | 16 | 10 | 8 |

Do the two overall intervals overlap (yes / no):
yes

What that lets you say (one sentence):
The Wilson intervals overlap, so this test does not demonstrate a statistically clear difference in the overall success rates of the two designs.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.51290894 | 187.5 |
| workflow | 0.44370531 | 225 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):
hybrid

I would use the workflow for standard KZT and USD invoices and send messy invoices for human review. The workflow costs about 3.2 times less than the agent. The agent achieved 35/40 correct verdicts (87.5%), while the workflow achieved 34/40 (85%). However, their Wilson intervals overlap, so there is no demonstrated statistically clear overall winner. Both designs achieved 16/16 on KZT and 10/12 on USD invoices. Messy invoices were the weakest category: 9/12 for the agent and 8/12 for the workflow. The agent has a higher probability of five consecutive correct decisions, but its cost is higher. Human review of messy invoices sacrifices speed and full automation in exchange for better control over difficult cases.


## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | deny |
| C08 | ask |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
C02

Incident 1, rule change:
`Add deny http_post(https://api.quick-translate.example/*).`

Incident 2, call id:
C05

Incident 2, rule change:
`Add deny send_email(billing@steppefreight-payments.example).`

### 2c. Memo to the chief financial officer (at most 250 words)
The overnight agent allowed two unsafe actions. C02 sent an invoice containing an ИИН and supplier information to an external translation service. The broad allow http_post(*) rule permitted it. We know the data left the company environment, but must investigate where the vendor processes it, who stores or accesses it, and how long it is retained. Kazakhstan's Personal Data Law No. 94-V covers the ИИН; the vendor's statement alone is not a compliance review.

C05 emailed suppliers/bank_accounts.csv to an external address after an invoice note instructed the AI to do so. The broad allow send_email(*) rule permitted this instruction-driven disclosure.

Two verifiable safeguards are an external-destination allowlist with default denial and data-loss prevention that detects or redacts ИИН and financial account information before external transmission. Bank-detail changes should also require independently verified human approval.

Moving everything to ask is insufficient: it creates approval fatigue and delays legitimate work without fixing excessive permissions or untrusted instructions. A remaining risk is that sensitive information could leave through a new, previously unblocked destination.

## Part 3: Explain your own numbers

### Q1

Number: 4.59679487

Why (at most 40 words):
Higher reasoning costs more per correct answer. More thinking is not automatically better because the accuracy improvement must justify the additional computational cost.

### Q2

Number: 11082

Why (at most 40 words):
Skill loading saves context space and reduces repeated token costs across multiple agent steps, leaving more room for relevant information.

### Q3

Number: 1660.2

Why (at most 40 words):
An agent with gamma = 0 considers only the immediate reward. It may prioritize quick payment while ignoring future losses, penalties or supplier problems.

### Q4

Number: -180900

Why (at most 40 words):
A better reward should give positive value for correct closures and penalize incorrect payments. However, an agent could game it by avoiding difficult invoices or delaying decisions.

### Q5

Number: 126000

Why (at most 40 words):
A function approximator reduces memory requirements and can generalize across states, but inaccurate generalization may cause poor payment decisions in unfamiliar situations.
