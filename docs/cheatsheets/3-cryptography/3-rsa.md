---
layout: default
title: rsa
parent: cryptography
grand_parent: cheatsheets
permalink: /docs/cryptography/rsa
nav_order: 3
---

# RSA Encryption Explained
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Introduction

RSA is a public-key (asymmetric) algorithm. Imagine handing out open padlocks: anyone can put a message in a box and snap one shut, but only you hold the key that opens it.

| Analogy | RSA term    | Who has it    |
|:--------|:------------|:--------------|
| Padlock | Public key  | Everyone      |
| Key     | Private key | Only you      |

Encrypting is easy for anyone. Decrypting is easy only if you know a secret number.

---

## Mathematical foundations

### Clock (modular) arithmetic

On a 12-hour clock, 10 o'clock plus 5 hours is 3 o'clock: numbers wrap around.

```text
15 mod 12 = 3     (the remainder of 15 divided by 12)
```

RSA does all its work on a "clock" with `n` positions, where `n` is huge.

### Multiplying is easy, factoring is hard

* **Easy:** `61 × 53 = 3233`
* **Hard:** which two primes multiply to make `3233`?

Small numbers can be factored by trial. For primes hundreds of digits long, no known classical method finds them in reasonable time. RSA's security depends on this one-way street.

### Euler's theorem

For two different primes `p` and `q`:

```text
n    = p × q
φ(n) = (p − 1) × (q − 1)

m^(k·φ(n) + 1) mod n = m
```

So if two exponents satisfy `e × d = k·φ(n) + 1`:

* raising `m` to `e` scrambles it
* raising the result to `d` unscrambles it, because `(m^e)^d = m^(e·d)`, which returns `m`

Finding `d` requires `φ(n)`, which requires `p` and `q`, which requires factoring `n`.

> **Note:** Euler's theorem itself assumes `m` and `n` share no factors. Because `n` is a product of two different primes, the RSA identity still holds for every `m` from `0` to `n − 1`.

---

## The algorithm

### Key generation

1. Pick two different primes, `p` and `q`.
2. Compute `n = p × q`, the size of the clock.
3. Compute `φ(n) = (p − 1) × (q − 1)`.
4. Pick `e`, a number that shares no factors with `φ(n)`.
5. Find `d` such that `(e × d) mod φ(n) = 1`.
6. Publish `(e, n)`. Keep `d` secret, along with `p`, `q` and `φ(n)` (or discard those three).

### Operations

| Operation | Formula          | Key used |
|:----------|:-----------------|:---------|
| Encrypt   | `c = m^e mod n`  | Public   |
| Decrypt   | `m = c^d mod n`  | Private  |
| Sign      | `s = m^d mod n`  | Private  |
| Verify    | `m = s^e mod n`  | Public   |

The message must be a number smaller than `n`. Real data is first turned into numbers, for example `A=1, B=2`, or the bytes of a file.

---

## Worked example

### Key generation

| Step | Calculation                                   |
|:-----|:----------------------------------------------|
| 1    | `p = 3`, `q = 11`                             |
| 2    | `n = 3 × 11 = 33`                             |
| 3    | `φ(n) = (3 − 1) × (11 − 1) = 20`              |
| 4    | `e = 3` (shares no factors with 20)           |
| 5    | `d = 7`, because `3 × 7 = 21` and `21 mod 20 = 1` |

**Public key:** `(e=3, n=33)`. **Private key:** `d=7`.

```text
   p = 3 (secret)          q = 11 (secret)
          \                   /
           v                 v
        n = 33,  φ(n) = 20
                  |
                  v
          e = 3,  d = 7
          /              \
         v                v
 Public key (3, 33)   Private key 7
 give to everyone     keep secret
```

### Direction 1: secrecy (public key first)

Anyone can lock a message with your public key, but only you can unlock it, like a mailbox slot.

```text
m = 4 --[ lock: public e=3 ]--> c = 31 --[ unlock: private d=7 ]--> 4
```

**Encrypt** `m = 4`:

```text
c = 4³ mod 33 = 64 mod 33 = 31
```

**Decrypt** `c = 31`. Compute `31⁷ mod 33`, reducing after every multiplication so the numbers stay small:

| Step                   | Calculation                              | mod 33 |
|:-----------------------|:-----------------------------------------|:-------|
| `31²`                  | `961`                                    | **4**  |
| `31⁴`                  | `4 × 4 = 16`                             | **16** |
| `31⁷ = 31⁴ · 31² · 31` | `16 × 4 = 64 → 31`, then `31 × 31 = 961` | **4**  |

