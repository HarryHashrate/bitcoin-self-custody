<p align="center">
  <img src="assets/banner.svg" width="880" alt="Bitcoin self-custody: roll your own seed with dice and keep it recoverable">
</p>

# Bitcoin self-custody

A printable paper set for one Bitcoin wallet. You roll your own seed words with dice, test them on a hardware wallet, and store them so that you, or the people who come after you, can get to the coins.

One wallet, one device, one set of paper. Everything you need, and nothing more.

> [!WARNING]
> **V6.2, December 2026. Read this before you use it.**
> The numbers in the set have been checked by computer. The steps have not yet been walked through from start to finish on a physical device. No lawyer has read the inheritance lines. Do the built-in tests and start with a small amount. See the [disclaimer](#disclaimer).

## Download

| Language | Seed | PDF | Sheets |
|---|---|---|---|
| English | 24 words | [bitcoin-self-custody-24-words-v6.2.pdf](pdf/bitcoin-self-custody-24-words-v6.2.pdf) | 22 |
| English | 12 words | [bitcoin-self-custody-12-words-v6.2.pdf](pdf/bitcoin-self-custody-12-words-v6.2.pdf) | 22 |
| Nederlands | 24 woorden | [bitcoin-in-eigen-beheer-24-woorden-v6.2.pdf](pdf/bitcoin-in-eigen-beheer-24-woorden-v6.2.pdf) | 22 |
| Nederlands | 12 woorden | [bitcoin-in-eigen-beheer-12-woorden-v6.2.pdf](pdf/bitcoin-in-eigen-beheer-12-woorden-v6.2.pdf) | 22 |

Print only the version you use. Print single-sided on A4 at actual size. On US Letter, choose "fit to page".

Both seed lengths are standard BIP39: 12 words carry 128 bits of randomness, 24 words carry 256.

The SHA-256 of every PDF is in [SHA256SUMS](SHA256SUMS). From the root of this repository:

```sh
shasum -a 256 -c SHA256SUMS    # macOS
sha256sum -c SHA256SUMS        # Linux
```

## Why dice, why paper

A hardware wallet normally picks your seed words for you, and you can hardly check how. With dice you make the randomness yourself, on the table.

The set is built on three rules.

- **Your words never touch a computer.** No phone, no printer, no camera, no website. You print blank sheets and fill them in by hand.
- **You test before you trust.** A practice round with public words, a restore from each paper copy, and a small payment there and back. All before any real amount.
- **Someone else must be able to recover it.** The letters are written for a reader who is not you, and who may never have held a hardware wallet.

## Random is rarely as random as it looks

A computer cannot roll dice. It takes a small starting value, from a sensor or a clock, and stretches it into numbers that look random. If that starting value is small or predictable, someone else can rebuild every number that follows. You cannot see the difference: a weak seed looks exactly as random as a strong one.

This has gone wrong more than once.

| When | Where | What went wrong |
|---|---|---|
| 2021 to 2026 | Coldcard hardware wallets | A firmware bug weakened seed generation. Seeds made on a Mk4, Mk5 or Q had about 72 bits of randomness where 128 were expected, and the older Mk2 and Mk3 were worse. Attackers recalculated the keys and took the coins. [Coinkite advisory](https://blog.coinkite.com/coldcard-mk3-seed-generation-warning/) |
| 2022 to 2023 | Trust Wallet browser extension | New wallets were made from only 32 bits of randomness. Used for theft in December 2022 and March 2023. [CVE-2023-31290](https://nvd.nist.gov/vuln/detail/CVE-2023-31290) |
| 2023 | Libbitcoin Explorer, `bx seed` | The seed came from the clock, through a generator limited to 32 bits: about four billion possible seeds, few enough to try them all. Used for theft in June and July 2023. [CVE-2023-39910](https://nvd.nist.gov/vuln/detail/CVE-2023-39910), [Milk Sad](https://milksad.info/disclosure.html) |
| 2011 to 2015 | Browser wallets built on BitcoinJS | Keys came from the weak random function of the browsers of that time. Found in 2023 and named Randstorm. [Write-up](https://www.kaspersky.com/blog/vulnerability-in-hot-cryptowallets-from-2011-2015/49943/) |

**Where dice would have saved your sats.** In each case the weak step was the one where a machine picked the secret. With this set you do that step yourself, on the table.

- Coldcard: the advisory makes one exception, for seeds to which the owner had added at least 50 private dice rolls.
- Trust Wallet and `bx seed`: the flaw sat in the code that creates a new seed. Words you rolled yourself never pass through that code.
- Randstorm: dice would not have helped here. Those web wallets made the key for you and gave you no way to bring your own. The lesson is the same: nobody could see it for years.

**What dice do not fix.** Dice settle one thing: where the secret comes from. They do not protect you from a fake device, a wallet that leaks your words afterwards, a phishing site or a lost letter. You also still rely on the device to calculate the last word and derive the right keys, which is what the practice round and the fingerprint check are for. And dice are not perfect either, but a slightly unfair die costs you a little randomness, where a broken generator costs you nearly all of it.

## What is in the set

<p align="center">
  <img src="assets/set.svg" width="880" alt="The seven documents of the set: S1, T3, W2, H4, N6, P5 and Q4">
</p>

| Code | Document | What it is for |
|---|---|---|
| S1 | Roll your seed | The instructions. 22 steps on three sheets: preparing, rolling, testing and storing. |
| T3 | Word table | All 2048 BIP39 words, sorted by dice roll. Eight sheets. |
| W2 | Worksheet | Where you write your rolls and words. You destroy it after the test payment. |
| H4 | Recovery letter | Your words and the fingerprint of the wallet. Two copies, for two locations. |
| N6 | Emergency letter | For the person who has to act when you cannot: where things are, who to call, what not to do. Two copies. |
| P5 | Passphrase | Optional. A guide and two letters for a passphrase of six words, rolled with the same dice. |
| Q4 | SeedQR | Optional. A grid to draw your seed as a CompactSeedQR, for a device that can scan one. |

The table and the instructions are public. A filled-in worksheet or letter is a key.

## How the dice work

<p align="center">
  <img src="assets/dice.svg" width="880" alt="Three eight-sided dice and one four-sided die point to one of the 2048 words. Example: 3 5 6 3 gives fan.">
</p>

Three eight-sided dice and one four-sided die give 8 × 8 × 8 × 4 = 2048 outcomes, exactly one for each word in the BIP39 list. One roll of four dice is one word. There is no arithmetic: you look the four numbers up in the word table. No d4? Roll a fourth d8 and read 5, 6, 7 and 8 as 1, 2, 3 and 4.

The last word is different, because part of it is a checksum. You roll for it too: one d8 for 24 words, three d8s for 12 words. The device then calculates which last words are valid. Exactly one of them lies in the part of the table your roll points to, so the dice still decide.

## Other dice, or a coin

You do not need these exact dice. One word is 11 random bits, and the four numbers in the table are those bits in groups: a d8 is three bits, a d4 is two. Any fair source of bits can fill them.

| What you have | One word | Good to know |
|---|---|---|
| Three d8 and one d4 | One roll of four dice | What this set is written for. |
| A coin | 11 flips | Three flips make a d8 number, two flips make the d4 number. See below. |
| Six-sided dice | 11 rolls | Six is not a power of two, so a d6 does not fit the table. Read each roll as a coin flip: odd is tails, even is heads. |
| One d8 and two d16 | One roll of three dice | 8 × 16 × 16 = 2048 as well. A d16 is four bits. Regroup the 11 bits as below, or use a table sorted for these dice. |

**From bits to the table.** Write heads as 1 and tails as 0. Take 11 bits and split them 3, 3, 3 and 2. Read each group as a binary number and add one.

| Flips | TTT | TTH | THT | THH | HTT | HTH | HHT | HHH |
|---|---|---|---|---|---|---|---|---|
| d8 number | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

| Flips | TT | TH | HT | HH |
|---|---|---|---|---|
| d4 number | 1 | 2 | 3 | 4 |

Example: THT, HTT, HTH, HT gives 3 5 6 3, which is fan.

For 24 words that is 256 flips in total: 253 for the first 23 words and three for the die of the last word.

**Dice modes on a device.** A Coldcard and a SeedSigner have their own mode for six-sided dice: 50 rolls for 12 words, 99 for 24. The device hashes the row of rolls with SHA-256 and turns the result into words. That is faster, but you cannot follow a hash by hand. You either trust the device or check it afterwards with a script on an offline computer ([Coldcard](https://coldcard.com/docs/verifying-dice-roll-math/), [SeedSigner](https://github.com/SeedSigner/seedsigner/blob/dev/docs/dice_verification.md)). This set takes the slower road, where every word can be looked up on paper.

Whatever you use: do not choose numbers yourself, and do not redo a roll because you dislike it. Only roll again if a die leans or falls off the table. The same word twice is fine.

## How you use it

The full steps are on S1. In short:

1. **Practice.** Enter the public practice words on your device. The fingerprint must match the one printed on the sheet. If it does not, this device does not suit the method.
2. **Roll.** Alone, phones out of the room. Write every roll on the worksheet and look up the word.
3. **Enter.** Type the words on the device itself and let it calculate the last word.
4. **Write and test.** Copy the words onto both recovery letters. Restore from each letter and compare the fingerprint.
5. **Pay a small amount there and back.**
6. **Store.** Destroy the worksheet. Seal the letters in envelopes, in two locations. Check them once a year.

The steps follow a Blockstream Jade with a camera, firmware 1.0.42. A BitBox02 and a Coldcard can also calculate the last word, but work differently; S1 sheet 2 says how. A Trezor does not calculate the last word.

## How it was made

The text and the layout were written with Claude, an AI model made by Anthropic, over many working sessions, directed by the author.

The work was spread over several AI models on purpose. The texts, the logic and the flow were checked by Fable 5.2 and Opus 5.6 (both Claude models), Astra 6.3 and Neon.

A Python script builds every sheet of all four PDFs from one text file per language. The script is not in this repository. The PDFs are the product.

The typefaces are Space Grotesk, IBM Plex Sans and IBM Plex Mono, all under the SIL Open Font License and embedded in the PDFs. The PDFs contain no scripts, no links and no metadata except a title.

## What was checked

For V6.2, by script, on the PDF files themselves:

- All 2048 words and their dice numbers, read back from each PDF and compared with the official [BIP39 English list](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt).
- The last-word rule, on 5000 random seeds per seed length: one valid last word per table sheet (24 words) or per section of 16 (12 words).
- 400 random runs per PDF from dice numbers, through the table as printed, to a valid seed, with two open-source libraries (python-mnemonic and embit) as reference.
- Both practice fingerprints.
- The SeedQR grids, read back with two QR readers.
- The check digits and headers on all 88 pages, and that copy 1 and copy 2 of each letter are identical.
- The menu names in the steps, against the source code of the Jade firmware, version 1.0.42.

Ten independent AI reviewers audited V6.1. They found no wrong numbers. They did find gaps in the instructions, which were closed in V6.2. Two more reviewers checked those changes.

What was **not** checked:

- A full walk-through on a physical device.
- The inheritance and legal lines, by a lawyer. They were written with Dutch practice in mind: the Dutch version says "notaris", the English version says "lawyer". Check what applies where you live.
- The English, by a native-speaking editor.
- Any device other than the Jade, beyond reading its documentation and source.

## Standards and sources

- [Bitcoin Core](https://github.com/bitcoin/bitcoin), the reference implementation of Bitcoin.
- [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki), the standard for seed words. The word table reproduces its English word list.
- [BIP84](https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki), the standard behind the Native SegWit addresses (bc1q) the steps choose.
- [SeedQR](https://github.com/SeedSigner/seedsigner/blob/dev/docs/seed_qr/README.md), the format of the optional Q4 sheet.
- [Jade firmware](https://github.com/Blockstream/Jade), the source the menu names were checked against.
- [Metal Bitcoin Seed Storage Reviews](https://jlopp.github.io/metal-bitcoin-storage-reviews/) by Jameson Lopp, the stress tests S1 points to for steel plates.

## Disclaimer

This set is provided as is, without warranty of any kind. You alone are responsible for your keys and your coins. Nobody can recover them for you, and the author cannot either.

Nothing here is financial, legal or tax advice.

Before you send any serious amount to a wallet made with this set:

1. Finish the practice round.
2. Restore the wallet from each paper letter and check that the fingerprint is the same.
3. Send a small amount there and back.

If a step does not match what your device shows, stop. Do not guess. A wrongly entered word costs nothing. A wrongly stored word can cost everything.

This project is not affiliated with any hardware wallet maker or with any site it refers to.

## Feedback

Found a mistake or a step that does not match your device? Open an issue and name the document code, the sheet and the step number.

Never post seed words, dice rolls, passphrases or filled-in sheets, and never photograph them. Not in an issue, not anywhere.

## Licence

The PDFs, the text and the graphics are licensed under [Creative Commons Attribution 4.0 International](LICENSE). You may share and adapt them, also commercially, as long as you give credit and say what you changed.
