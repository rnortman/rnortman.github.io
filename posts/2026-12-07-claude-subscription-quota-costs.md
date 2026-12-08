---
layout: default
title: "What Claude Code actually costs on a subscription: a measured quota cost model"
date: 2026-12-07
---

Disclaimer: Claude wrote the first draft of this post and did the data analysis,
under my direction. I lightly edited to make it slightly less Claudish and make
sure it wasn't saying something stupid.

# What Claude Code actually costs on a subscription: a measured quota cost model

A Claude subscription doesn't bill per token. It meters usage against limits, chiefly a
five-hour window and a seven-day window, and shows each as a percentage. Anthropic doesn't
publish how many tokens of which model and kind make up one percent.

I measured it over about a week of my own heavy Claude Code use. The data covers five seats
in one Claude Team organization: four premium seats and one standard seat. The method is to
regress the quota readings on the token counts in the session logs. Further down, the
results are converted to Pro and Max equivalents.

There are two headline findings: **Fable is relatively expensive on subscription
compared to the API (by ~2x), and if you use `claude -p` setting an environment
variable saves you up to 20% of your usage.** (Or viewed the other way: `claude
-p` is 25% more expensive *unless* you set `CLAUDE_CODE_ENTRYPOINT`.)

**1. Fable uses far more subscription quota than its API price implies, relative
to Opus.** On the weekly meter, a Fable token costs about 3.5–3.8 times an Opus
token of the same kind. At API list price the ratio is 2× (1× for cache reads).
The Sonnet data should be taken with a grain of salt (see explanation below).
The Fable difference is not small:

| seven-day meter, cost per token relative to Opus | 5-min cache write | 1-hour cache write | cache read | output |
|---|---|---|---|---|
| **Fable**, subscription | **3.46×** [3.27, 3.72] | not fitted | **3.76×** [3.41, 4.29] | **3.69×** [3.20, 4.17] |
| Fable, API list price | 2× | 2× | 1× | 2× |
| Sonnet, subscription | 0.57× [0.36, 0.74] | 0.69× [0.25, 1.00] | 0.53× [0.31, 0.68] | 0.79× [0.51, 1.23] |
| Sonnet, API list price | 0.5× | 0.5× | 0.5× | 0.5× |

How to read the table:

- Brackets are 90% intervals (5th–95th percentile) from a bootstrap that resamples whole
  (account, UTC day) blocks; the intervals section below explains why.
- **Fable** is clear of its list ratio in every category, on both meters (3.1–3.9× on the
  five-hour meter), and in every fit form I tried.
- **Sonnet**'s point estimates sit above 0.5×, but every interval but one includes 0.5×, and
  that one (output) only just misses it. On the five-hour meter, Sonnet output is *below*
  list: 0.28× [0.00, 0.49]. So the data doesn't show Sonnet being priced differently from
  its list price relative to Opus.

