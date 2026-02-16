# Doctor Strange

A MUGEN fighting game character based on **Doctor Stephen Strange**, the Marvel Comics Sorcerer Supreme.

---

## Character Introduction

**Doctor Strange** (Dr. Steven Strange) is a Marvel Comics superhero who serves as the Earth's Sorcerer Supreme. Once a brilliant but arrogant neurosurgeon, a car accident destroyed his hands and ended his career. In search of a cure, he traveled to the Himalayas and found the Ancient One, who taught him the mystic arts. Strange became a master of magic, defending Earth from mystical and dimensional threats.

This character is a MUGEN implementation built on the **Super Marvel vs. Capcom - Eternity of Heroes** template, featuring Doctor Strange's iconic spells, enchantments, and dimensional powers.

---

## Original Creator

| Role | Creator |
|------|---------|
| Sprites | Angelus Silverhead, Volzilla, Arkady |
| Smart Palette | Arkady |
| Sounds | Arkady |
| Coding | Arkady |
| Effects | Volzilla |
| AI | Volzilla |

**Version:** 0.85 | **Release Date:** November 19, 2014

For full credits, changelog, and creator notes, see [docs/log.md](docs/log.md).

---

## Character Storyline (Marvel Comics)

Doctor Stephen Strange was a world-renowned neurosurgeon whose arrogance and greed defined his early life. A devastating car crash left his hands permanently damaged, ending his surgical career. Desperate for a cure, he exhausted his fortune and traveled to Tibet, where he encountered the Ancient One. Though initially skeptical, Strange proved his worth by defending the Ancient One from the dark sorcerer Baron Mordo. Under the Ancient One's tutelage, Strange mastered the mystic arts and became the Sorcerer Supreme—Earth's primary defender against supernatural and dimensional threats.

Strange wields artifacts such as the **Eye of Agamotto** (revelation and truth), the **Cloak of Levitation**, and the **Vishanti** spells. He draws power from entities like Agamotto, Oshtur, and Hoggoth, and commands spells from dimensions such as the Faltine (flames), Denak (daggers), and Balthakk (bolts). His role as Sorcerer Supreme places him at the center of conflicts involving Dormammu, Mordo, and other mystical adversaries.

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [docs/log.md](docs/log.md) | Creator credits, version history, changelog, and creator notes |
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Translation reference for non-English terms (e.g., Spanish "agachado") |
| [docs/system-architecture.md](docs/system-architecture.md) | Detailed system architecture for fight mode, skills, and animations |

---

## System Architecture Overview

### Fight Mode & State Structure

The character uses a **Marvel vs. Capcom–style** 6-button layout (LP/MP/HP, LK/MK/HK) with the following state ranges:

