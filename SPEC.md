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
2. **It is never kept without encryption.** The open text isn't a `.kip`.
3. **What a program doesn't understand, it keeps.** Opening and saving never loses somebody else's data.
4. **Open, it lives in memory.** On the disk there is only the sealed file (section 8).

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
- **Lists** are separated by commas that aren't escaped. They are `CATEGORIES`, `HAS`, `X-KIP-HAS`, `VERIFIED-BY`, `SHARED-WITH` and `MFA`. Their order means nothing, spaces around each value are ignored, and one value alone is a list of one.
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

Five kinds: one `VAULT`, first, and then any number of the others, in any order.

| Card | What it is |
|---|---|
| `VAULT` | the file |
| `GROUP` | a group. Optional |
| `DATUM` | something of yours: an email, a phone, a document |
| `ACCOUNT` | somewhere you signed up |
| `VCARD` | a person, you included |

**UID.** Any text that doesn't repeat in the file. SHOULD be 8 random bytes in hexadecimal. It MUST NOT change, because other cards point to it.

**Links.** In a sealed file a link is always a UID, never a name. Each one is written on one side only, and the other side is worked out:

| Field | In | Points to |
|---|---|---|
| `ME` | `VAULT` | one `VCARD` |
| `BASE` | `ACCOUNT` | one `DATUM` |
| `VERIFIED-BY` | `DATUM`, `ACCOUNT` | `DATUM`, list |
| `HAS` | `ACCOUNT` | `DATUM`, list |
| `X-KIP-HAS` | `VCARD` | `DATUM`, list |
| `SHARED-WITH` | `ACCOUNT` | `VCARD`, list |
| `LOGIN-WITH` | `ACCOUNT` | another `ACCOUNT` |

**What if I lose it?** With these links a program can say what would be in trouble without a card, and every program MUST get the same answer:

1. A card hangs from another if it points to it in `BASE`, `VERIFIED-BY` or `LOGIN-WITH`.
2. Take the `DATUM` or `ACCOUNT` that is lost, and every card that hangs from it. Then the ones that hang from those, and so on until there are no more.
3. The lost one isn't in the answer, even if a circle leads back to it.

If a phone is lost, that is the emails it recovers, the accounts opened with those emails, and the ones that get in through those accounts. The other links don't count: that a bank knows your phone doesn't mean that you need the phone to get in.

In trouble isn't lost: an email may have another way to recover it. A program MUST NOT say that they are lost.

And what is exposed: if a person or a company has a leak, their `X-KIP-HAS` or `HAS` is what could be out. These two say that they have it, as far as you know. They don't say that it leaked, and a program MUST NOT present it as if it did.

**Circles** are allowed: two emails that recover each other are common, and two accounts could get in through each other. A program MUST keep them, and when it follows links it MUST visit each card only once. It SHOULD point them out, because losing one of the two can mean losing both.

**Dates** are `YYYY-MM-DD`, or as much as you know: `2031-05`, `2016`.

A field appears at most once, except inside `VCARD`. An empty field is not written.

### 4.1 VAULT · the file

| Field | |
|---|---|
| `VERSION` | `1`. Required |
| `REV` | when it was saved, ISO 8601 in UTC |
| `LAST-CHECK` | when it was last reviewed |
| `ME` | UID of the VCARD that is you |

### 4.2 GROUP · how a group looks

A group exists as soon as a card names it in `CATEGORIES`. This card is only needed to give it a color or a place, or to keep it while it is empty.

| Field | |
|---|---|
| `FN` | its name, in any language. Required, and MUST NOT repeat between groups |
| `COLOR` | `#rrggbb` |
| `ORDER` | a whole number. The smallest goes first; groups without one go after, by alphabet |
| `NOTE` | free text |

It has no UID: cards point to it by name (5.1).

### 4.3 DATUM · something of yours

Emails are here too: they are the data most accounts hang from.

| Field | |
|---|---|
| `UID` | required |
| `FN` | its name: "Personal", "My phone" |
| `TYPE` | `email` `phone` `address` `document` `photo` `device` `other`. Required |
| `VALUE` | the address, the number, or only what you want to remember of it |
| `VERIFIED-BY` | list of UIDs: the data that recover it if you lose access, and only that. An email usually has two, a phone and another email |
| `ISSUER` | for a document, who gave it to you |
| `EXPIRES` | for a document, until when it is valid. `2031-05` is until the last day of May |
| `MFA`, `SINCE`, `ACCESS`, `TODO` | as in ACCOUNT, because an email is an account too |
| `STATUS` | `active`, or `retired` if you don't use it anymore |
| `CATEGORIES`, `FAVORITE` | section 5 |
| `NOTE` | free text |

### 4.4 ACCOUNT · somewhere you signed up

