# Foundry Character Viewer

A single-file, dependency-free HTML/JS viewer for D&D 5e character
exports from Foundry VTT. Open `character-viewer.html` directly in a
browser — no server, build step, or install required.

## Usage

1. Open `character-viewer.html` in a modern browser (Chrome, Edge, or
   Firefox recommended for gzip support).
2. Drag and drop a Foundry actor export (`.json` or `.json.gz`) onto
   the drop zone, or click to browse for one.
3. Browse the character across five tabs: **Abilities & Traits**,
   **Features**, **Spells**, **Inventory**, **Biography** — plus a
   **Bastion** tab when the character has Bastion data.

## Features

- Ability scores, saving throws, skills, and tool proficiencies —
  double-click to roll (d20 + modifier)
- Estimated AC and max HP when Foundry doesn't store a precomputed
  value, calculated from equipped armor / hit dice + Constitution
- Temporary HP, exhaustion, and death saves shown only when present,
  keeping the header clean for characters that don't need them
- Spell slots (including multiclass and pact magic), computed from
  class levels using the standard 5e tables
- Spells color-coded by preparation status (At Will / Innate / Always
  Prepared / Prepared / Not Prepared), each togglable via the legend,
  plus independent tri-state filters for Verbal/Somatic/Material
  components, Ritual, and Concentration
- Inventory grouped into subtabs (Weapons & Tools, Equipment &
  Containers, Consumables, Loot & Currency) with rarity, attunement,
  and currency tracking
- Unidentified items show only their generic name until you click
  "Identify Item" to reveal the true name and description
- Features grouped by category (Class Features, Feats, etc.) as
  subtabs
- Personal Details block on the Biography tab (personality trait,
  ideal, bond, flaw, and physical description)
- Rich text rendering of Foundry/D&D Beyond enrichers: `&Reference`
  condition/ability chips, `[[/r]]` and `[[/damage]]` clickable dice
  rolls, `[[/save]]`/`[[/check]]` DC chips, bare `[[formula]]`
  expressions, and `@creature`/`@item`/`@spell`/`@UUID`/`@Embed`
  compendium references
- Clickable inline dice/damage rolls inside descriptions

## Development

This project is developed iteratively with Claude.