**2. On my headless runs, weekly-quota cost per token fell by about 20% after I
set `CLAUDE_CODE_ENTRYPOINT` to a custom value.** Before the change, my headless
runs (`claude -p`, launched by [ccc](https://github.com/rnortman/ccc) or
[brenn](https://github.com/rnortman/brenn)) carried Claude Code's default label
for `claude -p` runs, `sdk-cli`. Afterwards they carried a custom one (`ccc` or
`brenn`). From then on, each token cost 0.80× as much seven-day quota as before;
put the other way, `sdk-cli` tokens cost 1.25× [1.24, 1.26] as much. On the
five-hour meter the factor was 0.50×, an even greater effect. (Normal
interactive `claude` sets this to `cli`.)

What that rests on, and what it doesn't cover:

- It is a before/after comparison over about 1.5 days of post-change data. In my data the
  label switch is almost perfectly collinear with time. A pure "everything after that hour"
  step fits as well as a label effect (0.803 against 0.80). What separates the two is a
  small concurrent control: about $68 of list-price interactive traffic, whose label didn't
  change and whose cost didn't drop. It is enough to rule out a clock effect of that size,
  but not by a wide margin (details below).
- It was measured only on headless runs that were otherwise `sdk-cli`. I didn't change the
  label on interactive sessions and didn't test them.
- The ±1% interval covers sampling only. The bigger uncertainties are systematic. The same
  model also found an unexplained 1.29× [1.18, 1.40] difference between two of my hosts on
  `sdk-cli` tokens, about the size of the headline. So effects of that size can sit in this
  data without an explanation.
- A server-side change at that hour that touched only non-interactive traffic can't be
  ruled out from my data alone.

That said, even in ~1.5 days I had a *lot* of usage, across four Team Premium
accounts and one Team Standard, and every way I've cut the data to test this
result it comes out as a strong result.

What also strengthens the causal reading is outside my data. The Claude Code
issue [#97074](https://github.com/anthropics/claude-code/issues/97074) collects
controlled A/B tests, and several of them find the same workaround, a custom
label, on the five-hour window. On the weekly window the thread is split:

- one controlled single-variable A/B finds `sdk-ts` (the Agent SDK's default label) costs
  1.14× (95% CI 1.06–1.21) a custom label with caching on, and 1.32× uncached;
- other reports find the weekly meter unaffected, including one on a workload of mostly
  cache reads.

My weekly 1.25× comes from passive data, not an A/B. It agrees with the first and disagrees
with the second, so treat it as one measurement.

If you want to try it:

- Under `-p`, Claude Code rewrites `CLAUDE_CODE_ENTRYPOINT=cli` to `sdk-cli`, so `cli`
  doesn't work. Use another value.
- A custom label under `-p` adds one session-title request per run, which `sdk-cli` runs
  never made. `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1` removes it again, so I set that too.
- Overwrite the variable rather than relying on inheritance. A process started from inside
  another Claude Code session inherits that session's label. One commenter on #97074 also
  found that a tmux server first started from inside a Claude session passes the label on
  to every interactive session later opened in it, so those stop recording `cli`. ccc's
  interactive `launch` removes the variable for that reason.

These observations come from probing Claude Code 2.1.337, except the tmux one, which is from
the thread.

**Is this allowed?** Some have worried that changing the label sidesteps usage
limits. My view, which is not a legal reading: the variable exists so a client
can name itself, and the name goes back to Anthropic's servers with every
request. Setting it to your tool's real name is using it as intended and tells
Anthropic exactly what is calling `claude`. Making it pretend to be the plain
`cli`, or another client, would be the hack. So use your tool's honest name. ccc
sends `ccc` and brenn sends `brenn`; don't use `cli` or another client's name.

**A caution before you set it.** T3 Code issue
[#34562](https://github.com/pingdotgg/t3code/issues/34562), open since 2026-11-11, reports
that on Claude Code 2.1.322, with `CLAUDE_CODE_ENTRYPOINT=t3-code`, auto mode stopped using
its server-side safety check. It sent a separate `claude-sonnet-5` classifier request for
every tool call instead. Those requests are billed but don't appear in session transcripts.
The reporter's `--debug` A/B counted one "new action being classified" line per tool call
with the custom entrypoint, and none with `cli` or `sdk-ts`.

I checked this on Claude Code 2.1.337, running directly in auto mode with `--debug` and
Haiku as the main model:

- headless arms: label unset, `ccc` and `cli`;
- interactive arms in tmux: label unset and `ccc`.

No arm logged any local classification, and every classifier decision carried the
server-side classifier context, including those under `ccc`. That covers one version, one
main model and a few tool calls per arm. It is untested whether the path depends on the main
model. So check your own setup with `--debug` (look for
`[auto-mode] new action being classified`) before relying on a custom label. Billed requests
that never reach the transcripts would also be invisible to a token-count analysis like this
one. On 2.1.337, though, the weekly meter went down, not up.

**Where the code and data come from.**

- [ccc](https://github.com/rnortman/ccc) runs agents as one-shot subprocesses on
  Claude Code, Codex or Goose, and picks which subscription account to spend
  from live usage data. It launched most of the work measured here, and its
  0.8.0 release sets the entrypoint label on headless runs. This is particularly
  useful if you want to combine multiple billing sources (e.g. subscription and
  API) in one workflow. Now that I know that Fable is relatively expensive on
  subscription, I'll be sending more Fable requests to the API key (which gives
  free monthly API credits).
- [brenn](https://github.com/rnortman/brenn) is a self-hosted framework that
  runs LLM agents through Claude Code. A small share of the traffic in this data
  set is its agents, which got their own label at the same time.
- [claude-usage-mqtt](https://github.com/rnortman/claude-usage-mqtt) is a daemon that polls
  Claude Code's usage windows for each login profile. Its poll log supplies every quota
  reading used here.
- [ccc-agentgen](https://github.com/rnortman/ccc-agentgen) holds the analysis.
  The collection, dataset and fitting scripts are in its `scripts/` directory.
  The chart and table scripts are published beside this post. (This is also
  where I have published my own workflows that I use with `ccc`.)

I am not releasing my raw data since the logs contain private information and
anonymizing them would be a lot of work. With the repos above you can repeat
this analysis on your own data.

---

## The data

- **Period.** Quota readings and calls from 2026-11-29T14:48Z to 2026-12-07T23:17Z (all times
  UTC). One-decimal readings were available from about 2026-12-01T18:44Z, so the fits use
  roughly six days.
- **Accounts.** Five seats in one Claude Team organisation:
  - Accounts A–D are premium seats and make up the training set.
  - Account E is a standard seat and is held out. Its quota is modelled as one fifth of a
    premium seat's, and it is used only to test predictions.
- **Calls.**
  - Attributed calls: 58,030 `sdk-cli`, 5,716 `cli` (interactive) and 15,041 with a custom
    label.
  - Training tokens: about 5.96 billion. By list-price cost they are 71.7% `sdk-cli`, 6.0%
    `cli` and 22.3% custom-labelled.
  - Models: mostly Opus 5.5, Fable 5.2 and Sonnet 5.5, with traces of Haiku.
- **Quota readings.**
  - [claude-usage-mqtt](https://github.com/rnortman/claude-usage-mqtt) polls each
    account's usage windows about every eight minutes and logs every poll.
  - The endpoint's documented value is a whole percent. The response body also carries a
    one-decimal value, which is used where it agrees with the whole number.
  - A reading is precise to 0.1 point, about the rise of one eight-minute interval of heavy
    use.
- **Which meters.** This post models the five-hour window and the all-model seven-day
  window. The premium seats also report a separate Fable-only weekly window; the standard
  seat doesn't. Anthropic documents a separate weekly Fable limit for Max plans too. I did
  not model it, because it's documented to simply be `1 Fable% = 0.5 general%`.

## Converting to your plan

All quota figures in this post are percent of one **Team premium seat**'s quota. Anthropic's
help pages give these ratios to Pro:

| plan | five-hour (per-session) allowance | weekly allowance | source |
|---|---|---|---|
| Pro | 1× | 1× | — |
| Team standard seat | 1.25× Pro | not stated | ["What is the Team plan?"](https://support.claude.com/en/articles/9266767-what-is-the-team-plan) |
| Team premium seat | 6.25× Pro | not stated | same page |
| Max | 5× Pro | 5× Pro | ["What is the Max plan?"](https://support.claude.com/en/articles/11049741-what-is-the-max-plan) |

So, per session, a premium seat is 6.25 / 5 = 1.25× Max, and a standard seat is 1.25 / 6.25
= one fifth of a premium seat. That one-fifth is exactly the tier ratio the fit assumes for
Account E. The held-out prediction is consistent with it: on the five-hour meter it is
within 12 points of 940.

The Team page gives the ratios for the per-session (five-hour) allowance only. The weekly
conversions below assume the same ratios hold weekly. That is an assumption, not something
Anthropic states for Team.

Under it:

| to express a premium-seat weekly figure as… | multiply percent by | or divide $-per-100% by |
|---|---|---|
| Max | 1.25 | 1.25 |
| Pro | 6.25 | 6.25 |
| Team standard | 5 | 5 |

## From readings to observations

The pipeline is three scripts in ccc-agentgen. Their module docstrings give the details.

1. `usage_collect.py` gathers per-call usage records from every host's session logs. Each
   record has the model, the token counts per category, the entrypoint label and the
   session.
2. `quota_readings.py` turns the poll log into readings (account, window, time, percent,
   precise or not). `quota_dataset.py` then pairs consecutive readings of an account. Each
   pair (one *observation*) gets the tokens of every call that account made in between, on
   any host, per entrypoint group, model and token category. A call is assigned to an
   account through the launcher's records of which account each session ran under.
3. Observations are flagged and left out of the fit when:
   - the window reset;
   - a reading is at 100% (the rise is cut off);
   - the value fell for another reason;
   - either reading is a whole number (imprecise).
4. `quota_fit.py` merges consecutive usable observations of an account into **bins of at
   least 60 minutes**, because a single eight-minute interval is too noisy to fit. That
   gives 503 training bins on the seven-day meter and 491 on the five-hour meter.

One event needed care. Account D had a one-off free usage reset late on 2026-12-07. It
shows as 100 → 0 with no change to the reset time, so it is flagged and left out. The
seven-day meter then read 0.0 for eight minutes while 80 calls went through, which looks
like lag after the reset. Leaving that interval or its bin out moves the headline multiplier
by at most 0.008 (0.795–0.806).

## The fits

Every fit is least squares of each bin's quota rise on its tokens, with no intercept and no
negative coefficients. The token categories are:

- 5-minute cache writes;
- 1-hour cache writes;
- cache reads;
- output;
- uncached input.

A (model, category) column is fitted when it is at least 0.5% of the training bins'
list-price cost.

| fit | what it assumes | parameters |
|---|---|---|
| proportional | quota is a fixed share of API list price | 1 |
| per-model | one quota-per-list-dollar rate per model | 3 |
| single-regime | one rate per (model, category) column, entrypoint ignored | 11 |
| **group multiplier** | one rate per column for custom-label tokens; `sdk-cli` and `cli` tokens each scaled by one multiplier | 13 |
| group × category multiplier | one multiplier per (entrypoint group, category) | 19 |
| full split | separate columns for each entrypoint group | 30 |

The two multiplier fits are bilinear. They are solved by projected Gauss-Newton, each step
one non-negative least-squares solve. I use the group multiplier fit for the cost model, for
reasons given under cross-validation below.

Labels are grouped as `sdk-cli`, `cli` and "custom" (any other value). This assumes the
meter treats every custom string alike. My two custom labels can't test that: `brenn` is
0.2% of training tokens, and its intervals span 0.3–1.7×.

### Results: the cost model

**Rates.** Seven-day meter, group multiplier fit, priced for custom-label tokens. The unit
is percent of one Team premium seat's weekly quota per million tokens. For Max, multiply by
1.25; for Pro, by 6.25 (under the weekly assumption above). Intervals are the bin bootstrap
(200 resamples), 5th–95th percentile.

| model | 5-min cache write | 1-hour cache write | cache read | output |
|---|---|---|---|---|
| Opus 5.5 | 0.501 [0.465, 0.541] | 0.498 [0.454, 0.533] | 0.00996 [0.00932, 0.0107] | 1.93 [1.66, 2.18] |
| Fable 5.2 | 1.74 [1.67, 1.82] | not fitted | 0.0374 [0.0353, 0.0452] | 7.13 [6.39, 7.51] |
| Sonnet 5.5 | 0.284 [0.228, 0.397] | 0.344 [0.270, 0.495] | 0.00525 [0.00330, 0.00761] | 1.53 [0.90, 1.87] |

**Entrypoint multipliers.** Relative to custom-labelled tokens, with block-bootstrap
intervals:

| entrypoint | seven-day | five-hour |
|---|---|---|
| custom label | 1.00× | 1.00× |
| `sdk-cli` (headless, unlabelled) | 1.25× [1.24, 1.26] | 1.98× [1.97, 2.01] |
| `cli` (interactive) | 1.17× [1.03, 1.26] | 1.03× [0.96, 1.12] |

A token costs its model and category's rate above, times its entrypoint's multiple.

![Subscription quota cost relative to Opus vs API list price, per category, both meters](images/model-multipliers.png)

*Fable (orange) and Sonnet (blue) cost per token relative to Opus; black bars are the API
list-price ratio. The intervals shown are the bin bootstrap, which is narrower than the
block-bootstrap intervals in the headline table. Fable's 1-hour cache writes are below the
column cutoff.*

### What a week buys, in API terms

These figures are my own arithmetic on the fitted model, not a separate measurement.

How they are computed:

- Take every token in the training accounts' usable seven-day bins.
- Price each token twice:
  - in quota, with the cost model above, times its entrypoint multiplier;
  - in dollars, at API list price.
- Divide: list-price dollars per 100% of a premium seat's weekly quota.
- For the range, run the sum twice more: once with every cost-model coefficient at the low
  end of its interval, once with every one at the high end.
- Convert to other plans by dividing by the plan ratio.

The range is a deliberately wide bound on the cost-model uncertainty. It is not a confidence
interval, and it leaves out the entrypoint multiplier's own interval.

The figures depend on the traffic mix: mostly cache reads, with Opus, Fable and Sonnet in the
proportions this workload happened to use. Columns the model does not fit (input, Haiku,
Fable 1-hour writes) are left out of both sums. The Pro and Max columns also depend on the
weekly assumption above.

| traffic | Team premium seat (measured) | Max (÷ 1.25) | Pro (÷ 6.25) |
|---|---|---|---|
| custom label, all models | $925 [821, 1,051] | $740 [657, 841] | $148 [131, 168] |
| custom label, Opus only | $1,219 [1,115, 1,341] | $975 [892, 1,073] | $195 [178, 215] |
| custom label, Sonnet only | $1,041 [778, 1,552] | $833 [622, 1,242] | $167 [124, 248] |
| custom label, Fable only | $565 [527, 603] | $452 [422, 482] | $90 [84, 96] |
| unlabelled headless (`sdk-cli`), all models | $742 [679, 813] | $594 [543, 650] | $119 [109, 130] |
| interactive (`cli`), all models | $1,253 [1,113, 1,435] | $1,002 [890, 1,148] | $200 [178, 230] |

All figures are API list-price dollars of tokens per 100% of the weekly quota. For a Team
standard seat, divide the premium column by 5: for example $185 [164, 210] for the first
row.

Each row is a different traffic mix, not just a different multiplier:

- The `sdk-cli` row is earlier traffic with more Fable, so it is not simply the first row ÷
  1.25.
- The interactive row is mostly Opus with 1-hour cache writes, which is why it buys the most.

The script is `charts/value_per_quota.py` beside this post.

### The five-hour meter

- **Fable** is 3.1–3.9× Opus there too.
- **Sonnet**'s five-hour ratios are scattered and support no simple statement:
  - 5-min cache write 0.89× [0.70, 1.27];
  - 1-hour cache write 1.00× [0.74, 1.49];
  - cache read 0.81× [0.64, 0.92];
  - output 0.28× [0.00, 0.49] (block bootstrap).
- **Noise.** The five-hour fit is much noisier: rmse about 0.31 points, against 0.04 for
  seven-day.

I put more weight on the weekly meter because, for my workload, it is the one that matters.
That is a fact about this workload, not a general one: several headless users in #97074
report hitting the five-hour limit first.

### Cross-validation

In-sample r² always favors more parameters, so each fit is scored by leave-one-block-out
cross-validation. Each (account, UTC day) block of training bins is left out in turn and
predicted from a fit on the rest (27 blocks seven-day). Blocks are used rather than single
bins because neighboring bins are correlated. The held-out Account E is predicted from the
fit on all training bins, scaled by its tier.

Seven-day:

| fit | params | r² | rmse (points) | CV rmse | CV r² | Account E observed / predicted |
|---|---|---|---|---|---|---|
| proportional | 1 | 0.9373 | 0.320 | 0.324 | 0.9356 | 104.3 / 135.0 |
| per-model | 3 | 0.9884 | 0.137 | 0.165 | 0.9833 | 104.3 / 103.4 |
| single-regime | 11 | 0.9896 | 0.130 | 0.181 | 0.9800 | 104.3 / 106.2 |
| **group multiplier** | 13 | 0.9990 | 0.041 | 0.0465 | 0.9987 | 104.3 / 102.8 |
| group × category | 19 | 0.9991 | 0.039 | **0.0448** | 0.9988 | 104.3 / 102.4 |
| full split | 30 | 0.9991 | 0.039 | 0.0536 | 0.9982 | 104.3 / 101.7 |

- **A second regime is needed.** Any group fit cuts the CV error by about 4×, and the group
  multiplier beats the single-regime fit in 26 of 27 blocks.
  - This shows that the data has two regimes. It does not show that the entrypoint is what
    divides them: in this data a time step fits as well.
  - The CV leaves out one account-day at a time, while the other accounts' same-day blocks
    stay in training. So it can't detect a day-level shock either.
- **Quota is not list price.** The proportional fit misses Account E by 30 points out of
  104.
- **The full split is over-parameterized.** It has the best in-sample r², but its CV is the
  worst of the group fits, and several of its interactive-traffic columns rest on two or
  three bins.
- **Group × category edges out the group multiplier, marginally.** The paired CV difference
  is −0.075 [−0.155, −0.009] in summed squared error. The edge comes from the interactive
  group before the cutover, which I attribute to the cache-write issue below rather than to
  a real category effect.
- **No evidence against a uniform discount across categories, and little power to find
  one.** Per category, `sdk-cli` tokens cost this much relative to custom-label tokens
  (block bootstrap):

  | category | `sdk-cli` / custom label |
  |---|---|
  | 5-min cache write | 1.32× [1.20, 1.41] |
  | 1-hour cache write | 1.50× [0.93, 2.24] |
  | cache read | 1.26× [1.15, 1.66] |
  | output | 1.16× [1.00, 1.33] |

  Each interval contains the uniform 1.25×, but the 1-hour interval is too wide to reject
  much.

I use the group multiplier for the cost model: 13 parameters, within 4% of the best CV, and
a simpler story.

**The held-out account.** On the five-hour meter the group multiplier fit predicts Account E
within 12 points of 940, against 76 points for the single-regime fit. That is the
informative comparison. On the seven-day meter, every fit except the proportional one lands
within 2 points of 104. That doesn't discriminate between the fits, or test the one-fifth
tier ratio to better than a few percent.

### Intervals and their caveats

- **Two bootstraps.** The bin bootstrap resamples bins. The block bootstrap resamples whole
  (account, UTC day) blocks. Neighbouring bins are correlated, so the bin bootstrap is
  optimistic and the block bootstrap is the more honest one.
  - Block intervals are used for the headline model ratios, the entrypoint multipliers and
    the per-category multipliers.
  - The cost-model rates and the chart use the bin bootstrap.
- **They cover sampling only.** Only about six (account, day) blocks carry most custom-label
  tokens, so even the block bootstrap probably under-covers. Neither bootstrap covers
  systematic error: time, mis-specification, or the unexplained host effect described below.
- **Many fits.** All intervals are 90% (5th–95th percentile), and I ran many fits. Expect
  roughly one in ten intervals to miss.
- **Skew.** The block bootstrap of the entrypoint multiplier is left-skewed. On the seven-day
  meter, every leave-one-block-out estimate of the custom-label multiplier is between 0.796
  and 0.799.

### What the data doesn't identify

- **Haiku.** It is too cheap to reach the 0.5% cost cutoff. A fit with no cutoff puts every
  Haiku 5.5 column at zero except output, and the output interval reaches zero too. Haiku's
  quota cost is unknown.
- **Uncached input tokens.** They are about 0.01% of cost, so they are not fitted.
- **Below the cutoff.** Fable 1-hour cache writes (0.12% of cost) and an older Sonnet model.
- **The Fable-only weekly limit**, as above.
- **Unfitted columns count as zero** in the cost model. On Account E they are 0.02% of
  list-price cost.

## The entrypoint change, in detail

### How it was noticed: r² fell

I re-ran the single-regime fit on the same records, cut off at successive times:

| data until | training bins | r² | rmse |
|---|---|---|---|
| 2026-12-06T00:00Z | 333 | 0.9988 | 0.044 |
| 2026-12-06T12:00Z | 372 | 0.9988 | 0.044 |
| 2026-12-07T00:00Z | 417 | 0.9967 | 0.073 |
| 2026-12-07T12:00Z | 461 | 0.9919 | 0.114 |
| all (2026-12-07T23:18Z) | 503 | 0.9896 | 0.130 |
| all, plus one multiplier on custom-label tokens | 503 | **0.9990** | 0.041 |

One extra parameter takes the sum of squared residuals from 8.52 to 0.86. Before the change,
the fit's residuals summed positive on every training account. After it, they all summed
negative. That is the signature of one set of coefficients straddling two regimes.

The same holds if the multiplier is put instead on every token in bins after the change,
whatever its label: 0.803 on the seven-day meter, 0.512 on the five-hour meter. Over this
data, label and time are interchangeable except through the small amount of traffic whose
label didn't change.

![Account D: cumulative observed vs predicted seven-day quota rise](images/cumulative-account-D.png)

*Account D, the heaviest user. The top panel shows cumulative seven-day rise over usable
bins, observed and under each fit; the bottom panel shows the cumulative residual.*

- *Green line: the account's first custom-label call. Before it, the single-regime fit runs
  below the observations.*
- *The single-regime residual keeps rising for about ten hours after the green line, while
  the account still ran `sdk-cli` and interactive traffic. It falls once custom-labelled
  traffic dominates, from about 12-07 00Z.*
- *The group-multiplier fit stays flat throughout.*
- *The r² values in the legend are for the fits over all four training accounts, not
  Account D alone.*
- *The long flat stretch on 12-03 and 12-04 is time the account spent at its cap, when
  readings are left out. The cumulative rise passes 100 because it spans a weekly reset and
  a free reset.*

### Timeline

- **2026-12-06T14:15Z**: the first call labelled `ccc`, after ccc 0.8.0 started setting
  `CLAUDE_CODE_ENTRYPOINT=ccc` and `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1` on headless runs.
- **14:43Z**: brenn on host 1 switches to its own label, `brenn`, one minute after its last
  `sdk-cli` call. It sets the same two variables.
- Interactive sessions keep the `cli` label throughout.
- Each training account's first custom-label call falls between 2026-12-06T14:15Z and
  2026-12-07T07:33Z.
- From 2026-12-07T00Z on, about 90–97% of training list-price spend per 12 hours is
  custom-labelled. Before 2026-12-06, about 79–99% was `sdk-cli`.

### Before/after prediction

A fit on the 381 bins that end before the change predicted 107.4 points of seven-day rise
for the 118 bins after it. Observed was 87.6: **0.816× of the prediction**. Per account the
ratio is 0.807–0.829, and 114 of 118 bins came in below prediction. On the five-hour meter
the ratio is 0.529×, with every bin below.

As a calibration, I ran the same exercise at two earlier points, with equal-length holdouts
entirely before the change. Observed came in at 1.002× and 0.994× of predicted.

The held-out standard seat came in at 0.854× after the change, against 1.006× before. That
is a smaller drop than the training accounts'. But 88% of its post-change spend went through
brenn, and it rests on 29 bins.

By six-hour block, observed/predicted tracks the share of custom-label spend. It is roughly
1 − 0.2 × share on the seven-day meter and 1 − 0.5 × share on the five-hour meter, and flat
once custom labels dominate.

### Does it follow the label or the clock?

**Concurrent control.** Interactive `cli` traffic ran on both sides of the change and kept
its label. In a joint fit, its post/pre cost ratio is:

- **seven-day: 0.991 [0.867, 1.137]**;
- **five-hour: 0.896 [0.735, 0.958]**, about a 10% drop.

The custom-labelled traffic dropped 20% (seven-day) and 50% (five-hour). So the control
argues for the label. But it is thin:

- after the change it is about $68 of list-price traffic;
- on the seven-day meter its interval's lower end, 0.867, is not far above the 0.80 it has
  to exclude;
- its model mix changed between the two periods, on both meters: after the change it had no
  Fable and 24% Sonnet.

**Placebo splits.** I put the same multiplier on tokens after an arbitrary time, using only
bins from before the real change:

| split at | tokens after | seven-day | five-hour |
|---|---|---|---|
| 2026-12-02T12Z | 83% | 0.992 [0.980, 1.004] | 0.990 [0.980, 1.000] |
| 2026-12-04T00Z | 38% | 0.998 [0.992, 1.002] | 0.996 [0.986, 1.004] |
| 2026-12-05T00Z | 27% | 1.000 [0.990, 1.006] | 0.996 [0.982, 1.000] |
| 2026-12-05T23:10Z (previous ccc release) | 8% | 0.996 [0.988, 1.014] | 1.020 [1.004, 1.034] |

Nothing comes near 0.8 or 0.5.

**Other confounders checked.**

- **Host move.** Headless work moved from host 2 to host 3 at about the same time. A host-3
  multiplier on pre-change bins is 0.995 [0.987, 1.003].
- **Claude Code version.** 2.1.337 was in use on both sides of the change. 2.1.339 arrived
  later and did not move the ratio.
- **Account.** Each account's post-change multiplier is 0.80–0.81.
- **Model.** Opus 0.803 and Fable 0.792. Sonnet, 10% of post-change tokens, is 0.904
  [0.790, 1.013] on the seven-day meter, an interval that includes 1. On the five-hour
  meter it is 0.616 [0.497, 0.681]. So whether Sonnet shares the discount is unclear, and
  the uniform-multiplier assumption is least certain for Sonnet.
- **Hour of day.** A multiplier on bins starting 13–23Z is 1.000.

The data cannot exclude a server-side change that, from that hour on, applied only to
non-interactive traffic. More days of the same traffic won't settle that. The terminal-title
variable that arrived with the label is discussed under limitations.

### Is the custom label now cheaper than interactive use?

After the change, headless runs with a custom label still send requests that Claude Code
marks as SDK queries, unlike interactive sessions. Is that still costing anything? Compared
with concurrent interactive `cli` traffic, custom-label tokens cost:

- **seven-day: 0.86× [0.80, 0.94]**, cheaper than interactive;
- **five-hour: 1.04× [0.995, 1.18]**, about the same. A remaining penalty above about 18%
  is ruled out; one of 5–15% isn't.

Before the change, interactive `cli` tokens cost 0.55× [0.515, 0.631] as much as `sdk-cli`
on the five-hour meter, so `sdk-cli` was the expensive label there. That matches the roughly
1.8× reported in #97074. On the seven-day meter the figure is 0.95× [0.76, 1.07], which
can't tell `sdk-cli` and `cli` apart.

That makes the weekly picture less tidy than "`sdk-cli` carries a surcharge":

- before the change, `cli` ≈ `sdk-cli` on the weekly meter, within a wide interval;
- after it, the custom label is cheaper than both, at 0.80× `sdk-cli` and 0.86× `cli`.

If the weekly meter simply surcharged `sdk-cli`, custom-label and interactive tokens should
cost about the same. Possible reasons they don't:

- the two kinds of traffic write different caches: interactive traffic writes almost only
  1-hour cache, headless traffic mostly 5-minute cache;
- interactive sessions make requests that may not reach the usage logs (title
  generation, a quota check, a side query), which would make interactive work
  look more expensive per logged token than it is;
- the interactive control is small.

None of these is tested. Together with the thread's mixed weekly results, the 20% weekly
effect is the least corroborated of my entrypoint numbers: one passive before/after
measurement.

**An unexplained host effect.** Before the change, `sdk-cli` tokens from host 1 cost 1.29×
[1.18, 1.40] as much seven-day quota as those from host 2. They are 4% of tokens, and I
didn't investigate.

## 1-hour vs 5-minute cache writes

At list price, a 1-hour cache write costs 2× input and a 5-minute write 1.25×: a ratio of
1.6. On the seven-day meter, Opus 1-hour writes cost about the same as 5-minute writes:

| fit form | Opus 1h / 5m |
|---|---|
| group multiplier | 0.99 (block interval [0.91, 1.06]) |
| group × category | 1.04 for `sdk-cli` tokens, 0.92 for custom-label tokens |
| full split, `sdk-cli`'s own columns | 1.07 [0.97, 1.16] |
| single-regime fit on pre-change, `sdk-cli`-only bins | 1.03 |

None of the 200 block resamples of the group multiplier fit reaches 1.6. I also forced the
ratio to fixed values and refitted. CV error is lowest at 1.0, and 17% higher at 1.6.

The older single-regime model put the ratio at 1.53×. That was an artefact of blending the
two regimes over time. 1-hour writes were mostly before the change, and the fit mimicked the
later drop in cost by raising the 1-hour rate.

How far this goes:

- For `sdk-cli` work it is well supported.
- For custom-label work, confidence is moderate. That traffic wrote few 1-hour tokens, so its
  rate rests mostly on the assumption that the label discount is uniform across categories.
  The per-category fit gives 0.92, consistent with that, but can't confirm it tightly.
- On the five-hour meter the ratio is about 1.2 [1.06, 1.35].

Neither meter follows list price. If you tune cache TTLs against the weekly limit, a ratio
near 1 is the better assumption.

## Limitations

- **One user, one workload, about a week.** These are agentic coding workloads, cache-read
  heavy (about 95% of tokens), on four Team premium seats plus one standard seat. Other
  mixes and plans may differ, and Anthropic can change the metering at any time.
- **Before/after design for the entrypoint result.** Label and time are collinear, the
  control traffic is small, and there are only about 1.5 days of post-change data.
- **Systematic error larger than the intervals.** The unexplained 1.29× host effect shows
  this model can carry structure of the headline's size that it does not explain.
- **A second variable changed at the same time (a long shot).** Every custom-labelled call
  also carried `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1`, so the data cannot separate the two
  variables. The title variable is an unlikely explanation:
  - unlabelled `sdk-cli` runs never made a session-title request;
  - the request appeared only once a custom label was set, and the variable removes it
    again;
  - so the variable saves no tokens compared with the old `sdk-cli` runs.

  It could matter only if it changed how the remaining requests are metered.
- **Interactive sessions untested.** I didn't change their label, so nothing here says
  whether a custom label would help them.
- **Unlogged consumption.**
  - Usage the session logs don't hold, such as claude.ai or another machine, would show up
    as unexplained rise. Bins with rise and no logged tokens total 0.2 points on the training
    accounts and 0.4 on the held-out one, on the seven-day meter, so it is small here.
  - Transcripts also undercount some billed requests. A commenter on #97074 reports that a
    response stopped by Opus's safety classifier is retried, and the stopped request is
    billed without a `message.usage` record in the transcript. My token counts come from
    transcripts, so any such requests are missing. If their rate differs by label, the
    comparison shifts.
- **Multiple comparisons.** Many fits and many 90% intervals.
- **The meters themselves.** Readings are 0.1-point precise and polled every eight minutes.
  At-cap periods and resets are left out, which removes many hours for the heaviest account.

## What would settle the open questions

- **Label or clock.** A short A/B on one otherwise idle account: identical headless jobs
  alternating between the label unset (`sdk-cli`) and a custom label, each arm a few hours
  long.
  - A third arm, the custom label without the title variable, would also close off the long
    shot above.
  - By an estimate from these intervals, about half a day of such traffic should be enough
    to separate the arms. That estimate comes from four heavy accounts, so one account may
    need longer.
- **Interactive sessions.** The same A/B with interactive sessions, custom label against
  `cli`.
- **Custom label vs interactive on the five-hour meter.** More concurrent interactive and
  headless traffic, or an A/B of `-p` against interactive on the same task. The interval
  narrows roughly with the square root of the interactive volume.
- **A stricter time test.** Cross-validation that leaves out a whole UTC day across all
  accounts.
- **Haiku and the poorly determined Sonnet cells.** Enough traffic to clear the cost cutoff.

The scripts (`quota_readings.py`, `usage_collect.py`, `quota_dataset.py`, `quota_fit.py`) are
in [ccc-agentgen](https://github.com/rnortman/ccc-agentgen)'s `scripts/`. To run them on your
own data you need two things:

- per-call usage records, from Claude Code session logs;
- a log of quota readings, such as the one
  [claude-usage-mqtt](https://github.com/rnortman/claude-usage-mqtt) keeps.