| Field | |
|---|---|
| `UID`, `FN` | required |
| `URL` | its website |
| `BASE` | UID of the DATUM it was opened with, almost always an email |
| `HAS` | list of UIDs: which other data of yours it knows |
| `VERIFIED-BY` | list of UIDs: the data that recover it if you lose access, and only that |
| `SHARED-WITH` | list of UIDs: the people who use it too |
| `LOGIN` | how you get in, in your words: "With my fingerprint" |
| `LOGIN-WITH` | UID of the ACCOUNT that signs you in here, with a button like "Sign in with Google" or the one from work. Only that: a code that arrives when signing in is `MFA`, and a password manager is `ACCESS` |
| `MFA` | list of `app` `sms` `email` `key` `passkey`, or `none` alone. Missing = not known |
| `STATUS` | `active` `new` `planned` `dormant` `abandoned` `closed` |
| `CATEGORIES`, `FAVORITE` | section 5 |
| `USED-ON` | on which device |
| `SINCE`, `RENEWS` | dates |
| `PRICE` | in your words: "$6 a month" |
| `ACCESS` | where the password is kept (4.7). Never the password |
| `TODO`, `NOTE` | free text |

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

They MUST NOT be `ACCOUNT` cards, which are only for yours: they would mix with them when counting, filtering or looking for the ones without `MFA`. An account you share is yours too, and has `SHARED-WITH`.

What you gave to somebody, like photos or a copy of a document, is a `DATUM` of yours in their `X-KIP-HAS`. How you know them, or whether you are sure that an account is theirs, goes in `NOTE`.

### 4.6 What must never be inside

`PASSWORD`, `PASS`, `PIN`, `OTP`, `TOTP`, `SECRET`, `CVV`, and the same with `X-` in front. A program MUST NOT write them, and when it reads them it MUST drop them and say so.

### 4.7 Next to a password manager

A `.kip` is the map and a password manager, like a KeePass `.kdbx`, has the keys. The `.kip` says that an account exists and what it hangs from. Passwords, one-time codes, passkeys, private keys and recovery codes stay in the other.

- `ACCESS` is free text, for a person to read. To say exactly where, SHOULD be written from the outside in: `ACCESS:KeePass / Personal / My Bank`. No manager is required, and a program MUST NOT need one to open the file.
- A program MUST NOT keep both files in step on its own. If the two say different things, the person decides.
- The words of the `.kip` and the password of the manager SHOULD NOT be kept only inside each other: losing one would lose both. A copy of the words on paper is a way out.

## 5. Groups, favorites and filters

### 5.1 Groups

`CATEGORIES` is a list of names, on any `DATUM`, `ACCOUNT` or `VCARD`. The same group can hold people, accounts and emails, and a card can be in several.

- Two names are the same group if they are equal without counting capitals and the spaces around them. It is shown as its `GROUP` card writes it or, without one, as it is found first.
- To rename a group, a program MUST change the name in its `GROUP` card and in every card that has it.
- Deleting a group takes out its `GROUP` card and its name from the other cards. It MUST NOT delete those cards.

### 5.2 Favorites

`FAVORITE:1` marks a favorite, and `X-KIP-FAVORITE:1` does in a `VCARD`. Without the field, or with any other value, it isn't one. It is a mark and not a group so that it doesn't depend on a language: `Favorites` and `Favoritos` MUST NOT be written in `CATEGORIES` inside a `.kip`.

### 5.3 Filters

The file keeps the data that filters need, not the filter that was chosen. A program that filters SHOULD offer these, and let them be combined:

| Filter | What it shows |
|---|---|
| All | every `DATUM`, `ACCOUNT` and `VCARD` |
| Kind | one kind of card, or one `TYPE` of `DATUM` |
| Favorites | the ones marked in 5.2 |
| A group | every card with that name in `CATEGORIES`, at any place in the list |
| Search | the ones with that text in their name, value, email, phone, company, social networks or note, without counting capitals or accents |

- The groups to choose from are the ones in `GROUP` cards and the ones in `CATEGORIES`, together. That is how an empty group is still there.
- "All" and "Favorites" are names on the screen, in any language. They aren't groups and aren't written in the file.
- The card `ME` points to SHOULD be shown apart from the other people.

### 5.4 From and to a .vcf

**Coming in:**

- A vCard 2.1, or one with `QUOTED-PRINTABLE`, MUST be converted to 3.0 first.
- A category that is `Favorites` or `Favoritos`, in any capitals, MUST become `X-KIP-FAVORITE:1` and leave `CATEGORIES`. A program MAY recognize the word in more languages.
- All the other categories are groups and stay as they are, in the language they are in.
- A card without a UID, or with one that is already in the file, gets a new one.

**Going out:**

