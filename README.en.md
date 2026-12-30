<p align="center"><a href="README.md">Русский</a> · <b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ca.md">Català</a></p>

<div align="center">

<a href="https://startupvisa.barcelona/"><img src="https://startupvisa.barcelona/brand/logo-96.webp" width="72" height="72" alt="startupvisa.barcelona"></a>

# Register as autónomo in Spain

A skill for ChatGPT, Claude and Codex by [startupvisa.barcelona](https://startupvisa.barcelona/).<br>
An assistant with browser control opens the portals, fills in the drafts and takes each form to the final review. You review and sign.

### [Open ChatGPT with the prompt](https://chatgpt.com/?q=Help%20me%20register%20as%20aut%C3%B3nomo%20in%20Spain.%20Use%20the%20skill%20in%20the%20repository%20and%20read%20SKILL.md%20and%20the%20relevant%20references.%20Use%20browser%20control%20or%20Computer%20Use%20to%20open%20the%20official%20portals%2C%20fill%20in%20drafts%2C%20and%20work%20through%20the%20steps%20independently.%20Ask%20me%20only%20about%20details%20that%20matter%20for%20my%20registration.%20Pause%20at%20the%20final%20review%20before%20signing%20or%20submitting%20each%20form.%20I%27ll%20review%20and%20sign.%0A%0Ahttps%3A%2F%2Fgithub.com%2Fdenya%2Fspain-autonomo-alta)

[Guide in English](https://startupvisa.barcelona/digital-nomad/autonomo-registration) · [Video](https://www.youtube.com/watch?v=R_SPlX_21JM) · [Short video](https://www.youtube.com/shorts/KnVH3b8L-xY) · [All videos](https://www.youtube.com/playlist?list=PLLeBWajSeh9E)

<a href="https://www.youtube.com/watch?v=R_SPlX_21JM"><img src="https://i.ytimg.com/vi/R_SPlX_21JM/maxresdefault.jpg" width="720" alt="Video: how to register as autónomo in Spain after Digital Nomad approval, 2027"></a>

</div>

## Start

The button above opens ChatGPT with the prompt ready. In Claude in Chrome, Cowork, Codex or another assistant with Computer Use, paste the same prompt yourself:

```text
Help me register as autónomo in Spain. Use the skill in the repository and read SKILL.md and the relevant references. Use browser control or Computer Use to open the official portals, fill in drafts, and work through the steps independently. Ask me only about details that matter for my registration. Pause at the final review before signing or submitting each form. I'll review and sign.

https://github.com/denya/spain-autonomo-alta
```

Start an assistant that can control a browser: the prompt does not turn that mode on. For a chat that cannot read GitHub, attach the [ZIP](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.zip) or the [single TXT file](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.txt) to your message.

## Who does what

| Who | What they do |
| --- | --- |
| **The assistant** | Opens the official AEAT and Importass pages, fills in the drafts of Modelo 036 and the RETA registration, and checks the result |
| **It asks** | Only what matters for your registration: what you do, for whom, in which province and from what date |
| **It stops** | At the final review, before each form is signed and submitted |
| **You** | Sign in to the portals, enter your personal details and IBAN, review, sign and submit |

The assistant sees the contents of the tab it controls.

## What you get

1. **NUSS**, if you do not have a Social Security number yet.
2. **Modelo 036** at AEAT through Censos WEB: IAE, IVA, IRPF, the receipt and ROI status when you need it.
3. **RETA registration** through Importass: CNAE, contribution base, tarifa plana, mutua and the registration decision.

The skill also checks the PDF of a draft or filed 036 and answers questions about the fields. It does not cover setting up an SL, quarterly returns or bookkeeping.

## Guides and videos

| Language | Guide | Video | Shorts |
| --- | --- | --- | --- |
| English | [startupvisa.barcelona](https://startupvisa.barcelona/digital-nomad/autonomo-registration) | [Watch](https://www.youtube.com/watch?v=R_SPlX_21JM) | [Short](https://www.youtube.com/shorts/KnVH3b8L-xY) |
| Español | [startupvisa.barcelona/es](https://startupvisa.barcelona/es/digital-nomad/autonomo-registration) | [Ver](https://www.youtube.com/watch?v=w7D51N3AeHI) | [Short](https://www.youtube.com/shorts/twml7BSxKEg) |
| Русский | [startupvisa.barcelona/ru](https://startupvisa.barcelona/ru/digital-nomad/autonomo-registration) | [Смотреть](https://www.youtube.com/watch?v=i5dSg-8p4y4) | [Коротко](https://www.youtube.com/shorts/A-T5VU2OXKc) |

All the videos are in the [YouTube playlist](https://www.youtube.com/playlist?list=PLLeBWajSeh9E).

## Install

You do not need to install anything to start from the link. To keep the skill at hand:

```bash
# Codex
git clone https://github.com/denya/spain-autonomo-alta ~/.agents/skills/spain-autonomo-alta

# Claude Code
git clone https://github.com/denya/spain-autonomo-alta ~/.claude/skills/spain-autonomo-alta
```

In Codex call it as `$spain-autonomo-alta`, in Claude Code as `/spain-autonomo-alta`. For a chat without GitHub access, download the [ZIP](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.zip) or [TXT](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.txt) from the [latest release](https://github.com/denya/spain-autonomo-alta/releases/latest).

## What's inside

| File | What it is for |
| --- | --- |
| [SKILL.md](SKILL.md) | Where to start and how to guide the applicant |
| [references/browser.md](references/browser.md) | Browser work: what the assistant fills in and where you take control |
| [references/alta-autonomo.md](references/alta-autonomo.md) | Field reference for the 036 and RETA with links to AEAT and Seguridad Social |

The skill files are in English. The assistant answers in your language.

---

<div align="center">

<a href="https://startupvisa.barcelona/"><img src="https://startupvisa.barcelona/brand/logo-96.webp" width="40" height="40" alt="startupvisa.barcelona"></a>

**[startupvisa.barcelona](https://startupvisa.barcelona/)**<br>
Relocation consultancy for Spanish residency permits: Digital Nomad, Startup and family.

[English](https://startupvisa.barcelona/) · [Español](https://startupvisa.barcelona/es) · [Русский](https://startupvisa.barcelona/ru) · [YouTube](https://www.youtube.com/playlist?list=PLLeBWajSeh9E)

</div>
