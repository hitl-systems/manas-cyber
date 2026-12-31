# manas-cyber

**Know which alerts need an analyst first.**

manas-cyber is an open-weight security decision model. It reads a piece of text, such as a
security alert or an email, along with a question, and returns the probability of each answer.
You choose the cutoff, so you decide how many misses and how many false alarms your team will accept.
It runs on a single GPU, inside your own environment.

Model: <https://huggingface.co/hitl-systems/manas-cyber> · Licence: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (free for research and evaluation; commercial use by agreement)

---

## The problem it's for

A small SOC gets more alerts than it can read. Most close as false alarms; a few are real, and
they wait behind the noise. The usual fixes each have a cost:

- **Read everything.** Doesn't scale with the team.
- **Severity filters and suppression rules.** Blunt. They hide the odd real attack or let noise through.
- **An LLM prompt per alert.** Slow and costly, and the answer is a verdict with no probability you can tune.
- **A closed vendor API.** Your alerts leave your environment.

## What manas-cyber does differently

1. **A probability for every alert, and a cutoff you own.** Move it toward catching more attacks or toward fewer false alarms, and see the trade-off before you commit.
2. **It stays where your data is.** Open weights, one 12B model, one GPU. Nothing is sent out.
3. **One pass per alert.** All questions on a piece of text are answered together, rather than one long model call per question.
4. **Tested on your alerts first.** See below.

## What we know, and what we don't

On 185 public alert lines (alert text only, no packet captures), at a 0.415 cutoff the model caught
76% of real attacks and passed 84% of normal alerts (79.5% accuracy). At the default 0.5 it caught
40% and passed 96%. The cutoff was picked on other alerts, not on these.

A plain rule-name lookup scores 92% on the same 185 lines, so public alert sets mostly reward
memorising rule names. That is why this number alone shouldn't persuade you, and why we'd rather
measure on your closed alerts. We haven't yet measured how much of a real false-alarm queue it
removes, or its speed on your alert format.

Beyond alerts, on text it was also trained to judge, it held up on held-out injection attempts
(92.6% accuracy against 83.5% for the model it started from), and its probabilities are better
calibrated (0.048 against 0.122 expected calibration error). General decision quality was
unchanged within noise.

## Try it on your alerts

If you run a small MSSP, or manage security monitoring for insureds, send us 300 to 500 alerts
your analysts have already closed, each with the verdict, with names and addresses replaced.
Within two weeks you get a one-page result: attacks caught and missed at three cutoffs, false
alarms removed, how your current filter compares, and a cutoff we'd recommend. It's free, under an
NDA, and your alerts are not used to train anything. If the answer is no, we'll say so.

Open an issue or write to **[contact]**.

## What you need to run it

- One GPU with 48 to 80 GB of memory for the 12B model.
- The `strands-decider` server, which serves `POST /v1/systemone`.
- Your alert text, and the exact question wording from the model card. The wording changes the probabilities, so re-tune the cutoff if you change it.

## Limits

- It is an assistant for a human analyst. Don't use it to block traffic or close tickets unattended; it will miss real attacks.
- It reads alert text only. It doesn't see packets, host context or your network's normal behaviour.
- English only. Text over 4,000 characters wasn't trained on.
- Vision was not re-tested after fine-tuning.
- Novel alert types are untested.

## More

[USE_CASES.md](USE_CASES.md): the jobs it's built for, who they suit, and what each needs.