- A favorite gets the category `Favorites`, always in English.
- Every `X-KIP-` field MUST be taken out: they say which of your data that person has.
- A `.vcf` can't hold an empty group, a color or an order. The program SHOULD say so if there are any.
- The card `ME` points to SHOULD only go if it is asked for.

## 6. Writing it by hand

The cards can be written in any text editor and sealed after. It is the same grammar, and the program that seals fills in what is tedious:

```
== THE FILE ==
BEGIN:VAULT
VERSION:1
ME:Luz
END:VAULT

== GROUPS ==
BEGIN:GROUP
FN:Work
COLOR:#3366ff
END:GROUP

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

== MY ACCOUNTS ==
BEGIN:ACCOUNT
FN:Bank
BASE:Personal
HAS:My phone,Passport
MFA:app,sms
SHARED-WITH:Ana
CATEGORIES:Money,Work
ACCESS:In my password manager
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

**What the program fills in.** A `VAULT` if there is none, the UIDs, and in a `VCARD` also `VERSION:3.0` and `N`. The `N` is the whole `FN` in the place of the first name, `N:;Ana López;;;`, because a program can't know which part is the surname. The rules of 5.4 for a `.vcf` coming in apply too, because contacts can be pasted here.

**Links by name.** Every link in section 4 can be written with a name. For each one, the program looks among the cards that field can point to:

1. A card with that UID. If there is one, that is it.
2. If not, the cards with that `FN` or that `VALUE`, without counting capitals.
   - **One:** its UID is written in place of the name.
   - **Several:** the program MUST stop, say which ones, and seal nothing. It never guesses.
   - **None:** the program MUST say so. The link stays as it was written, and points to nothing.

**Care with the lines.**

- Don't indent. A line that begins with a space continues the one before (section 3).
- In a list, a comma that is part of a name needs its backslash: `HAS:Phone\, the old one`.
- A line inside a card without `:` isn't a field. The program MUST say which ones it found, not drop them in silence.

## 7. Adding things

- What the format defines is in English: the names of cards and fields, and the values from a list. What a person writes, like the name of a group, can be in any language.
- A program's own fields are named `X-<PROGRAM>-<FIELD>`: `X-BLOBIE-COLOR`.
- A program MUST keep the fields and the cards it doesn't know, in the order they had.
- A line it didn't change MUST come out exactly as it came in: capitals, parameters, prefix and escapes. Only where it is folded may change. `VERSION` and `REV` in `VAULT` are the exception.
- Changing a value MUST NOT change the parameters or the prefix of its line, nor any other line.
- A value outside the lists in section 4 isn't an error for a reader: it shows what it can and keeps the original.
- A UID that points to nothing is ignored, not an error.
- Damage inside is said, never repaired by guessing:
  - Two cards with the same UID: both are kept, and a link to that UID points to nothing until the person fixes it.
  - A field twice where it can only be once: the first one counts and both are kept.
  - A card without its `END`, or that begins inside another: the program MUST say so and MUST NOT save over the file.
- What a program can't show, it still keeps: a group, a field or a link it has no screen for.
- New fields and new kinds of card don't change the version. Changing how something that exists is read does, and it is `VERSION:2` in `VAULT`. A program MUST refuse a version it doesn't know.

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
| `depend` | for a UID, the UIDs that would be in trouble without it (section 4), in any order |
| `lists`, `values` | for a UID, what its fields say, already without folds or escapes. By hand and in a `.vcf`, for a name instead of a UID |
| `groups` | the groups there are, with the empty ones |
| `dropped` | how many fields are taken out, because they are never kept (4.6) |
| `damaged` | the program says so, and MUST NOT save over the file |
| `refused` | the program doesn't accept it. `unknown-version`: a `VERSION` it doesn't know (7). `ambiguous-name`: a link by name that could be several cards (6). They are names for these tests; what a program tells the person is in its own words |
| `links` | by hand, for a name, the names that its fields end up pointing to |
| `favorite`, `categories` | what a contact of a `.vcf` has after coming in |

Except in the ones with `dropped`, `damaged` or `refused`, in the ones by hand and in the `.vcf`, every line comes out as it came in.

The limits in 3.2 have no file, because it would be too big. A program SHOULD make its own to test them.

## 10. Left for later

- `INCIDENT`, a card for a leak or a theft: when it was, who had it, which data, and whether it is confirmed or suspected. As a new kind of card it can come in without changing the version.
- How serious it would be to lose an account. For now, how many others hang from it already says a lot.
- `UPDATED` on each card, to join two copies of a file that changed separately.
- How people relate to each other. The vCards of iPhone already bring `X-ABRELATEDNAMES`, and it is kept.
- `OFFICIAL`, which emails are the main ones, and `HOST`, the first of them.
- Proving to others that you are who the file says. It organizes your identity, it doesn't certify it: that would need signatures.
