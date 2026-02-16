# Doctor Strange - System Architecture

Detailed technical analysis of the character's fight mode, skills, animations, and counter-parties.

---

## 1. State Architecture Overview

### 1.1 State Number Ranges

| Range | Source | Description |
|-------|--------|-------------|
| -3 to 52 | common1.cns | Core movement (stand, crouch, walk, jump, run, guard) |
| 100–106 | DoctorStrange.cns | Run forward, run back, run back land |
| 130–155 | common1.cns | Guard states (stand, crouch, air) |
| 180–195 | DoctorStrange.cns | Win poses, intros, taunt |
| 200–250 | DoctorStrange.cns | Standing normals (LP/MP/HP, LK/MK/HK) |
| 400–450 | DoctorStrange.cns | Crouching normals |
| 600–650 | DoctorStrange.cns | Air normals |
| 800–821 | DoctorStrange.cns | Throw |
| 890–898 | DoctorStrange.cns | Roll / recovery |
| 1000–1040 | DoctorStrange.cns | Moon Beam (Munnipoor's Maze) |
| 1100–1120 | DoctorStrange.cns | Mystic Sword |
| 1200–1221 | DoctorStrange.cns | Eye of Agamotto |
| 1300–1320 | DoctorStrange.cns | Flames / Daggers / Bolts |
| 1400–1403 | DoctorStrange.cns | Illusion |
| 1500–1520 | DoctorStrange.cns | Teleport |
| 2000–2015 | Flight.st | Flight mode, Astral attacks |
| 3000–3314 | DoctorStrange.cns | Hypers |
| 5000–5210 | common1.cns | Hit states |
| 6300–6350 | DoctorStrange.cns | Guard push |
| 7000–7002 | DoctorStrange.cns | Super jump |
| 831–860 | DoctorStrange.cns | Lie-down recovery |
| 7695–97991 | DoctorStrange.cns | Helper/projectile states |

---

## 2. Fight Mode Analysis

### 2.1 Movement States

| State | Type | Physics | Animation | Notes |
|-------|------|---------|-----------|------|
| 0 | S | S | 0 | Stand |
| 10–12 | C/S | C/S | 10–12 | Crouch transition |
| 11 | C | C | 11 | Crouching |
| 20–21 | S | S | 20–21 | Walk fwd/back |
| 40 | S | S | 40 | Jump start |
| 45 | A | N | 44/41 | Air jump |
| 50–52 | A/S | A/S | 41–47 | Jump up, land |
| 100 | S | N | 100 | Run forward |
| 105–106 | A/S | A/S | 105–106 | Run back, land |

### 2.2 Guard States

| State | Type | Description |
|-------|------|-------------|
| 120 | U | Guard start |
| 130–131 | S/C | Stand/crouch guard |
| 132 | A | Air guard |
| 140 | U | Guard end |
| 150–155 | S/C/A | Guard hit (shake, knockback) |

---

## 3. Skills Architecture

### 3.1 Special Moves

#### Moon Beam (Munnipoor's Maze)
- **Command:** D, DF, F + P (X/Y/Z)
- **States:** 1000 (ground), 1040 (air)
- **ProjID limits:** 1000, 1010, 1020; Helper 1030–1050
- **Mechanic:** Green energy beam; blocks Mystic Sword if active

#### Eye of Agamotto
- **Command:** D, DB, B + X/Y/Z
- **States:** 1200, 1210, 1220
- **ProjID limits:** 1200–1220, 1301–1321
- **Helper:** 1201 (blast effect), 1202 (counter hit)
- **Mechanic:** Revelation beam; HitOverride for counter

#### Mystic Sword
- **Command:** F, D, DF + A/B/C
- **States:** 1100, 1110, 1120
- **ProjID limits:** 1000–1020, Helper 1030–1050
- **Mechanic:** Melee sword slash; blocks Moon Beam if active

#### Flames of the Faultine
- **Command:** F, D, DF + X
- **State:** 1300
- **ProjID limits:** 1200–1220, 1301–1321
- **Mechanic:** Fire projectile

#### Daggers of Denak
- **Command:** F, D, DF + Y
- **State:** 1310
- **ProjID limits:** Same as Flames
- **Mechanic:** Dagger projectile

#### Bolts of Balthakk
- **Command:** F, D, DF + Z
- **State:** 1320
- **ProjID limits:** Same as Flames
- **Mechanic:** Energy bolt projectile

#### Illusion
- **Command:** D, DF, F + A/B/C (IllusionA) or D, DB, B + A/B/C (IllusionB)
- **States:** 1400 (forward), 1403 (backward)
- **Mechanic:** Dash with invincibility; NotHitBy CSA, HT, NA, SA, HA, NP, SP, HP

#### Teleport
- **Command:** B, D, DB + A/B/C
- **States:** 1500, 1510, 1520
- **Mechanic:** Position-based teleport (A/B/C = different positions)

### 3.2 Hyper Moves

#### Hyper1 – Mystic Maelstrom (State 3000)
- **Command:** D, DF, F + PP/KK/XX
- **Helper:** 3001 (blast), 40001 (HSDM), 40003 (H.Port), 40004 (Player 1)
- **Explod:** 3003, 4031
- **Mechanic:** Full-screen energy blast; SuperPause, noBG/noFG

#### Hyper2 – Spells of Vishanti (State 3099)
- **Command:** D, DB, B + PP/KK/XX
- **Mechanic:** Counter hyper; transitions to 3100+; random spell selection

#### Hyper3 – Conjurer's Cone (State 3200)
- **Command:** D, DF, F + KK
- **States:** 3201, 32020–32027, 3202, 3205, 3206
- **Mechanic:** Dimensional cone; Asgard stage elements (Loganir)

#### Hyper4 – Enchantments (State 3300)
- **Command:** D, DB, B + KK
- **States:** 3305–3311 (random: Shield of Seraphim, Cyttorak, Hoggoth, etc.)
- **Spell commands:** Cinnibus, Ikthalon, Morpheus, Watoomb, Oshur, Cyndriarr (Enchantments); Cyttorak, Hoggoth, Seraphim, Astral, Valtorr, Ikonn (Vishanti)
- **Mechanic:** Random enchantment; aid attacks

### 3.3 Flight Mode (Flight.st)

| State | Description |
|-------|-------------|
| 2000 | Flight start |
| 2001 | Flight idle/movement |
| 2002 | Return to idle |
| 2005 | Run forward (in air) |
| 2006 | Dash back (in air) |
| 2010–2015 | Astral attacks (LP/MP/HP, LK/MK/HK) |

**Spell Commands in Flight:** Watoomb (LP), Oshur (MP), Cyndriarr (HP), Cinnibus (LK), Ikthalon (MK), Morpheus (HK)

---

## 4. Animations & Counter-Parties

### 4.1 Animation IDs (Key Frames)

| Anim | Usage |
|------|-------|
| 0, 5 | Stand, turn |
| 10–12 | Crouch transition |
| 20–21 | Walk |
| 40–47 | Jump |
| 100 | Run |
| 105–106 | Run back |
| 120–155 | Guard |
| 180–194 | Win, intro, taunt |
| 1000–1050 | Moon Beam, Mystic Sword |
| 1200–1202 | Eye of Agamotto |
| 1400–1401 | Illusion |
| 2000–2015 | Flight |
| 3000–3314 | Hypers |
| 5000–5210 | Hit |
| 6000 | Run dust |
| 8500 | Jump dust |
| 2222 | Run/back dash dust |

### 4.2 Projectile & Helper IDs

| ID Range | Owner | Purpose |
|----------|-------|---------|
| 1000–1020 | Moon Beam | Beam instances |
| 1030–1050 | Mystic Sword | Sword helpers |
| 1200–1220 | Eye of Agamotto | Beam instances |
| 1201–1202 | Eye of Agamotto | Blast, counter |
| 1301–1321 | Flames/Daggers/Bolts | Projectiles |
| 3001 | Mystic Maelstrom | Blast helper |
| 31001 | Spells of Vishanti | Magic ground |
| 3304 | Enchantments | Sense bar |
| 3360 | Hyper 3300 | Explod |
| 40001–40004 | Hypers | HSDM, H.Port, Player |
| 4068 | Spells of Vishanti | Large book |
| 8500–8501 | Run back | Dust |

### 4.3 Explod IDs

| ID | Usage |
|----|-------|
| 41–43 | Run forward dust |
| 183 | Win pose 3 |
| 2222 | Dash dust |
| 3003 | Maelstrom |
| 3304 | Enchantment sense bar |
| 3360 | Hyper 3300 explod |
| 4017–4018 | Sparkles, Eye effect |
| 4031 | Maelstrom explod |
| 4035 | ModifyExplod (Spells) |
| 4038 | P2 Magic Ground |
| 6000 | Run dust |
| 8500–8501 | Run back dust |

### 4.4 Sound References

| Sound | Usage |
|-------|-------|
| S1200 | Eye of Agamotto |
| S1400 | Illusion |
| S160 | Stand idle |
| S170 | Lose |
| S180 | Win poses |
| S3000 | Mystic Maelstrom |
| S3300 | Enchantments |
| S8200 | Hyper 3300 |
| S8889 | Super pause |
| 8100 | Run |
| 1000 | Hit/spark |
| 1100 | Run |
| F7 | Fall |

---

## 5. Variable Usage

| Variable | Purpose |
|----------|---------|
| var(10) | Hyper lockout |
| var(17) | After-image control |
| var(25) | Enchantment lockout |
| var(26) | Walk velocity modifier |
| var(29) | Hyper effect flag |
| var(43) | Custom state reset (9696) |
| var(50) | Global lockout (throw, etc.) |
| var(59) | AI activation |
| sysvar(0) | Ground hit frame skip (5081→5110) |
| sysvar(1) | Jump direction; fall velocity |
| sysvar(2) | Anim display (5080) |

---

## 6. AI Logic (State -1)

- **var(59):** AI active when > 0
- **Defense:** States 130–132 when opponent in air, close
- **Combo:** States 200–250 (stand), 400–450 (crouch), 600–650 (air)
- **Specials:** Mystic Sword (1100), Eye (1200–1220), Moon Beam (1000/1040), Flames/Daggers/Bolts (1300–1320), Illusion (1400/1403), Teleport (1500–1520)
- **Hypers:** 3000, 3099, 3200, 3300 based on distance, power, random
- **Throw:** State 800 when close
- **Guard Push:** State 6300 when guarding

---

## 7. File Dependencies

```
DoctorStrange.def
├── DoctorStrange.sff (sprites)
├── DoctorStrange.air (animations)
├── DoctorStrange.snd (sounds)
├── DoctorStrange.cmd
├── DoctorStrange.cns
├── common1.cns (stcommon)
└── Flight.st (st1)
```

Palettes: AvX1–AvX6, Mage, Mordo (.act)
