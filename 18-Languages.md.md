# Language Support

Arda's Sculks is available in multiple languages for players worldwide.

---

## Supported Languages

The mod currently supports **<ins>3 complete language translations</ins>**:

| Language | Code | Completion | Entries |
|----------|------|------------|---------|
| **<ins>English (US)</ins>** | `en_us` | **100%** | **473** |
| **<ins>Turkish (Türkçe)</ins>** | `tr_tr` | **100%** | **473** |
| **Portuguese (Brazil)** | `pt_br` | **99%** | **469** |

---

## Language Files

### English (US) - `en_us.json`

**Status**: Complete  
**Total Entries**: **<ins>473</ins>**  
**Maintained By**: Arda (IxraPlayer)

The primary language of the mod. All features, items, blocks, and mobs are fully translated and documented.

**Coverage**:
- All blocks and items
- All mob names and descriptions
- GUI elements
- Tooltips and descriptions
- Ability descriptions
- Book content

---

### Turkish (Türkçe) - `tr_tr.json`

**Status**: Complete  
**Total Entries**: **<ins>473</ins>**  
**Maintained By**: Arda (IxraPlayer)

Full Turkish localization created by the mod author.

**Example Translations**:

| English | Turkish |
|---------|---------|
| Sculk Skeleton | Sculk İskelet |
| Warden Armor Helmet | Warden Miğferi |
| Sculk Planks | Sculk Tahtası |
| Deep Dark Upgrade Template | Derin Karanlık Yükseltme Şablonu |
| Shadow Hunter | Gölge Avcısı |
| Radioactive Warden | Radyoaktif Warden |
| Ancient City | Antik Şehir |
| Sonic Boom | Sonik Patlama |

**Special Features**:
- Complete UI translation
- Culturally appropriate naming
- Consistent terminology
- Description translations

---

### Portuguese (Brazil) - `pt_br.json`

**Status**: Nearly Complete  
**Total Entries**: **469** (4 missing)  
**Maintained By**: Community

Brazilian Portuguese translation with **99%** completion.

**Coverage**:
- Most blocks and items
- Mob names
- GUI elements
- Tooltips

**Missing Entries**: 4 minor translations

---

## Changing Language

### In-Game

1. Launch Minecraft
2. Click **Options**
3. Click **Language**
4. Select your language:
   - **<ins>English (US)</ins>**
   - **<ins>Türkçe (Turkish)</ins>**
   - Português (Brasil)
5. Click **Done**
6. Language changes immediately

---

## Language File Structure

Each language file contains categorized translations:

### Categories

1. **Blocks** - `block.sculks_of_arda.*`
   - All block names
   - Block descriptions
   - Special properties

2. **Items** - `item.sculks_of_arda.*`
   - Tool names
   - Weapon names
   - Armor pieces
   - Materials
   - Consumables
   - Spawn eggs

3. **Entities** - `entity.sculks_of_arda.*`
   - Mob names
   - Boss names
   - Passive creatures

4. **Biomes** - `biome.sculks_of_arda.*`
   - Biome names
   - Area descriptions

5. **GUI** - `gui.sculks_of_arda.*`
   - Menu text
   - Button labels
   - Screen titles
   - Tooltips

6. **Keybinds** - `key.sculks_of_arda.*`
   - Ability keybinds
   - Control names

7. **Item Groups** - `item_group.sculks_of_arda.*`
   - Creative tab names
   - Category labels

---

## Translation Coverage Details

### Turkish Translation Highlights

**Blocks**:
```json
"Sculk Chest" → "Sculk Sandığı"
"Warden Bone Block" → "Warden Kemik Bloğu"
"Ancient Granite" → "Antik Granit"
"Radioactive Sculk" → "Radyoaktif Sculk"
```

**Items**:
```json
"Sculkerite Sword" → "Sculkerite Kılıcı"
"Golden Sculk Arms" → "Altın Sculk Kolları"
"Molten Sculk Bucket" → "Sculk Sıvısı Kovası"
"Sweet Pale Cake" → "Tatlı Soluk Pasta"
```

**Mobs**:
```json
"Shadow Hunter" → "Gölge Avcısı"
"Sculk Enderman" → "Sculk Enderman"
"Radioactive Warden" → "Radyoaktif Warden"
"Agile Slime" → "Çevik Slime"
```

**Abilities**:
```json
"Sonic Boom" → "Sonik Patlama"
"Warden Feelings" → "Warden Hisleri"
"Sneaking + Keybind" → "Eğilme + Tuş"
```

---

## Book Translations

The in-game guide book is fully translated in all supported languages:

### Menu Sections (English → Turkish)

| English | Turkish |
|---------|---------|
| Read | Oku |
| Metals | Metaller |
| Mobs | Canavarlar |
| Ores | Cevherler |
| Plants | Bitkiler |
| Decorations | Dekorlar |
| Villagers | Köylüler |

### Book Content

The book includes:
- Item descriptions
- Crafting recipes
- **<ins>Mob heart counts</ins>**
- Ore locations
- Feature guides

All translated in supported languages.

---

## GUI Translations

### Experimental Screens

**English**:
```
"It is experimental, there may be errors."
"Do you still want to use it?"
"Warning!!"
"Yes"
```

**Turkish**:
```
"Deneyseldir, hatalar olabilir."
"Yine de kullanmak istiyor musunuz?"
"Uyarı!!"
"Evet"
```

### Ability Tooltips

**Warden Armor Descriptions**:

English:
```
[Sonic Boom] Sneaking + Keybind
[Warden Feelings] Sneaking + Keybind
```

Turkish:
```
[Sonik Patlama] Eğilme + Tuş
[Warden Hisleri] Eğilme + Tuş
```

---

## Language Statistics

### Total Translatable Strings

| Category | Count |
|----------|-------|
| **Blocks** | **253** |
| **Items** | **109** |
| **Entities** | **12** |
| **Biomes** | **5** |
| **GUI Elements** | **45** |
| **Descriptions** | **35** |
| **Misc** | **14** |
| **<ins>Total</ins>** | **473** |

### Completion Rates

```
English (US):    ████████████████████ 100% (473/473)
Turkish (TR):    ████████████████████ 100% (473/473)
Portuguese (BR): ███████████████████░  99% (469/473)
```

---

## Technical Information

### File Location

Language files are located at:
```
/assets/sculks_of_arda/lang/
├── en_us.json (473 entries)
├── tr_tr.json (473 entries)
└── pt_br.json (469 entries)
```

### JSON Format

```json
{
  "block.sculks_of_arda.sculk_chest": "Sculk Chest",
  "item.sculks_of_arda.sculkerite_sword": "Sculkerite Sword",
  "entity.sculks_of_arda.shadow_hunter": "Shadow Hunter"
}
```

### Language Codes

Follow Minecraft's language code system:
- `en_us` - English (United States)
- `tr_tr` - Turkish (Turkey)
- `pt_br` - Portuguese (Brazil)
- `de_de` - German (Germany)
- `es_es` - Spanish (Spain)

---

<div align="center">

**Supported Languages**: **3**  
**Total Translations**: **1,415 entries**  
**Completion**: **99.7%** average

</div>
