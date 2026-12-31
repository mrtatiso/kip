# The .kip format, version 1

KIP is a set of rules to write down your digital life: your emails and other data, the accounts you opened with them, and the people you know. They are plain text cards that point to each other.

**This text says how to write the cards, not how to encrypt them.** Written as they are, they are a draft, and it isn't safe to keep them that way. A `.kip` exists once a program has sealed them (section 2).

**Draft, 2026-12-30.** It can still change. Section 9 says how to check a program. MUST, SHOULD and MAY are used as in RFC 2119.

| | |
|---|---|
| The cards | sections 3 to 5: text, only visible once open |
| By hand | the same cards with names instead of UIDs, section 6 |
| A `.kip` | the cards, sealed with an encryption that isn't part of this text, section 2 |

## 1. Rules that come before the details

1. **It never holds passwords.** Not even encrypted. It says where you keep them (`ACCESS`).
2. **It holds only what gives an answer.** A field is here because it helps to say what happens if you lose something, who has your data or where the key is, or because a program has to read it. The rest is a `NOTE`.
3. **It is never kept without encryption.** The open text isn't a `.kip`.
4. **What a program doesn't understand, it keeps.** Opening and saving never loses somebody else's data.
5. **Open, it lives in memory.** On the disk there is only the sealed file (section 8).

## 2. Sealing it

To seal is to encrypt all the cards, together, so that nobody reads them without the key. This text doesn't define how, doesn't include a program that does it, and doesn't vouch for any. Whoever makes a program chooses, and answers for it.

What it chooses has to do this:

- It MUST encrypt everything: no card and no name stays outside.
- It MUST notice any change. A file altered in any place doesn't open.
- It MUST use known algorithms, from known libraries, and MUST NOT invent one. It SHOULD be a format that already exists and that others have reviewed.
- If it opens with words or a password, the key MUST be made with a function that is slow on purpose, like Argon2id or scrypt.