| State Range | Category | Description |
|-------------|----------|-------------|
| 0–52 | Common (common1.cns) | Stand, crouch, walk, jump, run |
| 100–106 | Movement | Run forward, run back, land |
| 120–155 | Guard | Stand/crouch/air guard, guard hit |
| 180–195 | Win/Intro | Win poses, introductions, taunt |
| 200–450 | Standing/Crouching Normals | LP/MP/HP, LK/MK/HK (stand + crouch) |
| 600–650 | Air Normals | Aerial attacks |
| 800–821 | Throw | Normal throw, throw hit |
| 1000–1040 | Moon Beam (Munnipoor's Maze) | D, DF, F + P (ground/air) |
| 1100–1120 | Mystic Sword | F, D, DF + A/B/C |
| 1200–1221 | Eye of Agamotto | D, DB, B + X/Y/Z |
| 1300–1320 | Projectiles | Flames, Daggers, Bolts |
| 1400–1403 | Illusion | D, DF, F or D, DB, B + K |
| 1500–1520 | Teleport | B, D, DB + A/B/C |
| 3000–3314 | Hypers | Mystic Maelstrom, Spells of Vishanti, Conjurer's Cone, Enchantments |
| 6300–6350 | Guard Push | Stand/crouch/air guard push |
| 7000–7002 | Super Jump | D, U |
| 2000–2015 | Flight Mode (Flight.st) | Astral form, flight attacks |

### Special Moves & State Mapping

| Move | Command | State(s) | Notes |
|------|---------|----------|-------|
| Munnipoor's Maze | D, DF, F + P | 1000, 1040 | Green beam, ground/air |
| Eye of Agamotto | D, DB, B + P | 1200–1220 | X/Y/Z variants |
| Mystic Sword | F, D, DF + K | 1100–1120 | A/B/C variants |
| Flames of the Faultine | F, D, DF + LP | 1300 | Projectile |
| Daggers of Denak | F, D, DF + MP | 1310 | Projectile |
| Bolts of Balthakk | F, D, DF + HP | 1320 | Projectile |
| Teleport | B, D, DB + K | 1500–1520 | A/B/C positions |
| Illusion | D, DB, B + K | 1400, 1403 | Forward/backward |

### Hyper Moves

| Hyper | Command | State(s) | Description |
|-------|---------|----------|-------------|
| Mystic Maelstrom | D, DF, F + PP | 3000–3001 | Screen-wide energy blast |
| Spells of Vishanti | D, DB, B + PP | 3099–3314 | Counter hyper, random Vishanti spell |
| Conjurer's Cone | D, DF, F + KK | 3200–32027 | Dimensional cone attack |
| Enchantments | D, DB, B + KK | 3300–33114 | Random enchantment (Cyttorak, Hoggoth, Seraphim, etc.) |

### Animation & Counter-Party Mapping

- **Projectile IDs:** 1000–1020 (Moon Beam), 1200–1220 (Eye of Agamotto), 1301–1321 (Flames/Daggers/Bolts)
- **Helper IDs:** 1030–1050 (Mystic Sword helpers), 3001 (Maelstrom blast), 31001 (Magic Ground), 40001–40004 (Hyper helpers)
- **Explod IDs:** 3003, 3304, 3360, 4017, 4018, 4031, 4038, etc.
- **Flight Mode:** States 2000–2015 in `Flight.st`; Astral form attacks map to helpers (Watoomb, Oshur, Cyndriarr, Cinnibus, Ikthalon, Morpheus)

### File Structure

| File | Purpose |
|------|---------|
| `DoctorStrange.def` | Character definition, palettes, sprites, sounds |
| `DoctorStrange.cns` | Main state controller, normals, specials, hypers |
| `DoctorStrange.cmd` | Command bindings, AI logic |
| `DoctorStrange.air` | Animation definitions |
| `common1.cns` | Shared states (stand, crouch, jump, guard, hit) |
| `Flight.st` | Flight mode states (2000–2015) |

For a detailed breakdown of states, animations, and counter-parties, see [docs/system-architecture.md](docs/system-architecture.md).

---

## Movelist (Quick Reference)

### Specials
| Move | Command |
|------|---------|
| Munnipoor's Maze | D, DF, F + P (also in Air) |
| Eye of Agamotto | D, DB, B + P |
| Mystic Sword | F, D, DF + K |
| Flames of the Faultine | F, D, DF + LP |
| Daggers of Denak | F, D, DF + MP |
| Bolts of Balthakk | F, D, DF + HP |
| Teleport | B, D, DB + K |
| Illusion | D, DF, F + K or D, DB, B + K |

### Hypers
| Move | Command |
|------|---------|
| Mystic Maelstrom | D, DF, F + PP |
| Spells of Vishanti | D, DB, B + PP |
| The Conjurer's Cone | D, DF, F + KK |
| Enchantments | D, DB, B + KK |

---

## License

**Creative Circle License**

This character is an edition/derivative work based on the original creation by Arkady, Angelus Silverhead, and Volzilla. It is released under a creative circle license that permits:

- **Free use** in MUGEN and compatible fighting game engines
- **Modification** for personal or non-commercial projects
- **Distribution** with proper attribution to the original authors

**You must:**
- Credit the original creators (Arkady, Angelus Silverhead, Volzilla) in any distribution or derivative work
- Retain this README and the [docs/log.md](docs/log.md) credits when sharing the character

**Commercial use** may require additional permission from the original authors.

---

*Doctor Strange and related characters are © Marvel Comics. This MUGEN character is a fan-made creation and is not officially affiliated with Marvel.*
