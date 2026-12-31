# Security

**This repository doesn't protect anything.** It has rules, invented examples and a demo page. There is no encryption in it, so there is none to trust or to review here.

## Why the cards are sensitive

They hold no passwords, but together they say which email opens your bank, which phone recovers that email, what documents you have and who knows what about you. For somebody who wants to get into your accounts, that is the plan already made.

So the cards are never kept as open text: not on the disk, not in the cloud, not in a message.

## What to ask of a program that seals them

- **Known encryption,** from known libraries, and better if it is a format that others have reviewed. Nothing invented.
- **It says what it uses,** so that you can open your file without that program.
- **It leaves no open copies:** no drafts, temporary files or logs with your cards.
- **It says what happens if you lose the words or the key.**

The rules are in [SPEC.md](SPEC.md), sections 2 and 8. That a program follows them says nothing about how well it is made. Ask who has reviewed it.

## What no encryption covers

- **An open file.** Malware on your computer sees what you see.
- **What you copy.** The clipboard belongs to your system: other programs can read it, and it may keep a history or send it to your other devices.
- **Screenshots,** and a screen that you share.
- **Your text editor.** If you write the cards by hand, it can leave automatic copies, a history or a synced file.

## Before you share anything

Never put your real cards in a public repository, not even sealed: whoever copies the file can keep trying to open it forever. Everything in `examples/` and in `demo.html` is invented.

To report a problem, open an issue without real data in it.