**The name.** A sealed file SHOULD say what opens it, after `.kip`: `luz.kip.age` is KIP cards inside a file of [age](https://age-encryption.org). A program that uses only `.kip` SHOULD say in its documentation how the file is sealed, so that nobody depends on it to open their own data. Text without encryption MUST NOT have `.kip` in its name.

**Between programs.** Two programs that follow this text understand the same cards. To open each other's files they also need the same encryption, and a file from one isn't wrong because the other can't open it.

## 3. The lines

Inside is UTF-8 text with the grammar of vCard 3.0 (RFC 2426), so contacts go in as they are.

```
BEGIN:ACCOUNT
UID:7f3a…
FN:Bank
END:ACCOUNT
```

- `NAME:value`, or `NAME;PARAM=x:value`. Names don't care about capitals. Lines end in CRLF; a reader MUST accept LF.
- **Escapes** in a value: `\\` is a backslash, `\n` a new line, `\,` a comma, `\;` a semicolon. A reader MUST also accept `\N` as a new line. In a field that isn't a list, a comma without a backslash is just a comma.
- **Lists** are separated by commas that aren't escaped. They are `CATEGORIES`, `BASE`, `HAS`, `X-KIP-HAS`, `VERIFIED-BY`, `SHARED-WITH` and `MFA`. Their order means nothing, spaces around each value are ignored, and one value alone is a list of one.
- **Long lines** SHOULD be folded at 75 characters: CRLF and one space. A reader joins them by taking out the line break and the one space or tab after it.
- A card begins with `BEGIN:TYPE` and ends with `END:TYPE`. Cards don't go inside others.
- Lines outside a card mean nothing. They can be titles, and they are lost when the file is sealed.

The same, written formally (ABNF, RFC 5234), for a line that is already unfolded:

```
line    = [prefix "."] name *(";" param) ":" value
prefix  = 1*(ALPHA / DIGIT / "-")
name    = 1*(ALPHA / DIGIT / "-")
param   = name ["=" pvalue *("," pvalue)]   ; without "=" in old cards: TEL;CELL
pvalue  = *plain / DQUOTE *quoted DQUOTE
plain   = any character except control, DQUOTE, ";", ":" and ","
quoted  = any character except control and DQUOTE
value   = any characters up to the end of the line
```

- The value begins after the first `:` that isn't between quotes. In `TEL;X-NAME="a:b":555`, the value is `555`.
- Only the lines of a `VCARD` have a prefix or parameters. In any other card a writer MUST NOT add them, and a reader ignores them and keeps them.

### 3.1 Lines that go together

Phones write some data of a contact in several lines, joined by a prefix:

```
item1.EMAIL;TYPE=INTERNET:elena@example.com
item1.X-ABLabel:_$!<Work>!$_
```

- The prefix is what comes before the dot: letters, digits and dashes. The name of the field is what comes after, so `item1.EMAIL` is an `EMAIL`.
- Lines of one card with the same prefix are one thing. `X-ABLabel` is the label of the other line, and `X-ABADR` the country of an address.
- A program MUST keep the prefix when it changes the value. If it takes out the line, it MUST take out its `X-ABLabel` and `X-ABADR` too. A new prefix MUST NOT be one the card already uses.
- `_$!<Work>!$_` is a label the phone translates. A program MAY show it translated, and MUST save it as it was. Any other text is a label the person wrote.

### 3.2 Limits

So that every program can open the files of the others, and a file made on purpose to exhaust one is refused in time:

| | At most |
|---|---|
| All the text, in UTF-8 | 67108864 bytes (64 MB) |
| One line, already unfolded | 16777216 bytes (16 MB), enough for a photo |
| Lines in one card, already unfolded | 10000 |
| Cards | 100000 |

- A writer MUST NOT go over them. It says so before saving, and doesn't cut anything.
- A reader MUST open what is within them, and MAY refuse what isn't. It refuses the whole file: opening a part and saving it would lose the rest.

## 4. The cards

Four kinds: one `VAULT`, first, and then any number of the others, in any order.

| Card | What it is |
|---|---|
| `VAULT` | the file |
| `DATUM` | something of yours: an email, a phone, a document, the place where your passwords are |
| `ACCOUNT` | somewhere you signed up |
| `VCARD` | a person, you included |

**UID.** Any text that doesn't repeat in the file. SHOULD be 8 random bytes in hexadecimal. It MUST NOT change, because other cards point to it.

**Dates** are `YYYY-MM-DD`, or as much as you know: `2031-05`, `2016`.

A field appears at most once, except inside `VCARD`. An empty field is not written.

### 4.1 The links

In a sealed file a link is always a UID, never a name. Each one is written on one side only, and the other side is worked out.

| Field | The question it answers | In | Points to |
|---|---|---|---|
| `BASE` | what does it stand on? | `DATUM`, `ACCOUNT` | `DATUM`, `ACCOUNT`, list |
| `VERIFIED-BY` | with what do I prove that it is me? | `DATUM`, `ACCOUNT` | `DATUM`, `ACCOUNT`, `VCARD`, list |
| `ACCESS` | where is the key? | `DATUM`, `ACCOUNT` | one `DATUM` or `ACCOUNT`, or it is text |
| `HAS` | what else do they know about me? | `ACCOUNT` | `DATUM`, list |
| `X-KIP-HAS` | what of mine do they have? | `VCARD` | `DATUM`, list |
| `SHARED-WITH` | who else uses it? | `ACCOUNT` | `VCARD`, list |
| `ME` | which one is me? | `VAULT` | one `VCARD` |

- **`BASE`** of an account is what it was opened with: an email, a phone, or the account behind a button like "Sign in with Google". Of an email, the account it lives in: the one of its domain, or the one from work. Of a phone number, the account with the phone company. An email and the account that comes with it, like Gmail and Google, SHOULD be one card, the `DATUM`.
- **`VERIFIED-BY`** is what is asked of you to get in or to recover it: the phone that gets the code, the device with the codes app, a security key, another email, or a person you chose as a recovery contact. `MFA` says how, and this says with what.
- **`ACCESS`** is a link if its whole value is the UID of a `DATUM` or an `ACCOUNT`. Anything else is text, and is shown as it is (4.7).
- A link to a UID that isn't there, or to a kind of card that isn't in the table, points to nothing. It is kept, and it isn't an error.

### 4.2 The answers

Nothing here is written in the file. It is worked out from the links, and every program MUST get the same.

**What if I lose it?** It can be asked of a `DATUM`, an `ACCOUNT` or a `VCARD`.

1. A card hangs from another if it points to it in `BASE`, `VERIFIED-BY` or `ACCESS`.
2. Take every card that hangs from the lost one. Then the ones that hang from those, and so on until there are no more.
3. A card with `STATUS:closed` isn't taken, and nothing is followed through it. The lost one can be closed: what still points to it is taken.
4. The lost one isn't in the answer, even if a circle leads back to it.
5. The answer says why. For each card, it gives the fields that point to the lost one or to another card in the answer.

Why matters: without its `BASE` a card may have nothing under it, without its `ACCESS` you don't have the key, and without something in `VERIFIED-BY` you may not get in today, or may have one way less to recover it.

In trouble isn't lost: there may be another way in. A program MUST NOT say that they are lost. It MUST NOT guess either whether one way is enough without the others, because the file doesn't say it.

**What if somebody takes it?** It is the same answer. Whoever has your phone or your email can try the same way you would.

**What if they have a leak?** What could be out is:

- of a `VCARD`, the `DATUM` cards in its `X-KIP-HAS`
- of an `ACCOUNT`, the `DATUM` cards in its `HAS` and its `BASE`, and the ones in its `VERIFIED-BY` with `TYPE` `email` or `phone`, together and without repeating. Closed ones too: closing an account doesn't mean that they deleted your data

`HAS` doesn't need to repeat what is already in the other two. This says what they have, as far as you know. It doesn't say that it leaked, and a program MUST NOT present it as if it did.

**What should I look at?** A program SHOULD point out, without calling them errors:

- a circle: two emails that recover each other are common, and losing one can mean losing both
- a `DATUM` or an `ACCOUNT` that others hang from, with `MFA:none` or without `MFA`, when it is an account or an email
- one that others hang from and has nothing in `VERIFIED-BY`, when it is an account or an email
- a card that isn't closed and hangs from one that is
- an `EXPIRES` that is near or has passed

**Circles** are allowed. A program MUST keep them, and when it follows links it MUST visit each card only once.

### 4.3 VAULT · the file

| Field | |
|---|---|
| `VERSION` | `1`. Required |
| `REV` | when it was saved, ISO 8601 in UTC |
| `LAST-CHECK` | when you last reviewed that it is still true |
| `ME` | UID of the VCARD that is you |

### 4.4 DATUM and ACCOUNT · what is yours

They share almost everything, because an email is an account too.

| Field | In | |
|---|---|---|
| `UID` | both | required |
| `FN` | both | its name: "Personal", "My phone", "Bank". Required |
| `TYPE` | `DATUM` | `email` `phone` `address` `document` `device` `other`. Required |
| `VALUE` | `DATUM` | the address, the number, or only what you want to remember of it |
| `ISSUER` | `DATUM` | for a document, who gave it to you |
| `URL` | `ACCOUNT` | its website |
| `BASE`, `VERIFIED-BY`, `ACCESS` | both | links (4.1) |
| `HAS`, `SHARED-WITH` | `ACCOUNT` | links (4.1) |
| `MFA` | both | list of `app` `sms` `email` `key` `passkey`, or `none` alone. Missing = not known |
| `STATUS` | both | `active`, `dormant` if you don't use it, or `closed` if it doesn't exist anymore. Missing = `active` |
| `EXPIRES` | both | until when it is valid or paid. `2031-05` is until the last day of May |
| `CATEGORIES`, `FAVORITE` | both | section 5 |
| `NOTE` | both | free text: the price, since when, on which device, what is left to do |

**Values.** So that the same thing is always written the same way, a phone SHOULD have its country, `+52 81 5555 0101`, and an email no spaces. A program MAY suggest it, and MUST NOT change by itself what is already written.

### 4.5 VCARD · a person

A vCard 3.0 as it comes from your phone. You are one more, and `ME` says which. What this format adds begins with `X-KIP-`, so other programs leave it alone:

| Field | |
|---|---|
| `UID` | the vCard one. If somebody points to the card, it is needed |
| `CATEGORIES` | the vCard one: its groups (5.1). If there are several lines, they add up |
| `X-KIP-FAVORITE` | the `FAVORITE` of this card (5.2) |
| `X-KIP-HAS` | list of UIDs: which of your data they have |

**Their accounts** stay in their card, in the lines phones already use. There can be several, and they go out in a `.vcf` like the rest:

```
X-SOCIALPROFILE;TYPE=instagram:https://instagram.com/ana
IMPP;TYPE=HOME:xmpp:ana@example.com
```

They MUST NOT be `ACCOUNT` cards, which are only for yours: they would mix with them when counting, or looking for the ones without `MFA`. An account you share is yours too, and has `SHARED-WITH`.

What you gave to somebody, like photos or a copy of a document, is a `DATUM` of yours in their `X-KIP-HAS`. How you know them, or whether you are sure that an account is theirs, goes in `NOTE`.

### 4.6 What must never be inside

`PASSWORD`, `PASS`, `PIN`, `OTP`, `TOTP`, `SECRET`, `CVV`, and the same with `X-` in front. A program MUST NOT write them, and when it reads them it MUST drop them and say so. This is the one exception to keeping what it doesn't know (section 7).

The same goes for what a person writes in `NOTE` or `ACCESS`: it is no place for a password. A program can't recognize one for sure, so it doesn't drop anything there.

### 4.7 Next to a password manager

A `.kip` is the map and a password manager, like a KeePass `.kdbx`, has the keys. The `.kip` says that an account exists and what it hangs from. Passwords, one-time codes, passkeys, private keys and recovery codes stay in the other.

- The manager SHOULD have its own card: a `DATUM` with `TYPE:other` if it is a file, like KeePass, or an `ACCOUNT` if it is a service. With `ACCESS` pointing to it, losing it shows everything whose key is inside.
- As text, `ACCESS` is for a person to read: `ACCESS:On paper, in the drawer`. A program MUST NOT say that the link is broken: it can't tell. No manager is required, and a program MUST NOT need one to open the file.
- A program MUST NOT keep both files in step on its own. If the two say different things, the person decides.
- The words of the `.kip` and the password of the manager SHOULD NOT be kept only inside each other: losing one would lose both. A copy of the words on paper is a way out.

## 5. Groups and favorites

### 5.1 Groups

`CATEGORIES` is a list of names, on any `DATUM`, `ACCOUNT` or `VCARD`. The same group can hold people, accounts and emails, and a card can be in several.

- A group exists while a card names it. It has no card of its own: its color or its place on the screen belong to each program.
- Two names are the same group if they are equal without counting capitals and the spaces around them. It is shown as it is found first.
- To rename or delete a group, a program MUST do it in every card that has it. Deleting it MUST NOT delete those cards.

### 5.2 Favorites

`FAVORITE:1` marks a favorite, and `X-KIP-FAVORITE:1` does in a `VCARD`. Without the field, or with any other value, it isn't one. It is a mark and not a group so that it doesn't depend on a language: `Favorites` and `Favoritos` MUST NOT be written in `CATEGORIES` inside a `.kip`.

### 5.3 From and to a .vcf

**Coming in:**

- A vCard 2.1, or one with `QUOTED-PRINTABLE`, MUST be converted to 3.0 first. In a `QUOTED-PRINTABLE` value, a line that ends in `=` goes on in the next one: only the `=` and the line break are taken out, not the space that may come after, and that is done before joining folded lines (section 3).
- A category that is `Favorites` or `Favoritos`, in any capitals, MUST become `X-KIP-FAVORITE:1` and leave `CATEGORIES`. A program MAY recognize the word in more languages.
- All the other categories are groups and stay as they are, in the language they are in.
- A card without a UID, or with one that is already in the file, gets a new one.

**Going out:**

- A favorite gets the category `Favorites`, always in English, in the `CATEGORIES` it has or in a new one.
- Every `X-KIP-` field MUST be taken out: they say which of your data that person has. The other lines go as they are.
- `NOTE` goes too, because it is part of a vCard. If there are any, the program SHOULD say so before, and offer to leave them out: what you wrote about somebody may not be for others.
- The card `ME` points to SHOULD only go if it is asked for.

## 6. Writing it by hand

The cards can be written in any text editor and sealed after. It is the same grammar, and the program that seals fills in what is tedious:

```
== THE FILE ==
BEGIN:VAULT
VERSION:1
ME:Luz
END:VAULT

== MY DATA ==
BEGIN:DATUM
FN:Personal
TYPE:email
VALUE:luz@example.com
VERIFIED-BY:My phone,Old email
MFA:app
FAVORITE:1
END:DATUM

BEGIN:DATUM
FN:Old email
TYPE:email
VALUE:luz.old@example.com
END:DATUM

BEGIN:DATUM
FN:My phone
TYPE:phone
VALUE:555 0101
END:DATUM

BEGIN:DATUM
FN:Passport
TYPE:document
ISSUER:Mexico
EXPIRES:2031-05
NOTE:In the drawer
END:DATUM

BEGIN:DATUM
FN:KeePass
TYPE:other
NOTE:A copy on the USB drive
END:DATUM

== MY ACCOUNTS ==
BEGIN:ACCOUNT
FN:Bank
BASE:Personal
HAS:Passport
MFA:app,sms
VERIFIED-BY:My phone
SHARED-WITH:Ana
CATEGORIES:Money,Work
ACCESS:KeePass
END:ACCOUNT

== PEOPLE ==
BEGIN:VCARD
FN:Luz
END:VCARD

BEGIN:VCARD
FN:Ana
EMAIL:ana@example.com
CATEGORIES:Family,Work
X-KIP-FAVORITE:1
X-KIP-HAS:My phone
END:VCARD
```

**What the program fills in.** A `VAULT` if there is none, the UIDs, and in a `VCARD` also `VERSION:3.0` and `N`. The `N` is the whole `FN` in the place of the first name, `N:;Ana López;;;`, because a program can't know which part is the surname. The rules of 5.3 for a `.vcf` coming in apply too, because contacts can be pasted here.

**Links by name.** Every link in section 4 can be written with a name. For each one, the program looks among the cards that field can point to (4.1), without counting the card that has the link:

1. A card with that UID. If there is one, that is it.
2. If not, the cards with that `FN` or that `VALUE`, without counting capitals.
   - **One:** its UID is written in place of the name.
   - **Several:** the program MUST stop, say which ones, and seal nothing. It never guesses.
   - **None:** the program MUST say so. The link stays as it was written, and points to nothing. In `ACCESS` it is just text, and there is nothing to say.

**Care with the lines.**

- Don't indent. A line that begins with a space continues the one before (section 3).
- In a list, a comma that is part of a name needs its backslash: `HAS:Phone\, the old one`.
- A line inside a card without `:` isn't a field. The program MUST say which ones it found, not drop them in silence.

## 7. Adding things

- What the format defines is in English: the names of cards and fields, and the values from a list. What a person writes, like the name of a group, can be in any language.
- A program's own fields are named `X-<PROGRAM>-<FIELD>`: `X-BLOBIE-COLOR`.
- A program MUST keep the fields and the cards it doesn't know, in the order they had. The only ones it drops are in 4.6.
- A line it didn't change MUST come out exactly as it came in: capitals, parameters, prefix and escapes. Only where it is folded may change. `VERSION` and `REV` in `VAULT` are the exception.
- Changing a value MUST NOT change the parameters or the prefix of its line, nor any other line.
- A value outside the lists in section 4 isn't an error for a reader: it shows what it can and keeps the original.
- Damage inside is said, never repaired by guessing:
  - Two cards with the same UID: both are kept, and a link to that UID points to nothing until the person fixes it.
  - A field twice where it can only be once: the first one counts and both are kept.
  - A sealed text that doesn't begin with a `VAULT`, or that has two: the program MUST say so and MUST NOT save over the file.
  - A card without its `END`, or that begins inside another: the program MUST say so and MUST NOT save over the file.
- What a program can't show, it still keeps: a group, a field or a link it has no screen for.
- New fields and new kinds of card don't change the version. Changing how something that exists is read does, and it is `VERSION:2` in `VAULT`. A program MUST refuse a version it doesn't know, and a `VAULT` without `VERSION`.

## 8. While it is open

- A program MUST keep the open text, the words and the key in memory only. It MUST NOT write them to the disk: not in a temporary file, a draft, a log or the storage of the browser.
- The one exception is a copy without encryption that the person asks for, like a `.vcf`. The program MUST say that it isn't encrypted.
- What leaves the program is out of its hands: the clipboard, a screenshot, or a card opened in another editor, with its history and its automatic copies. A program SHOULD say so when it copies or exports, and SHOULD offer to copy one field instead of everything. It SHOULD clear what it copied after a while, when the system lets it.
- Saving seals first and writes after. The file SHOULD be replaced whole or not at all, and not if somebody else changed it meanwhile.
- Closing with changes that aren't saved SHOULD ask first.
- After sealing a text written by hand, the program SHOULD say that the original is still there. It MAY delete it if the person asks, and only after checking that the sealed file opens.

This protects from leaving copies by accident, not from the system itself. Memory has limits that a program can't promise away: the system can move it to the disk when it runs short or hibernates, and some languages, JavaScript among them, can't erase a text on demand. Deleting a file doesn't guarantee that it disappears, either.

## 9. Conforming

A **reader** understands the cards of `examples/` and gives the results in `cases.json`.
A **writer**, besides that, keeps what it doesn't know, and never leaves the cards on the disk without sealing them.

Saying that a program follows this text says nothing about how good its encryption is.

### 9.1 Test files

Another program should be able to prove that it follows this without asking anybody. The files are in `examples/`, as open text because everything in them is invented, and `cases.json` says what has to happen with each one. Version 1 isn't final until two programs, each written by following only this text, read them, change one thing, save, and lose nothing.

| In `cases.json` | What it says |
|---|---|
| `file`, `what` | the file, and what it checks |
| `depend` | for a UID, the UIDs that would be in trouble without it and the fields that say why (4.2), in any order |
| `exposed` | for a UID, the UIDs that could be out if it had a leak (4.2), in any order |
| `lists`, `values` | for a UID, what its fields say, already without folds or escapes. By hand and in a `.vcf`, for a name instead of a UID |
| `groups` | the groups there are, in any order |
| `change` | change the first `field` of the card `uid` to `value`, or take it out if it is `null`, and save: the cards MUST be the ones in the file `after`. `REV` and where the lines are folded don't count |
| `dropped` | how many fields are taken out, because they are never kept (4.6) |
| `damaged` | the program says so, and MUST NOT save over the file |
| `refused` | the program doesn't accept it. `unknown-version`: a `VERSION` it doesn't know, or none (7). `ambiguous-name`: a link by name that could be several cards (6). They are names for these tests; what a program tells the person is in its own words |
| `links` | for a UID, the UIDs that its fields point to. By hand, names instead of UIDs |
| `export` | the people in it as a `.vcf`, without the one `ME` points to and with their notes: the cards MUST be the ones in this file. The order inside `CATEGORIES`, and where that line is, don't count |
| `unresolved` | by hand, the links that the program says it didn't find: the name of the card, the field and what was written |
| `stray` | by hand, the lines inside a card that aren't a field, and the program says so |
| `favorite`, `categories` | what a contact of a `.vcf` has after coming in |

Except in the ones with `dropped`, `damaged` or `refused`, in what `change` and `export` say, in the ones by hand and in the `.vcf`, every line comes out as it came in.

The limits in 3.2 have no file, because it would be too big. A program SHOULD make its own to test them.

## 10. Left for later

- `INCIDENT`, a card for a leak or a theft: when it was, who had it, which data, and whether it is confirmed or suspected. As a new kind of card it can come in without changing the version.
- `UPDATED` on each card, to join two copies of a file that changed separately.
- How people relate to each other. The vCards of iPhone already bring `X-ABRELATEDNAMES`, and it is kept.
- When one way in is enough and when all are needed: a password and a code, or a code or a key. For now the answer says why, and the person decides.
- What happens if you are the one missing: who should open the file, and with what. The words on paper with somebody you trust are enough for now, and no field can do it for you.
- Proving to others that you are who the file says. It organizes your identity, it doesn't certify it: that would need signatures.

## Appendix. What to show

This isn't part of the format, only a suggestion for programs with a screen: let people filter by kind of card, by `TYPE`, by group and by favorites, combine them, and search in names, values, emails, phones, companies, social networks and notes without counting capitals or accents. The card `ME` points to is better shown apart from the other people. None of these choices are written in the file.
