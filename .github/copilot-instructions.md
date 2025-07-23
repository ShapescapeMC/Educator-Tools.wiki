# Educator Tools Wiki - AI Agent Instructions

## Project Overview

This is the **wiki repository** for Educator Tools, a Minecraft Education add-on that enhances classroom management. The main codebase is at `ShapescapeMC/Educator-Tools` - this repository contains only documentation.

## Architecture & Structure

### Wiki Organization

- **`Home.md`** - Main landing page with project overview
- **`_Sidebar.md`** - Navigation structure using GitHub wiki format
- **Feature Documentation**: `Usage.md`, `Installation.md`, `Letter-Blocks.md`
- **Developer Docs**: `Contributing.md`, `Advaced-Usage.md` (note: intentional typo in filename)

### Main Project Architecture (Referenced from Contributing.md)

The actual codebase uses:

- **Regolith** - Minecraft Bedrock compilation framework
- **System Template Filter by Nusiq** - Modular code architecture
- **TypeScript** - Primary development language
- **Python 3.13** + **NodeJS LTS** - Build tools
- **Source Location**: `regolith/filters_data/system_template/`

## Critical Development Workflows

### Building the Main Project

```powershell
# Method 1: PowerShell script
cd .scripts
.\build.ps1

# Method 2: Direct Regolith
cd regolith
regolith run
```

### Dependency Installation

```bash
# NodeJS dependencies
cd regolith/filters_data
npm install

# Regolith dependencies
cd regolith
regolith install-all
```

### Custom Letter Blocks Development

- Edit `regolith/filters_data/system_template/letter_blocks/_scope.json`
- Place fonts in `fonts/` subdirectory
- Place background images in `letter_blocks/` directory
- JSON structure defines letter sets with font, colors, and character mappings

## Project-Specific Conventions

### Documentation Patterns

- Use GitHub wiki linking format: `/ShapescapeMC/Educator-Tools/wiki/PageName`
- Include emoji indicators in sidebar navigation (🏡🪛🕹️🧰💁)
- Reference main repo releases at `https://github.com/ShapescapeMC/Educator-Tools/releases`

### Translation System

- Location: `regolith/filters_data/system_template/educator_tools/ui/translations`
- Copy `en_US.lang` and rename to target locale (e.g., `it_IT.lang`)
- Maintain consistency with base English strings

### Fork-Based Development

- Always fork main repository before contributing
- Keep fork synced with upstream using `git remote add upstream`
- Use descriptive commit messages and link issues in PRs

## Integration Points

### Minecraft Education Dependencies

- Requires specific Minecraft Education installation (not Windows Store version)
- Add-on distributed as `.mcaddon` files
- Resource Packs + Behavior Packs activation required
- In-game access via special toolbox item

### Core Features (for context when editing docs)

- **Teleportation System** - Teacher-controlled student movement
- **Timer Management** - Visual countdown with Boss Bar integration
- **Lock Players** - Radius-based movement restriction (Fixed/Follow modes)
- **World Settings** - Game rule management without commands
- **Letter Blocks** - Customizable educational block system

## Documentation Guidelines

When editing wiki content:

- Maintain existing navigation structure in `_Sidebar.md`
- Use consistent heading levels and formatting
- Include step-by-step instructions with numbered lists
- Reference specific file paths from main repository when relevant
- Keep installation instructions current with latest release process
- Preserve existing internal link structure using GitHub wiki format
