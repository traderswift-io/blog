---
title: How does Signer hold a key?
description: Where the key comes from, how it is split into pieces, and where those pieces sit.
order: 8
part: Security, which is more than the key
---

Signer lets an agent trade from a key it never holds.

This chapter shows where that key comes from, and where it sits.

## Where does the key come from?

There are two ways. Signer can take a key you already have, or it can make a new one for you.

## How is the key split?

Either way, the key ends up in pieces, called shares. Each share sits on a different machine, called a signer.

No single share can sign anything. A share on its own is useless to a thief.

## Does the whole key ever exist?

A key Signer makes never exists whole. It is made in pieces from the start, so nobody holds the whole key, not even us.

A key you bring existed whole once, before it was split. After that, it lives only as shares.

If you can, let Signer make a new key. Then there is no moment when the whole key sits on one machine.

## How many shares are there?

Today there are four shares, on four signers. Any three of them can sign together, and two are not enough.

So one signer can be down, or broken into, and your orders still get signed safely.

At launch on Sat 14 Nov 2026 there were three signers, and any two could sign.

On Tue 17 Nov 2026 we moved to four new signers on new machines, and they made a new key together. The old key was never moved, and trading did not stop.

The [rotation update](../trading-key-rotation/index.html) explains how.

## Is it running?

Signer signed live orders on Hyperliquid from Sat 14 Nov to Sat 21 Nov 2026, on our own account with real money. It is **Paused** until after the rotation.

For your own Hyperliquid account, it is **Built, not live**. It can join after the signer rotation, with no date set, and it waits on three things:

- the change of signers, on a new set of signer machines, built and synced, each running the whole signing path with a throwaway key before it is sealed, with the last code round due Fri 4 Dec and then one signing session, no date set (the earliest is the weekend of 5 and 6 Dec), which also brings account privacy for user accounts, as [chapter 11](11-what-can-other-people-see-on-the-chain.html) explains;
- a live test on a second account;
- a decision on a security audit.

Aster and Base, through Avantis, are **Built, not live**. Aster had a proof run on Sat 21 Nov 2026 and is not yet live; Base has no date yet.

Holding your own key shares, on a few cheap devices at home, is **Planned**. It has no date yet.

If you want to check how splitting a key works, our cryptography chapter on [which threshold really applies](../cryptography/08-shamir-which-threshold-really-applies.html) walks through it with worked code.

[The next chapter](09-how-does-an-order-get-signed-and-how-do-i-stop-it.html) shows how an order gets signed, and how you stop it.