The result is `4`, the original message.

### Direction 2: authenticity (private key first)

The goal is not secrecy: the message is sent in the open. You "lock" it with your private key, and anyone can "unlock" it with your public key. If the original message comes back, it came from you. It works like a wax seal: everyone recognizes it, only you own the stamp.

```text
m = 5 --[ sign: private d=7 ]--> s = 14 --[ verify: public e=3 ]--> 5
```

**Sign** `m = 5`:

| Step                | Calculation                          | mod 33 |
|:--------------------|:-------------------------------------|:-------|
| `5²`                | `25`                                 | **25** |
| `5⁴`                | `25 × 25 = 625`                      | **31** |
| `5⁷ = 5⁴ · 5² · 5`  | `31 × 25 = 775 → 16`, then `16 × 5 = 80` | **14** |

**Verify** signature `14`:

```text
14³ mod 33 = 2744 mod 33 = 2744 − 2739 = 5     matches the message
```

### Why both directions work

`e × d = 3 × 7 = 21`, one more than `φ(n) = 20`. Raising to 3 and then 7 is the same as raising to 21, which on the 33-clock lands back where you started, in either order.

---

## The 33-position clock

Positions run from `0` to `32`. Each multiplication can carry the hand around the dial many times: `31 × 31 = 961` is 29 full laps plus `4`, and only the leftover counts.

```text
                  32   0   1
              30              3
           28                    5
         26                        7
        24            n=33          9
         22                       11
           20                   13
              18             15
                     17 16
```

```text
position 4 --[ ^3 ]--> position 31 --[ ^7 ]--> position 4
```

### Full lookup table

`c = m³ mod 33`. Read `m → c` to lock; applying `c⁷ mod 33` returns `m`.

| m | c | m | c | m | c |
|:--|:--|:--|:--|:--|:--|
| 0 | 0 | 11 | 11 | 22 | 22 |
| 1 | 1 | 12 | 12 | 23 | 23 |
| 2 | 8 | 13 | 19 | 24 | 30 |
| 3 | 27 | 14 | 5 | 25 | 16 |
| 4 | 31 | 15 | 9 | 26 | 20 |
| 5 | 26 | 16 | 4 | 27 | 15 |
| 6 | 18 | 17 | 29 | 28 | 7 |
| 7 | 13 | 18 | 24 | 29 | 2 |
| 8 | 17 | 19 | 28 | 30 | 6 |
| 9 | 3 | 20 | 14 | 31 | 25 |
| 10 | 10 | 21 | 21 | 32 | 32 |

> **Warning:** `0, 1, 10, 11, 12, 21, 22, 23, 32` lock to themselves. This is an artifact of tiny numbers and unpadded ("textbook") RSA.

---

## Second example: p = 3, q = 5

```text
n    = 15
φ(n) = 2 × 4 = 8
e    = 3
d    = 3        because 3 × 3 = 9 and 9 mod 8 = 1
```

Public key `(3, 15)`, private key `3`. Check with `m = 2`: `2³ = 8`, then `8³ = 512` and `512 mod 15 = 2`.

The math works but nothing is secret: **the private exponent equals the public one**. Changing `e` does not help:

| e | d | Check            |
|:--|:--|:-----------------|
| 3 | 3 | `9 mod 8 = 1`    |
| 5 | 5 | `25 mod 8 = 1`   |
| 7 | 7 | `49 mod 8 = 1`   |

Every odd number squared leaves remainder 1 when divided by 8, so each key is its own inverse.

For distinct keys, use `p = 5`, `q = 11`: `n = 55`, `φ(n) = 40`, `e = 3`, `d = 27` (`3 × 27 = 81`, `81 mod 40 = 1`).

---

## Security

An attacker knows `e` and `n`. To get `d` they need `φ(n)`, which means factoring `n`. Factoring `33` is trivial. A real `n` is at least 2048 bits (about 617 digits), beyond the reach of any known existing computer. A large enough quantum computer running Shor's algorithm would break it.

### Textbook RSA is not safe in practice

* Use random padding: **OAEP** for encryption, **PSS** for signatures.
* Sign a hash of the message, not the message itself.
* RSA is mainly used to exchange a key for faster symmetric encryption, or to sign.
* Use a vetted library or tool such as [GPG](gpg) or OpenSSL; do not implement it yourself.

---

## Summary

RSA locks a number by raising it to a public power on a giant clock. Only someone who knows the clock's secret prime factors can work out the power that undoes it.
