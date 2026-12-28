# Adobe Products Agent Skill

![Adobe Products agent skill: Creative Workflows, Scripting + Plugins, Cloud + APIs](.github/readme-banner.svg)

Adobe desktop, scripting, plug-in SDK and service API documentation, structured as 71,726 reference pages in eleven product areas for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers Acrobat, After Effects, Audition, Firefly, Illustrator, InCopy, InDesign, Media Encoder, Photoshop and Premiere Pro, from desktop workflows to scripting, plug-ins and cloud APIs. It also covers the ExtendScript, ScriptUI and CEP platform that several Adobe apps share.

## Skill Contents

Each product index notes its host, platform, runtime and version requirements, since desktop scripting, UXP and cloud APIs can expose different operations within one product.

### Acrobat: PDF workflows, Acrobat JavaScript and PDF Services API

[Acrobat](references/acrobat/README.md) covers creating, editing, reviewing, signing and securing PDFs on desktop, web and mobile. Its 3,892 pages include 1,355 on Acrobat JavaScript scripting, 821 on the PDF Services API, 177 on the PDF Embed API, 116 on the Document Generation API, 124 on Acrobat AI workflows and 87 on application integrations.

### After Effects: compositing, expressions, scripting and the C++ plug-in SDK

[After Effects](references/after-effects/README.md) covers compositions, layers, animation, expressions, tracking, keying, effects, 3D and rendering. Its 4,775 pages include 2,303 on desktop workflows, 1,618 on the C++ plug-in SDK and 854 on ExtendScript scripting objects.

### Audition: audio recording, restoration and mixing

[Audition](references/audition/README.md) covers recording, Waveform editing, Multitrack mixing, restoration, effects, audio analysis and podcast production in 479 pages.

### Firefly: generative image, vector, audio and video, and Firefly APIs

[Firefly](references/firefly/README.md) covers image, vector, audio and video generation and editing, Boards, the video editor, custom models and enterprise features. Its 878 pages include 660 on web workflows and 210 on the cloud service APIs, alongside 34 Node.js and Python API examples.

### Illustrator: vector artwork, Illustrator scripting and cloud automation

[Illustrator](references/illustrator/README.md) covers paths, shapes, typography, color, artboards, layers, effects and generative artwork. Its 3,448 pages include 2,230 on scripting, 1,161 on desktop workflows and 57 on cloud service APIs.

### InCopy: editorial stories, assignments and InDesign collaboration

[InCopy](references/incopy/README.md) covers managed stories and assignments, collaboration with InDesign, copy editing, tracked changes and notes in 881 pages.

### InDesign: page layout, the InDesign scripting object model and UXP

[InDesign](references/indesign/README.md) covers page layout, documents and books, typography, tables, interactive documents and publishing. Its 30,900 pages include 28,049 on the document object model used by scripts, 2,146 on desktop workflows and 705 on UXP plugins and APIs.

### Media Encoder: encoding queues, presets and scripting

[Media Encoder](references/media-encoder/README.md) covers queues, presets, watch folders, formats, export settings and publishing destinations. Its 252 pages include 186 on desktop workflows and 65 on scripting, alongside 2 automation scripts.

### Photoshop: image editing, UXP plugins and Photoshop cloud APIs

[Photoshop](references/photoshop/README.md) covers layers, selections, masks, color, typography, filters, automation and export. Its 3,924 pages include 1,656 on UXP plugins and APIs, 1,188 on cloud service APIs, 962 on desktop workflows and 118 on plug-in samples.

### Premiere Pro: video editing, UXP, scripting and plug-in samples

[Premiere Pro](references/premiere-pro/README.md) covers timelines, media and proxies, text-based editing, captions, audio mixing, effects and export. Its 3,976 pages include 1,982 on desktop workflows, 1,596 on UXP plugins and APIs, 363 on scripting and 35 on plug-in samples.

### Shared Adobe platform: ExtendScript, ScriptUI and CEP extensions

[Shared Adobe platform](references/common-platform/README.md) covers the developer APIs that several Adobe apps share: ExtendScript, ScriptUI, BridgeTalk, Socket, ExternalObject and XMPScript, plus CEP extensions. Its 18,320 pages include 933 on scripting, 718 on CEP and 16,669 on separately attributed community type declarations.

## Open Source Creative Apps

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

## Example Queries

- "Which arguments does `doc.addField` take in Acrobat JavaScript?"
- "Which InDesign `TextFrame` property returns the next frame in a thread?"
- "How does `batchPlay` work in a Photoshop UXP plugin?"
- "What do the two numbers in the After Effects `wiggle` expression control?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/adobe-products` in Claude Code, `$adobe-products` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-adobe-products
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-adobe-products "$env:SKILLS\adobe-products"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\adobe-products" -Target "$env:SKILLS\adobe-products"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\adobe-products" -Target "$env:SKILLS\adobe-products"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\adobe-products" -Target "$env:SKILLS\adobe-products"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\adobe-products").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\adobe-products").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\adobe-products").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-adobe-products --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-adobe-products "$SKILLS/adobe-products"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/adobe-products" ~/.claude/skills/adobe-products
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/adobe-products" ~/.agents/skills/adobe-products
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/adobe-products" ~/.gemini/config/skills/adobe-products
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/adobe-products
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/adobe-products
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/adobe-products
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://developer.adobe.com/). Report errors by opening an issue.

Adobe Products Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the Adobe Products Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
