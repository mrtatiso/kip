# .kip

**KIP is a set of rules, not an app.** It says how to write down your digital life in plain text cards: your emails, the accounts you opened with them, your documents and your people, and how it all hangs together.

> **Without encryption there is no `.kip`.** The cards as open text are only a draft, and it isn't safe to keep them like that. A `.kip` exists once a program has sealed them. This repository doesn't encrypt anything and doesn't offer anything to do it with: whoever makes a program chooses a known encryption, and answers for it.

```
BEGIN:DATUM
FN:Personal
TYPE:email
VALUE:luz@example.com
VERIFIED-BY:My phone
END:DATUM

BEGIN:ACCOUNT
FN:Bank
BASE:Personal
MFA:app,sms
ACCESS:KeePass / Personal / My Bank
END:ACCOUNT
```

With that, a program can tell what would be in trouble if you lost an email, or which of your data could be out if a company has a leak.

It never holds passwords. A `.kip` is the map, and your password manager has the keys.

## What is here

| | |
|---|---|
| [SPEC.md](SPEC.md) | the rules. This is the project |
| [demo.html](demo.html) | a page to see how the cards connect, with invented data only |
| `examples/` | cards to check a program against, all invented. `cases.json` says what has to happen with each one |
| [SECURITY.md](SECURITY.md) | why a map like this is sensitive, and what to ask of a program that seals it |

This is a **draft**, and it can still change.

## See it

Download [demo.html](demo.html) and open it in a browser. There is nothing to install, and it works without internet.

It looks like the folders of a file manager. Pick something, or right-click it, and add what can hang from it: from a phone, a contact who has the number or an email it recovers; from an account, the document it knows or the person who shares it. The cards are written next to it as the tree grows. "What if I lose it?" marks everything that depends on it.

**It doesn't take real data.** There is nowhere to type and no file to open: every name, email and number is invented. It doesn't encrypt, save or send anything.

## Make your own program

1. Read [SPEC.md](SPEC.md).
2. Choose how to seal the cards. Section 2 says what the encryption has to do.
3. Check it against `examples/`. If an example and the text disagree, the text wins, and that is a bug worth reporting.

## License

MIT, in [LICENSE](LICENSE).
