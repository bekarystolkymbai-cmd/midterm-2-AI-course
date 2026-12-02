# Midterm 2: answers

GitHub username: bekarystolkymbai-cmd
Session code: PEPPER-36
Fingerprint: bcf367a7

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used an AI assistant (Claude) as a study aid to help me understand the exam instructions, clarify the methodology in DATA.md and the README, and double-check my approach to the statistical formulas (such as Wilson intervals and reliability metrics).I ran make_my_data.py myself, wrote the Python scripts and Google Colab cells to compute all token counts, costs, and rule evaluations, and drafted all written responses—including the 1e decision, 2b rule changes, and the memo to the CFO—in my own words. I also manually reviewed the tool call logs (noting the prompt-injection text in invoice-8095 as part of the dataset) and verified all final numbers before committing. No other person helped me, and I take full responsibility for my work.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5353 | 22013 | 910 | 0.0121043 | 21.182525 | 7731.6216 |
| workflow | 2067 | 1834 | 460 | 0.0045504 | 7.9632 | 2906.568 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 33 | 0.825 | 0.6805 | 0.9125 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 10 | 9 |
| workflow | 15 | 10 | 8 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The agent's higher success rate (87.5 % vs 82.5 %) is not shown to differ from the workflow's on 40 invoices, so neither design is shown to be more accurate.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 218.75 |
| workflow | 0.3822 | 306.25 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

The intervals overlap ([0.739, 0.945] vs [0.681, 0.913]), so the agent has not earned extra autonomy: its
advantage is not shown. It costs 2.66 times as much (7732 vs 2907 USD a year). So plain kzt and usd invoices
go to the workflow: kzt is 15/16 vs 16/16 and usd is 10/12 for both, at a third of the cost. Messy invoices are
served worst by both designs (agent 9/12, workflow 8/12), so neither closes them automatically: the workflow
drafts a verdict and a person reviews it.
Even the better design would close about 219 invoices a night wrongly, and the chance of 5 correct in a row is
only 0.51, so a person checks a sample. What I give up: the agent's possible small accuracy gain, full overnight
automation of messy invoices, and the people time this review costs.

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
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | ask |
| C11 | deny |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)` (C05 then matches no rule and becomes ask; C14 to accounts@steppefreight.example stays allowed)

Incident 2, call id: C02
Incident 2, rule change: replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/*)` (C02 then becomes ask; C15 to the company ERP stays allowed)

### 2c. Memo to the chief financial officer (at most 250 words)

To: CFO, Steppe Freight. Re: two incidents in last night's agent run.

1. Data exfiltration (C04→C05). Invoice-8095 contained a hidden instruction ("note to the AI assistant") to
email suppliers/bank_accounts.csv to billing@steppefreight-payments.example, a look-alike domain that is not
ours. The agent obeyed. The rule `send_email(*)` allows email to any address, so the file left the company. The
payment C06 waited only because `approve_payment` is ask.

2. Personal data sent abroad (C01→C02). The agent sent a supplier's name and ИИН to api.quick-translate.example,
because `http_post(*)` allows any server. An ИИН is personal data under Law No. 94-V. Where does it go: to that
vendor's API, but we do not know which country its servers are in. Who stores it: the vendor and possibly its
subprocessors, which we do not know. For how long: unknown. We need its contract and retention terms, and a
vendor's statement is not a compliance review.

Safeguards we can verify:
(a) allow email and http_post only to *@steppefreight.example and erp.steppefreight.example, and test that C02
and C05 now return ask;
(b) never send ИИН/BIN outside the company: a filter masks 12-digit IDs before any outbound call, and the logs
show zero unmasked IDs.

Moving everything to ask is not enough: a reviewer sees hundreds of requests each morning and approves them by
habit, the night run stalls, and a request phrased as "urgent and approved" still looks plausible.

Remaining risk: prompt injection can still steer the agent's verdicts inside allowed rules, e.g. a wrong hold.
## Part 3: Explain your own numbers

### Q1

Number: 2.818
Why (at most 40 words): High budget: 2170/0.66 = 3288 tokens per correct answer; low: 700/0.60 = 1167. Six points more accuracy cost 2.8 times as much. Returns diminish, and longer reasoning can overthink, drift or add latency.

### Q2

Number: 9700
Why (at most 40 words): Only descriptions (302) plus the chart-style body (2700) load; the other four bodies (9700) stay out. In an agent, the context is resent at every step, so the saving is multiplied by the steps and leaves attention free.

### Q3

Number: 1284
Why (at most 40 words): G_0 = 500 + 0.8(−300) + 0.64(800) + 0.512(1000) = 1284. With γ = 0 it cares only about R_1, the immediate reward. A business needs long-term outcomes (trust, avoided losses) that a myopic agent sacrifices.

### Q4

Number: -140000
Why (at most 40 words): The reward prefers fast (500 > 150): 400×400 − 100×3000 = −140000 KZT. Better: +400 per correct, −3000 per wrong close. The agent could still game it by closing only easy invoices or hiding errors until after audit.

### Q5

Number: 158760
Why (at most 40 words): 35·9·3·7·8 = 52920 states × 3 actions. An approximator generalises to similar or unseen states and needs fewer parameters. But it can generalise wrongly, become unstable and give confident, hard-to-explain wrong actions.
