# Changes

## Draft, 2026-12-30

The rules for the cards, with examples and a page to see how they connect.

- Fewer fields, and links that say more (section 4):
  - `BASE` is a list, can also be in a `DATUM`, and can point to an account. It takes the place of `LOGIN-WITH`.
  - `VERIFIED-BY` is also the second factor, and can point to an account or a person.
  - `ACCESS` can point to the password manager, so losing it counts.
  - A leak counts the email or phone the account was opened with, not only `HAS`.
  - "What if I lose it?" says why, and leaves out what is closed.
- Gone, to `NOTE`: `LOGIN`, `USED-ON`, `SINCE`, `RENEWS` (or `EXPIRES`), `PRICE`, `TODO`. Gone too: the `GROUP` card, `TYPE:photo` and half of the `STATUS` values. A program keeps them if it finds them, like anything it doesn't know.
- How to join the lines of a vCard 2.1 with `QUOTED-PRINTABLE` is written down (5.3).
- `cases.json` checks changes, reasons, leaks, what goes out in a `.vcf`, and what a program has to say about a text written by hand.
- A `.vcf` going out: the program says that the notes go too (5.3).
- Encryption is no longer part of the text. The first draft defined its own, `KIP/1`, and came with a program in Python. Now each program chooses a known encryption (section 2).
- "What if I lose it?" is defined step by step, so that every program gives the same answer (4.2).

Before version 1: two programs, each written only from the text, that read the examples, change them and save without losing anything.
