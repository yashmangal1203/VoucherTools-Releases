<p align="center">
  <img src="https://vouchertools.in/VoucherTools-logo/icon-512.png" alt="VoucherTools logo" width="96" />
</p>

<h1 align="center">VoucherTools</h1>

<p align="center">
  <strong>Accounting tools. Less busywork.</strong><br />
  Import supported bank statements into TallyPrime on Windows.<br />
  100% local on your computer. Your bank statements never leave it.
</p>

<p align="center">
  <a href="https://github.com/yashmangal1203/VoucherTools-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/yashmangal1203/VoucherTools-Releases?label=latest%20release" alt="Latest release" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2B%20%C2%B7%20x64-blue" alt="Platform: Windows 10+, x64" />
  <img src="https://img.shields.io/badge/price-free%20during%20Early%20Access-brightgreen" alt="Free during Early Access" />
</p>

<p align="center">
  <a href="https://github.com/yashmangal1203/VoucherTools-Releases/releases/latest"><strong>⬇&nbsp;&nbsp;Download the latest release</strong></a><br />
  <a href="https://vouchertools.in">Website</a> ·
  <a href="https://vouchertools.in/docs">Quickstart &amp; Docs</a> ·
  <a href="https://vouchertools.in/guides">Bank guides</a> ·
  <a href="https://github.com/yashmangal1203/VoucherTools-Releases/releases">Release notes</a>
</p>

---

<p align="center">
  <img src="https://vouchertools.in/static/demo-review.png" alt="VoucherTools review screen: check every transaction and assign ledgers before posting to TallyPrime" width="880" />
</p>

## The first tool: bank statements to TallyPrime

Turn supported bank statement transactions into entries for TallyPrime, with a review step before posting.

1. **Upload statement:** PDF or Excel
2. **Review &amp; map ledgers:** check every row first
3. **Post to TallyPrime:** directly on your PC

VoucherTools runs locally and talks to TallyPrime on your own machine (localhost, port 9000 by default). Built for CA firms handling client books and business owners doing their own TallyPrime entry. Less repeat typing, more time to check what matters.

## Supported banks

| Bank                  | Supported statement formats |
| --------------------- | --------------------------- |
| HDFC Bank             | PDF · Excel                 |
| ICICI Bank            | PDF · Excel                 |
| Axis Bank             | PDF · Excel                 |
| Punjab National Bank  | PDF · Excel · CSV           |
| SBI Bank              | PDF                         |
| Kotak Mahindra Bank   | PDF                         |
| IDFC FIRST Bank       | PDF                         |
| IndusInd Bank         | PDF                         |
| AU Small Finance Bank | PDF                         |
| Bank of Baroda        | PDF                         |

Only the formats listed for each bank are supported. Use the original bank statement, review the parsed rows against it, and verify posted vouchers in the intended TallyPrime company. Step-by-step guides per bank: **[vouchertools.in/guides](https://vouchertools.in/guides)**

Your bank is not listed? The app includes an explicit, opt-in option to send us a sample statement so we can build and verify support for it. See the [Privacy Policy](PRIVACY.md) for how that is handled.

## Getting started

1. **Download** the latest installer from [Releases](https://github.com/yashmangal1203/VoucherTools-Releases/releases/latest) (Windows 10 or later, x64).
2. **SmartScreen:** if Windows shows "Windows protected your PC" on first launch, click **More info → Run anyway**. This is expected for early-access releases without an EV code-signing certificate yet.
3. **TallyPrime:** keep TallyPrime open with Client/Server enabled on **port 9000** (F1 Help → Settings → Connectivity → Client/Server Configuration), or set your custom port in VoucherTools' status bar.
4. **Safe first step:** try your first import on a test company in TallyPrime before using it on your main books.

Setup needs internet if the Microsoft WebView2 or .NET Framework 4.8 prerequisites are missing; installing .NET may require admin approval and a restart.

## FAQ

**What do I need to run it?**<br />
A Windows 10 or later x64 PC with TallyPrime running on the same machine.

**Are there more accounting tools?**<br />
Not yet. VoucherTools is intended to grow into a set of focused accounting utilities. The bank statement importer is the first available tool.

**Is this an official Tally product?**<br />
No. VoucherTools is an independent project. It isn't affiliated with or endorsed by Tally Solutions or any supported bank.

## Legal

- [Privacy Policy](PRIVACY.md): Statements stay on your PC, basic usage info with a pseudonymous install ID, opt-in bank samples, cookie-free analytics
- [Terms of Use](TERMS.md)
- [Third-Party Notices](THIRD_PARTY_NOTICES): open-source licences of bundled libraries
- [License](LICENSES.md): all rights reserved; the app source code is private

Questions: **contact@vouchertools.in**

---

<p align="center">
  <sub>Independent project. Not affiliated with or endorsed by Tally Solutions or any supported bank.</sub>
</p>
