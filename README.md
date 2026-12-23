<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="USD Cognitive Substrate" width="480">
  </picture>
</p>

# Claude's instructions, built from layers.

Write rules for Claude as separate USD layers. The converter stacks them into one `CLAUDE.md`, and the stronger layer wins.

<br>

<a href="#01-preview"><img src="assets/readme/preview-the-output.svg" alt="Preview the output" height="64"></a>

<sub>v7.1.0 specification · Needs Python 3. Nothing else to install.</sub>

<br>

> [!WARNING]
> **The converter replaces `~/.claude/CLAUDE.md`.** It saves a copy of yours beside it first. Add `--dry-run` to look without writing anything, with or without `--watch`.

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Preview](#01-preview)** | See the result without changing anything |
| **[02 Write it](#02-write-it)** | Write it for real |
| **[03 How it works](#03-how-it-works)** | Understand the layers |
| **[04 Evidence](#04-evidence)** | Know what has been tested |
| **[05 Reference](#05-reference)** | Read the papers and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Preview

**1. Get it**

```bash
git clone https://github.com/JosephOIbrahim/usd-cognitive-substrate_injection.git
cd usd-cognitive-substrate_injection
```

<br>

**2. Copy the layers to where the converter looks**

```bash
mkdir -p ~/.claude
cp -r cognitive_substrate ~/.claude/
```

If you already have a `~/.claude/cognitive_substrate` folder, back it up first. This replaces files with the same names.

On Windows, use Git Bash for this step.

<br>

**3. Look at the result**

```bash
cd ~/.claude/cognitive_substrate
python converter.py --dry-run
```

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Write it

**Your old file is kept.** Before it writes, the converter copies your current `CLAUDE.md` to `~/.claude/CLAUDE.backup-<date>-<time>.md`. It skips the copy when nothing would change, or when `--watch` is replacing a file it wrote itself. To undo, copy the backup over `CLAUDE.md`.

<br>

| Command | What it does |
|:---|:---|
| **`python converter.py --diff`** | Shows what would change |
| **`python converter.py`** | Writes `~/.claude/CLAUDE.md` |
| **`python converter.py --watch`** | Writes it now, and again when a layer changes |
| **`python converter.py --list-profiles`** | Lists the injection profiles |

<br>

**Keep your own notes** in `~/.claude/CLAUDE_manual.md`. The converter adds them each time it runs. After you change them, run it again.

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 How it works

```mermaid
flowchart TD
    accTitle: How layers become one file
    accDescr: You write layers. The converter reads them, lets the stronger layer win, and writes one CLAUDE.md. Claude reads it.
    A["You write<br/>layers"] --> B["Layers<br/>read"]
    B --> C["Stronger<br/>one wins"]
    C --> D["One file<br/>written"]
    D --> E["Claude<br/>reads it"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is the converter. Gray is you and Claude.</sub>

<br>

The idea comes from film. Many artists change the same 3D scene, and USD has fixed rules for whose change wins.

<br>

| Layer | What it holds |
|:---|:---|
| **[Core](cognitive_substrate/core_substrate_v7.usda)** | The base rules. Weakest |
| **[DeepSeek graft](cognitive_substrate/grafts/graft_deepseek_v32.usda)** | Patterns from the DeepSeek-V3.2 paper |
| **[Injection graft](cognitive_substrate/grafts/graft_digital_injection.usda)** | Profiles that turn exploration up or down |

<br>

**To add your own,** copy [the template](cognitive_substrate/grafts/graft_template.usda), then list it in [the root file](cognitive_substrate/cognitive_substrate_root.usda).

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Evidence

**This repo holds the design and the converter.** It has no tests of its own.

The accuracy, speed and repeatability figures in the papers come from [Orchestra](https://github.com/JosephOIbrahim/Orchestra), the working version of the design. They can't be repeated from this repo.

<br>

**[Report a problem](https://github.com/JosephOIbrahim/usd-cognitive-substrate_injection/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | The whole overview, with figures and theory |
| **[Specification](USD_COGNITIVE_SUBSTRATE.md)** | The complete design |
| **[Batch invariance](COGNITIVE_BATCH_INVARIANCE.md)** | What v7.1.0 added |
| **[Determinism](DETERMINISM.md)** | Why the same input gives the same output |
| **[Learning](BCM_LEARNING.md)** | How it adapts within limits |
| **[Persistent state](PERSISTENT_STATE_HYPOTHESIS.md)** | The theory behind it |

<br>

### Cite it

Ibrahim, Joseph O. *USD Cognitive Substrate*, 2026. [doi:10.5281/zenodo.18332346](https://doi.org/10.5281/zenodo.18332346)

### License

[MIT](LICENSE).

### Credits

[Pixar USD](https://graphics.pixar.com/usd/) for the layering rules, [Thinking Machines](https://thinkingmachines.ai/) for work on repeatable results, and [Context-Engineering](https://github.com/davidkimai/Context-Engineering), which the core layer is adapted from.
