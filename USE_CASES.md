# manas-cyber: use cases

Each one is a decision a person or a system has to make about a piece of text. The model returns a
probability for each option; you pick the cutoff. Every one is for a human to review, not to act
on alone.

## 1. Alert triage (the main one)

**Who:** small MSSPs and MGAs with a queue of alerts and a few analysts.
**Decision:** is this alert a real attack, or a false alarm?
**How it helps:** rank the queue so likely-real alerts are read first; set a cutoff for what can wait.
**Needs:** alert text as your analyst sees it (rule, source, key fields), with names and addresses
replaced if shared; 300 to 500 closed alerts with verdicts to tune your cutoff.
**Known limit:** on 185 public alert lines it caught 76% of attacks at 84% normal alerts passed, and a rule-name lookup beat it.
Measure on your own alerts first.

## 2. Phishing email triage

**Who:** the same teams, handling reported phishing from customers.
**Decision:** is this message spam or phishing, or legitimate?
**How it helps:** sort reported mail so the likely-malicious messages are handled first.
**Known limit:** tested on public email sets and on a sample of recent real phishing (recall about 97%), but with no legitimate mail in the recent sample, so we don't have a false-alarm rate on current mail. Business-email-compromise style messages are lightly tested.

## 3. Prompt-injection and jailbreak screening

**Who:** teams putting an LLM in front of customer or analyst workflows.
**Decision:** is this input trying to override the assistant's instructions, or is it a jailbreak attempt?
**How it helps:** check inputs before they reach the model, with a probability to set a block or review threshold.
**Known limit:** 92.6% on two held-out injection sets. New attack styles will lower that.

## 4. Vulnerability severity

**Who:** teams that read vulnerability descriptions and need a first-pass rating.
**Decision:** LOW, MEDIUM, HIGH or CRITICAL for a described vulnerability.
**How it helps:** a first pass to sort advisories before someone reads them.
**Known limit:** the weakest area, around 60% on a CVSS-severity test. Treat it as a hint, not a rating.

## 5. Scam and suspicious-URL screening

**Who:** anyone screening messages or links reported by users.
**Decision:** scam, spam or safe for a text message; phishing or legitimate for a URL.
**How it helps:** a quick first screen with a probability.
**Known limit:** short messages and URLs carry little context; use it to prioritise, not to decide.

## Not for

Blocking traffic, quarantining mail or closing tickets without a person reviewing; judging alerts
from a source you haven't measured; anything where one miss is unacceptable.

## Starting

Send your closed alerts for the free two-week test described in the README, or run the model
yourself and tune the cutoff on your own data.
