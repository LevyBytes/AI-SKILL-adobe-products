# Adobe Products Agent Skill

![Adobe Products agent skill: Creative Workflows, Scripting + Plugins, Cloud + APIs](.github/readme-banner.svg)

Gives Claude Code, Codex and other coding agents the documentation for eleven Adobe product areas, from desktop workflows to ExtendScript, UXP, plug-in SDKs and cloud APIs, so they can check object models, method arguments and host requirements before they write a script or explain a workflow.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

### Quick install

This needs [Node.js](https://nodejs.org/en/download) 22.20 or newer and [Git](https://git-scm.com/downloads), and uses the open source [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add LevyBytes/AI-SKILL-adobe-products
```

It asks which of your agents should get the skill, and whether to install it for the current project or your whole account. The CLI sends anonymous usage data to [skills.sh](https://www.skills.sh/), such as the repository, the skill and the agents you chose, and asks it for the skill's security audit results. Setting `DISABLE_TELEMETRY=1` turns off both.

### One copy for every agent

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\adobe-products` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `adobe-products`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-adobe-products "$env:DEVSKILLS\adobe-products"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill adobe-products --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\adobe-products" -Target "$env:DEVSKILLS\adobe-products"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\adobe-products" -Target "$env:DEVSKILLS\adobe-products"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/adobe-products` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `adobe-products`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-adobe-products "$DEVSKILLS/adobe-products"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill adobe-products --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/adobe-products" ~/.claude/skills/adobe-products
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/adobe-products" ~/.agents/skills/adobe-products
```

</details>

## Supported agents

This is a standard [Agent Skills](https://agentskills.io/) folder. The shared copy above is linked into both folders in this table, so every agent listed can find it.

| Agent | Loads the skill from | Name for `npx skills add --agent` |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` | `claude-code` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` | `codex` |
| [Google Antigravity](https://antigravity.google/docs/skills) app and CLI | `~/.agents/skills` | `antigravity-cli` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` | `github-copilot` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` | `cursor` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` | `pi` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` | none of its own; installing for `codex` fills the folder it reads |

The standalone Antigravity IDE is not in the table, because the shared copy does not reach it: it loads skills for your whole account from `~/.gemini/config/skills`. To install it there, add `--agent antigravity --global` to the quick install command.

The skill is used with Claude Code and Codex. For the other agents, the folder comes from each agent's own documentation, and the skill has not been tried in them yet.

## Use

Ask your agent about an Adobe product as usual; it loads the skill when a task matches. You can also call it by name with `/adobe-products` in Claude Code or `$adobe-products` in Codex.

- "Which arguments does `doc.addField` take in Acrobat JavaScript?"
- "Which InDesign `TextFrame` property returns the next frame in a thread?"
- "How does `batchPlay` work in a Photoshop UXP plugin?"
- "What do the two numbers in the After Effects `wiggle` expression control?"

## Products

The skill holds 80,907 reference pages across eleven product areas. Each product index notes its host, platform, runtime and version requirements, since desktop scripting, UXP and cloud APIs can expose different operations within one product.

### Acrobat: PDF workflows, Acrobat JavaScript and PDF Services API

[Acrobat](references/acrobat/README.md) covers creating, editing, reviewing, signing and securing PDFs on desktop, web and mobile. Its 4,836 pages include 1,496 on Acrobat JavaScript scripting, 1,146 on the PDF Services API, 197 on the PDF Embed API, 138 on the Document Generation API, 148 on Acrobat AI workflows and 112 on application integrations.

### After Effects: compositing, expressions, scripting and the C++ plug-in SDK

[After Effects](references/after-effects/README.md) covers compositions, layers, animation, expressions, tracking, keying, effects, 3D and rendering. Its 5,665 pages include 2,602 on desktop workflows, 2,036 on the C++ plug-in SDK and 1,025 on ExtendScript scripting objects.

### Audition: audio recording, restoration and mixing

[Audition](references/audition/README.md) covers recording, Waveform editing, Multitrack mixing, restoration, effects, audio analysis and podcast production in 570 pages.

### Firefly: generative image, vector, audio and video, and Firefly APIs

[Firefly](references/firefly/README.md) covers image, vector, audio and video generation and editing, Boards, the video editor, custom models and enterprise features. Its 1,136 pages include 872 on web workflows and 250 on the cloud service APIs, alongside 34 Node.js and Python API examples.

### Illustrator: vector artwork, Illustrator scripting and cloud automation

[Illustrator](references/illustrator/README.md) covers paths, shapes, typography, color, artboards, layers, effects and generative artwork. Its 4,224 pages include 2,696 on scripting, 1,460 on desktop workflows and 66 on cloud service APIs.

### InCopy: editorial stories, assignments and InDesign collaboration

[InCopy](references/incopy/README.md) covers managed stories and assignments, collaboration with InDesign, copy editing, tracked changes and notes in 977 pages.

### InDesign: page layout, the InDesign scripting object model and UXP

[InDesign](references/indesign/README.md) covers page layout, documents and books, typography, tables, interactive documents and publishing. Its 33,857 pages include 30,331 on the document object model used by scripts, 2,651 on desktop workflows and 873 on UXP plugins and APIs.

### Media Encoder: encoding queues, presets and scripting

[Media Encoder](references/media-encoder/README.md) covers queues, presets, watch folders, formats, export settings and publishing destinations. Its 311 pages include 222 on desktop workflows and 82 on scripting, alongside 2 automation scripts.

### Photoshop: image editing, UXP plugins and Photoshop cloud APIs

[Photoshop](references/photoshop/README.md) covers layers, selections, masks, color, typography, filters, automation and export. Its 4,738 pages include 1,955 on UXP plugins and APIs, 1,434 on cloud service APIs, 1,206 on desktop workflows and 141 on plug-in samples.

### Premiere Pro: video editing, UXP, scripting and plug-in samples

[Premiere Pro](references/premiere-pro/README.md) covers timelines, media and proxies, text-based editing, captions, audio mixing, effects and export. Its 4,880 pages include 2,513 on desktop workflows, 1,925 on UXP plugins and APIs, 400 on scripting and 40 on plug-in samples.

### Shared Adobe platform: ExtendScript, ScriptUI and CEP extensions

[Shared Adobe platform](references/common-platform/README.md) covers the developer APIs that several Adobe apps share: ExtendScript, ScriptUI, BridgeTalk, Socket, ExternalObject and XMPScript, plus CEP extensions. Its 19,713 pages include 1,153 on scripting, 833 on CEP and 17,725 on separately attributed community type declarations.

## Open source creative apps

If you support open source software, look at the [ArtCraft](https://getartcraft.com/) apps and consider contributing to them. Each is written from scratch in Rust, and several cover the same ground as products in this skill. Contributors can use this skill to check how Adobe documents the feature they are working on.

| Adobe product | ArtCraft repository |
| --- | --- |
| Photoshop | [PhotoCraft](https://github.com/storytold/photocraft): image editing |
| Illustrator | [VectorCraft](https://github.com/storytold/vectorcraft): vector illustration |
| InDesign and InCopy | [DesignCraft](https://github.com/storytold/designcraft): page layout and publishing |
| Premiere Pro | [FilmCraft](https://github.com/storytold/filmcraft): video editing, color and sound |
| After Effects | [EffectCraft](https://github.com/storytold/effectcraft): motion graphics and visual effects |
| Audition | [SoundCraft](https://github.com/storytold/soundcraft): recording, editing and mixing audio |
| Acrobat | [PdfCraft](https://github.com/storytold/pdfcraft): PDF reading and editing |

Their shared [craft-libs](https://github.com/storytold/craft-libs) read Adobe formats such as PSD, IDML and After Effects projects.

## When agents load this skill

Use when a task needs Adobe product documentation, workflows, scripting, plugins, SDKs or service APIs for Acrobat, Photoshop, Illustrator, InDesign, InCopy, Premiere Pro, After Effects, Audition, Media Encoder, Firefly, or shared CEP, ExtendScript and ScriptUI. Not for other creative software or generic image or PDF tasks without an Adobe product.

## The work behind the references

Desktop help and developer material are interpreted into product-owned reference trees, with focused catalogs and descriptive filenames. Source review and repair addressed identified code, literal, prerequisite and routing defects while preserving API identifiers, host conditions and source-specific notices.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a page that is wrong or out of date and the Adobe documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://developer.adobe.com/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
