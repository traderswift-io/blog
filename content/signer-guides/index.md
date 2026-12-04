---
title: How do I run, test and trade with Signer?
description: Twelve how-tos for people interested in Signer, each with steps and prompts for your own agent. Some are planned, and say so.
kind: guide
order: 1
---

Signer lets a trading agent place orders without ever holding the key to the account.

The key is cut into pieces, and each piece sits on a different machine.

To sign an order, most of those machines must agree. Before they do, each one checks the order against limits the owner writes down.

Those limits are called a policy. We explain each of these words as we go.

Signer is open source. You can launch your own Signer chain, on its own, without connecting to us.

::: notice
**Signer has run on Hyperliquid for TraderSwift's own test account only. It has been paused since Sat 21 Nov and resumes after the rotation.**

Signer refuses to sign without a valid policy.

These are our target dates. If a date slips, this box changes the same day, with the new date and the reason.

- **Rotation of the signers**, with Policy v2: a new set of signer machines is built and synced. Before they are sealed, each one runs the whole signing path with a throwaway key. The last code round was due Fri 4 Dec, then it waits on one signing session. No date set: the earliest is the weekend of 5 and 6 Dec.
- **Aster**: proof run Sat 21 Nov 2026 through Signer on a test account (orders filled, closed and cancelled; one order over the cap refused). Not yet live: it waits on the new signer set and a standing policy.
- **Base (Avantis)**: built on a branch and passing its own checks, but not yet added to a release. It then waits on confirming the venue's minimum order size and on funding a test account. No date.
- **Your own Hyperliquid account**: after the signer rotation, no date set. You sign the setup in your own wallet, and we never see or hold your keys.

Your own account waits on three things:

- the rotation;
- a live test on a second account;
- our decision on the security audit.

From the rotation, which has no date set yet, your trading account address and your orders never appear on `signer-1` in readable form. The chain shows your policy and all its limits, your owner wallet and agent addresses, and when each request was signed or refused. We recommend a fresh owner wallet for each trading account.

Our own test account is public by choice.

Follow the planned venues on [GitHub](https://github.com/traderswift-io/signer/issues?q=is%3Aissue+label%3Avenue).
:::

These pages show you how to use it. You can run a validator, run your own chain, and learn every part of it today.

Every page has steps you can follow and a prompt you can give your own AI agent.

Pages marked **Planned** describe work that isn't finished yet. Each says what exists today, what we plan, and the milestones.

When the work is done, the page is updated.
