# TeraDef: free cybersecurity help for everyone

**Got hacked, scammed or hit by ransomware, with no security team to call? TeraDef gives plain-language help, free.**

→ **[www.teradef.com](https://www.teradef.com)** · **[CyberTalk community](https://community.teradef.com/talk)** · **[Daily alerts on Telegram](https://t.me/teradef_alerts)**

TeraDef is built for people, families, hospitals, NGOs, schools and small organizations, especially in the Global South, who face the same attacks as large companies but have no budget or security staff. Everything is free, with no ads.

> This repository holds TeraDef's public documentation, roadmap and issue tracker. The website's source code is kept in private repositories.

---

## What you can do on TeraDef

### When something has gone wrong

| Tool | What it does |
|---|---|
| [**Cyber First Aid**](https://www.teradef.com/#first-aid) | Describe an attack (ransomware, phishing, data breach, defaced website) and get calm, step-by-step guidance for the first hours. |
| [**Scam Checker**](https://www.teradef.com/scam-checker) | Paste a suspicious SMS, WhatsApp message, email or link for an instant red-flag scan and a clear verdict. |
| [**Breach Check**](https://www.teradef.com/breach-check) | See whether your email appears in known data breaches, and what to do next. |
| [**Ransomware Identifier**](https://www.teradef.com/ransomware-identifier) | Identify the ransomware from a file extension or ransom note and find out whether a free decryptor exists. |
| [**Report Cybercrime**](https://www.teradef.com/report-cybercrime) | Official police, CERT and fraud hotlines for 36 countries. The first call can freeze stolen money. |
| [**Hacked account recovery**](https://www.teradef.com/hacked-account-recovery) | Recover WhatsApp, Instagram, Facebook, TikTok and Discord accounts, step by step. |

### Staying ahead

| Tool | What it does |
|---|---|
| [**Threat Desk**](https://www.teradef.com/threat-desk) | Daily list of software vulnerabilities attackers are exploiting right now (from the CISA catalogue), with plain-language fix steps. |
| [**Scam or Real? test**](https://www.teradef.com/scam-quiz) | A 2-minute quiz with realistic scam messages from around the world. Learn the warning signs and share your score. |
| [**CyberWeather**](https://www.teradef.com/#cyberweather) | A weekly threat forecast for your type of organization and region. |
| [**ShieldHuman**](https://www.teradef.com/#shieldhuman) | A personal digital-safety plan for journalists, activists, survivors and aid workers. |
| [**VulnBridge**](https://www.teradef.com/#vulnbridge) | Guidance for reporting a security flaw you found, safely, including in countries where disclosure is legally risky. |
| [**Cyber Hygiene Check**](https://www.teradef.com/cyber-hygiene-check) | 8 questions that show your biggest gaps, and how to fix them. |
| [**Blog**](https://www.teradef.com/blog) | A weekly plain-language roundup of the threats that matter. |

### Country guides

Free guides in local languages for common scams and reporting: [India](https://www.teradef.com/cyber-crime-helpline-india), [Kenya](https://www.teradef.com/mpesa-scam-kenya), [Nigeria](https://www.teradef.com/report-cybercrime-nigeria), [South Africa](https://www.teradef.com/report-cybercrime-south-africa), [Pakistan](https://www.teradef.com/report-cybercrime-pakistan), [Bangladesh](https://www.teradef.com/bkash-scam-bangladesh), [Nepal](https://www.teradef.com/esewa-scam-nepal), [Indonesia](https://www.teradef.com/akun-diretas), [Philippines](https://www.teradef.com/gcash-scam), [Brazil](https://www.teradef.com/whatsapp-clonado), [Mexico](https://www.teradef.com/fraude-bancario-mexico) and [Canada](https://www.teradef.com/interac-etransfer-scam), plus guides for [hospitals hit by ransomware](https://www.teradef.com/hospital-ransomware-help) and [hacked organization email](https://www.teradef.com/email-hacked-organization).

### CyberTalk community

[**CyberTalk**](https://community.teradef.com/talk) is TeraDef's free, anonymous community. Ask for help, warn others about scams and share what worked after an attack. You get a random name, phone numbers and passwords are hidden automatically before posting, and fake "account recovery" offers are held for review. Its interface is available in 10 languages. See [how it keeps you safe](https://community.teradef.com/transparency).

---

## Languages

- **teradef.com tools:** English, Español, Français, العربية, Português, हिन्दी
- **CyberTalk:** English, Español, Français, العربية, Português, हिन्दी, Bahasa Indonesia, Kiswahili, বাংলা, اردو
- **Country guides:** written in the local language where people search (for example Bahasa Indonesia and Brazilian Portuguese)

## Privacy, in plain words

- **No account needed** to use the tools on teradef.com. CyberTalk asks for an email only to post, and stores it as a scrambled fingerprint.
- **No ads, no advertising trackers, no selling data.** Visits are counted with cookie-free, privacy-friendly counters (Cloudflare Web Analytics and Plausible).
- **The AI tools** send your text to the AI provider to write the answer. TeraDef does not store it.
- **Breach Check** sends your email to Have I Been Pwned over HTTPS and does not log it.

Full details: [Privacy policy](https://www.teradef.com/privacy) · [CyberTalk transparency](https://community.teradef.com/transparency)

## How it's built (high level)

- A fast static website with a few serverless functions, hosted on Vercel.
- AI guidance from Anthropic's Claude models, with instructions written to give safe, practical steps rather than technical jargon.
- Public data sources: the [CISA Known Exploited Vulnerabilities catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [FIRST EPSS](https://www.first.org/epss/) scores, [No More Ransom](https://www.nomoreransom.org/), [Have I Been Pwned](https://haveibeenpwned.com/), and official police, CERT and regulator websites for the hotline directory.

Public feeds you can use: see [docs/FEEDS.md](docs/FEEDS.md).

## Get alerts

- **Telegram:** [t.me/teradef_alerts](https://t.me/teradef_alerts), one short alert when attackers start exploiting new flaws
- **Facebook:** [facebook.com/teradef](https://www.facebook.com/teradef)
- **X:** [@teradefglobal](https://x.com/teradefglobal)
- **RSS:** [Threat Desk feed](https://www.teradef.com/threats/feed.xml) · [Blog feed](https://www.teradef.com/blog/feed.xml)

---

## Help TeraDef

- **Found wrong information** (a hotline number that changed, an outdated step)? [Open an issue](https://github.com/TeraDef/TeraDef/issues/new/choose). Correct information saves people money.
- **Speak a language we cover?** Help us check translations. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Share it** with someone who runs a clinic, school, NGO or small business.
- **Support the running costs** on [Ko-fi](https://ko-fi.com/teradef).

## Security

Found a vulnerability in teradef.com or CyberTalk? Please **do not open a public issue**. Follow the [Security Policy](SECURITY.md) and email **security@teradef.com**.

If you've been hacked or scammed (rather than finding a flaw in TeraDef), go to [www.teradef.com](https://www.teradef.com) or [CyberTalk](https://community.teradef.com/talk) for help.

## More

- [Roadmap](ROADMAP.md)
- [FAQ](docs/FAQ.md)
- [Contributing](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## License

The documentation in this repository is released under the [MIT License](LICENSE).

## Built by

**[Chintan Tailor](https://github.com/chintanpage)**, SOC analyst, with the help of everyone who reports scams, corrects information and shares TeraDef.

*Nobody should face a cyberattack alone.*
