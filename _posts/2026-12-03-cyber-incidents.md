---
layout: article
title: Monitoring cyber incidents in Africa
subtitle: A new Corpus dataset
date: 2026-12-03
author: Bill Anderson
category: Datasets
summary: A plain record of cyber incidents that harmed the public, governments or businesses in African countries, built from public sources and updated nightly.
---

When a bank, a ministry, a utility or a company is breached, the people affected want to know simple things. What happened? Was my data taken? What is anyone doing about it? The answers are scattered across company statements, regulators' notices, court reports and the news. Our [new dataset](https://corpus.data-landscapers.io/datasets/cyber-incidents/) puts them in one table.

## What this is not

There are good technical services, built for the security industry, that track threat actors, monitor leak sites and investigate the dark web. We are not competing with them, and we do none of that work. If you defend a network, use them.

This dataset is for everyone else: policy makers, journalists, researchers and citizens. It asks which incidents did harm, and what officials did in response. Like the rest of Corpus, it is compiled from nightly sweeps of public sources.

## Method in brief

An incident needs to pass four tests:

- **It is a cyber incident:** unauthorised access or misuse, deliberate disruption, or an organisation's data being exposed, with or without an attacker.
- **The victim is in an African country** and a source identifies or describes it.
- **It is confirmed:** by the organisation, government, a regulator, police or a court, or by press reporting that shows its own evidence or rests on two independent outlets.
- **It did harm, or may have:** to personal data, services, operations, money, or government or business information.

An attacker's claim on its own is not enough. We also leave out attempts blocked before any harm, scams against individuals where no organisation was breached, campaigns with no identified victim, internet shutdowns and cable damage.

There is one row for each incident in each country, updated as news arrives. Every row links to its sources, and each claim is checked against them in a second pass. We search for an official response when a row is added, and again after 30 and 90 days. A row that later fails a check is retired with a reason, not silently deleted. The work is done by AI under published rules, and mistakes are possible.

## A first look

The first version holds 90 incidents in 27 countries, dated from January to November 2026. Personal data is involved, or may be, in 51 of them. For 51 we have found no official response at all.

[![Cyber incidents per month, January to November 2026, showing how many involve personal data](/assets/uploads/cyber-incidents-by-month-2026-12-03.png)](/assets/uploads/cyber-incidents-by-month-2026-12-03.png)

Read these numbers with care. The table shows what was disclosed and what we found. A country with more rows may simply disclose more, not suffer more. "None found" does not prove that officials did nothing. But silence is worth recording: people cannot protect themselves from a breach nobody tells them about.

## Help us improve it

This is a first version. You can search, filter and [download the table](https://corpus.data-landscapers.io/datasets/cyber-incidents/). If we have missed an incident or got one wrong, send us a public source and we will check it.
