# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Love & Lichens 4.4** is a narrative adventure game built on **Godot 4.5 (Forward Plus)**, focused on character relationships, memory discoveries, and a lichen-themed academic setting. The player explores a college campus, interacts with NPCs, discovers memories, completes quests, and uses an in-game smartphone interface.

- **Main Scene:** `res://scenes/game.tscn`
- **Main Menu:** `res://scenes/main_menu.tscn`
- **Viewport:** 1920x1080

---

## Common GDScript Syntax Rules

These rules are critical — getting them wrong will cause runtime errors.

### Property Checking
- **Self properties:** `if property_name:` (no quotes, no `has()`)
- **Other objects:** `if "property_name" in object:`
- **Dictionary keys:** `if dict.has("key"):`
- **NEVER use:** `object.has("property_name")` — this method does not exist in GDScript
- **NEVER check** an undeclared property; it will cause an error

```gdscript
# Correct
if script_data:                          # self property
if "health" in enemy:                    # object property
if inventory.has("potion"):              # dict key

# Wrong
if object.has("property_name"):          # doesn't exist
if object.property_name:                 # may crash if undeclared
```

### Ternary Operators
```gdscript
# Correct GDScript syntax
value = true_val if condition else false_val

# Wrong (JavaScript-style)
value = condition ? true_val : false_val
```

---

## Best Practices

### Property Checking
- ✅ Use: `if "property_name" in object:` for object properties
- ✅ Use: `if property_name:` for self properties in same script
- ✅ Use: `if dict.has("key"):` for Dictionary keys
- ❌ Avoid: `if object.has("property_name"):` (doesn't exist in GDScript)

### Signal Connections
- ✅ Use: `GameState.safe_connect(signal_object, "signal_name", Callable(self, "method_name"))`
- This prevents duplicate connections and validates signals before connecting

### Debug Output
- ✅ Use: `DebugManager.print_debug(self, "_function_name", "message")`
- ✅ Use: `DebugManager.print_warning(self, "_function_name", "message")`
- ✅ Use: `DebugManager.print_error(self, "_function_name", "message")`
- This provides consistent, controllable debug output respecting both `sys_debug` and `scr_debug` settings

### Error Handling
- ✅ Use: `ErrorHandler.log_error(level, source, message)` for structured error logging
- ✅ Use: `ErrorHandler.validate_node(node, path, source)` to validate node existence
- ✅ Use: `ErrorHandler.validate_method(obj, method, source)` to validate methods
- Error levels: `ErrorHandler.ErrorLevel.INFO`, `WARNING`, `ERROR`, `CRITICAL`
- Located at: `res://scripts/tools/error_handler.gd` (class_name `ErrorHandler`)

### Path Management
- ✅ Use: `Paths.get_scene("scene_id")` instead of hardcoded paths
- ✅ Use: `Paths.get_ui("ui_id")` for UI scenes
- ✅ Use: `Paths.get_data_dir("type")` for data directories
- Prevents path duplication and makes it easier to refactor locations
- Scene IDs: `"main_menu"`, `"game"`, `"dorm_room"`, `"campus_quad"`, `"library"`, etc.

### Null Safety
- ✅ Use: `GameState.safe_get_node(from_node, path)` for critical nodes (returns warning if not found)
- ✅ Use: `GameState.safe_call_method(node, method, args)` for safe method calls with array arguments
- ✅ Use: `GameState.node_has_method(node, method)` for validation before calling
- Example: `if GameState.node_has_method(quest_system, "get_all_quests"): save_data["quests"] = GameState.safe_call_method(quest_system, "get_all_quests")`

### Save Data Migration
- ✅ New saves should include: `"save_format_version": SaveDataMigrator.CURRENT_VERSION`
- ✅ Use: `SaveDataMigrator.migrate_save_data(data)` when loading old saves
- ✅ Use: `SaveDataMigrator.validate_save_data(data)` to ensure data integrity
- **Current save format version: 2** (includes navigation fixes and pickup system data)
- `SaveDataMigrator` is in `res://scripts/tools/save_data_migrator.gd`

---

## Build/Run Commands

- **Run game:** Godot Editor → Play button or F5
- **Test specific scene:** Open scene in editor → F6
- **Export game:** Godot Editor → Project → Export

---

## Project Structure

```
Love-Lichens-4.4/
├── assets/            # Sprites, fonts, tilesets, audio
├── data/              # JSON data and dialogue files
│   ├── characters/    # Character JSON definitions
│   ├── cutscenes/     # Cutscene data files
│   ├── cutscene_registry.json
│   ├── dialogues/     # .dialogue files for Dialogue Manager addon
│   ├── generated/     # Auto-generated files (memory_tag_registry.json)
│   ├── grades/        # Academic grades data
│   ├── items/         # item_templates.json
│   ├── memories/      # Memory chain JSON files
│   └── quests/        # Quest JSON files
├── scripts/
│   ├── autoload/      # All singleton systems (see Autoload Systems below)
│   ├── combat/        # Combat system scripts
│   ├── pickups/       # pickup_item.gd
│   ├── player/        # player.gd, player_combatant.gd
│   ├── resources/     # Custom resource classes
│   ├── tools/         # Utility scripts (ErrorHandler, SaveDataMigrator, etc.)
│   ├── ui/            # UI component scripts
│   └── world/         # World/NPC/location scripts
├── scenes/
│   ├── game.tscn      # Main game scene
│   ├── main_menu.tscn
│   ├── player.tscn
│   ├── npc.tscn
│   ├── pickups/       # pickup_item.tscn
│   ├── tests/         # Test scenes
│   ├── tools/         # Tool scenes
│   ├── transitions/   # Transition scene helpers
│   ├── ui/            # UI scenes
│   └── world/         # World and location scenes
└── addons/
    ├── dialogue_manager/  # Nathan Hoad's Dialogue Manager v3.6.3
    └── sound_manager/     # Audio management addon
```

---

## Autoload Singleton Systems

All are registered in `project.godot` and located in `scripts/autoload/`. They are accessible by name globally.

| Singleton | File | Purpose |
|-----------|------|---------|
| **GameState** | `game_state.gd` | Central game state: tags, scenes visited, pickup state per scene, phone app data, memory registry |
| **GameController** | `game_controller.gd` | Central coordinator: scene transitions, pause/resume, current location, turn/day tracking |
| **DialogSystem** | `dialog_system.gd` | Dialogue orchestration via Dialogue Manager addon; character font integration; seen dialog tracking |
| **InventorySystem** | `inventory_system.gd` | Item management; loads templates from JSON; categories, tags |
| **SaveLoadSystem** | `save_load_system.gd` | Persistence: up to 5 save slots in `user://saves/save_N.json`; integrates with all systems |
| **RelationshipSystem** | `relationship_system.gd` | NPC relationship tracking with 5 levels; affinity points; key moments; flags |
| **FastTravelSystem** | `fast_travel_system.gd` | Location fast-travel unlock and navigation |
| **ItemEffectsSystem** | `item_effects_system.gd` | Item effect execution when items are used |
| **IconSystem** | `icon_system.gd` | Texture caching for item icons |
| **QuestSystem** | `quest_system.gd` | Quest lifecycle: load from JSON, track objectives, distribute rewards, chain follow-ups |
| **MemorySystem** | `memory_system.gd` | Memory chains and trigger processing; observable feature tracking |
| **LookAtSystem** | `look_at_system.gd` | Examination system; triggers memories when player looks at objects/characters |
| **TimeSystem** | `time_system.gd` | In-game time: day/month/year; 4 time-of-day periods; configurable cycle duration |
| **CutsceneManager** | `cutscene_manager.gd` | Data-driven cutscene system; spawns NPCs/props from JSON; processes movement queues |
| **NavigationManager** | `navigation_manager.gd` | Centralized pathfinding; configures NavigationAgent2D instances; caches per scene |
| **PickupSystem** | `pickup_system.gd` | Tracks pickup items across scenes; saves/restores per-scene pickup state |
| **DebugManager** | `debug_manager.gd` | Centralized debug printing; respects `sys_debug` and `scr_debug` flags |
| **Paths** | `paths.gd` | Centralized path constants for scenes, UI, and data directories |
| **CharacterFontManager** | `character_font_manager.gd` | Per-character font/color style registry; used by DialogSystem |
| **DialogMemoryExtension** | `dialog_memory_extension.gd` | Bridges DialogSystem and MemorySystem for conditional dialogue unlocks |

**Note:** `DialogueManager` (the addon) and `SoundManager` are also registered autoloads from addons.

### Key GameController Properties
- `GameController.sys_debug` — global debug flag; most scripts read this
- `GameController.current_scene_path` — path of the currently loaded scene
- `GameController.current_location` — current location ID string
- `GameController.current_turn`, `current_day`, `turns_per_day` — turn-based time tracking
- Signal: `location_changed(old_location, new_location)`
- Signal: `turn_completed`, `day_advanced`

---

## Coding Style Guidelines

### Naming Conventions
- Variables and functions: `snake_case` — `player_health`, `advance_turn()`
- Classes and nodes: `PascalCase` — `InventorySystem`, `PlayerCombatant`
- Constants: `UPPER_CASE` or `const snake_case` — `TURNS_PER_DAY`, `sys_debug`
- Signals: descriptive verb phrases — `memory_discovered`, `turn_completed`
- Private helpers: underscore prefix — `_load_memory_file()`
- Signal callbacks: `_on_` prefix — `_on_memory_chain_completed()`

### Function Structure
- **Declaration order:** properties → signals → constants → `_ready` → public methods → private methods
- **First line of every function:** `var _fname = "function_name"` (used in debug output)
- **Exception for constants:** `const _fname : String = "function_name"` for performance-sensitive functions

### Debug Pattern (Required for all scripts)
```gdscript
const scr_debug: bool = true   # Script-level debug toggle
var debug                       # Runtime flag (combines scr_debug + sys_debug)

func _ready() -> void:
    var _fname = "_ready"
    debug = scr_debug or GameController.sys_debug
    if debug: print(GameState.script_name_tag(self, _fname) + "Script initialized")
```

Always use `DebugManager` for output (respects both flags):
```gdscript
DebugManager.print_debug(self, _fname, "message")
DebugManager.print_warning(self, _fname, "warning")
DebugManager.print_error(self, _fname, "error")
```

### Type Hints
- Return type annotations on all functions: `func _ready() -> void:`
- Explicit collection typing: `var active_chains: Array[MemoryChain] = []`

---

## Core Systems — Detailed Reference

### Memory System

The memory system tracks character backstories and player discoveries.

**Key Concepts:**
- **Memory Tags:** String identifiers stored in `GameState.tags` when discovered
- **Observable Features:** Visual elements on characters (e.g., `poison_necklace`, `dusty_bracelet`) that trigger memories when examined via LookAtSystem
- **Memory Chains:** Sequential memory steps defined in `data/memories/*.json`; advance linearly as conditions are met
- **Memory Registry:** `data/generated/memory_tag_registry.json` — central index of all valid tags
- Note: `memory_tag_registry` remains in code but is not currently active as an enforced gating mechanism

**Trigger Types (enum in MemorySystem):**
- `LOOK_AT` (0) — player examines a feature
- `ITEM_ACQUIRED`, `LOCATION_VISITED`, `DIALOGUE_CHOICE`
- `QUEST_COMPLETED`, `CHARACTER_RELATIONSHIP`, `TIME_PASSED`
- `ITEM_USED`, `NPC_TALKED_TO`

**Tag Operations:**
```gdscript
GameState.has_tag("tag_name")          # Check if tag is set
GameState.add_tag("tag_name")          # Set a tag (emits tag_added signal)
GameState.remove_tag("tag_name")       # Remove a tag
GameState.is_valid_memory_tag("tag")   # Validate against registry
```

**Memory Data Format** (`data/memories/individual_memories.json`):
```json
{
  "memory_id": {
    "trigger_type": 0,
    "target_id": "object_or_feature_id",
    "unlock_tag": "memory_tag_to_set",
    "description": "What the player notices",
    "character_id": "character_id",
    "dialogue_title": "optional_dialogue_title",
    "condition_tags": ["required_tag1"]
  }
}
```

### Dialog System

- **Addon:** Nathan Hoad's Dialogue Manager v3.6.3 (`addons/dialogue_manager/`)
- **Dialogue files:** `data/dialogues/*.dialogue` — one per character plus interactable files
- **Integration:** `DialogMemoryExtension` bridges dialogue conditions to memory tags
- **Character styling:** Each character has `font_path`, `font_color`, `font_size` in their JSON; `CharacterFontManager` loads and caches these
- **Seen dialogs:** `DialogSystem` tracks previously seen dialogue titles

**Starting dialogue from GDScript:**
```gdscript
DialogSystem.start_dialogue(character_node, "dialogue_file_id", "start_title")
```

### Quest System

**Quest Data Format** (`data/quests/*.json`):
```json
{
  "id": "quest_id",
  "title": "Quest Title",
  "description": "...",
  "objectives": [
    {
      "type": "explore|talk|item|etc",
      "target": "location_id|npc_id|item_id",
      "description": "...",
      "progress": 0,
      "required": 3
    }
  ],
  "rewards": [
    {"type": "item", "id": "item_id", "amount": 1},
    {"type": "knowledge", "id": "knowledge_id"},
    {"type": "relationship", "character": "character_id", "amount": 2}
  ],
  "follow_up_quests": ["next_quest_id"],
  "auto_start_follow_ups": false,
  "completed": false
}
```

**Quest debug commands:** `debug_complete_quest_objective`, `QuestSystem.debug_quest_state()`

### Relationship System

Five relationship levels (enum `RelationshipSystem.RelationshipLevel`):
- `STRANGER` → `ACQUAINTANCE` → `FRIEND` → `CLOSE_FRIEND` → `ROMANTIC`

Each relationship tracks: numeric `affinity`, `key_moments` array, and custom `flags` dictionary.

```gdscript
RelationshipSystem.get_relationship_level("character_id")
RelationshipSystem.modify_relationship("character_id", amount)
```

### Inventory System

**Item Categories (enum):** `BOOK`, `QUEST_ITEM`, `CONSUMABLE`, `EQUIPMENT`

**Item Template Format** (`data/items/item_templates.json`):
```json
{
  "item_id": {
    "name": "Item Name",
    "description": "...",
    "category": 2,
    "image_path": "res://assets/images/items/...",
    "tags": ["lichen", "common"]
  }
}
```

### Time System

- **In-game date starts:** August 19, 2024
- **Times of day:** `MORNING`, `AFTERNOON`, `EVENING`, `NIGHT`
- **Cycle duration:** 240 real seconds per full day (configurable via `day_duration`)
- **Signals:** `time_of_day_changed`, `day_changed`, `month_changed`, `year_changed`

### Pickup System

- Pickups are tracked per scene; state persists across scene transitions
- Each pickup gets a unique auto-generated `pickup_instance_id`
- Use `PickupSystem.create_pickup_from_data(data)` to restore pickups
- Pickups must be in the `"pickup"` group and implement `get_pickup_save_data()`
- Scene-specific pickup state is part of save data (v2+)

### Navigation System

- **NavigationManager** caches `NavigationRegion2D` per scene
- **NavigationAgent2D** used by all moving characters; add to `"navigation_agents"` group
- **Click-to-Move:** Player supports right-click navigation via `navigate_on_click` flag
- **Movement markers:** Instantiated from `res://scenes/world/movement_marker.tscn`
- Agent avoidance is disabled by default; configure via `NavigationManager._configure_navigation_agent()`

```gdscript
NavigationManager.navigate_character(character_node, target_position, run)
NavigationManager.navigate_to_marker(character_node, "marker_id", run)
```

### Cutscene System

**Fully data-driven.** Cutscenes defined in JSON and registered in `data/cutscene_registry.json`.

```gdscript
CutsceneManager.start_cutscene("cutscene_id")
CutsceneManager.can_trigger_cutscene("cutscene_id")
```

Cutscene data includes: `description`, `dialog_file`, `location`, `scene_path`, `triggers[]`, `unlocks[]`, NPC spawn data, prop spawn data, movement sequences, and cutscene markers. Runtime markers are created dynamically from JSON — no hardcoding in scenes required.

### Combat System

Turn-based combat with multiple combatant types (`scripts/combat/`):
- `combatant.gd` — base class (`class_name Combatant`)
- `combatant_enemy.gd` — enemy combatant
- `construct_combatant.gd` / `construct_enemy.gd` — special construct enemy type
- `player_combatant.gd` — player in combat (extended by `player.gd`)
- `npc_combatant.gd` — NPC in combat (extended by `npc.gd`)
- `combat_manager.gd` — combat coordinator
- `combat_ui.gd` — combat interface
- `combat_initializer.gd` — combat setup and entry point

Trigger combat via `combat_trigger.gd` (Area2D-based zone) in world scenes.

---

## Scene Architecture

### World Scenes (`scenes/world/locations/`)
- `campus_quad.tscn` — Main hub
- `dorm_room.tscn` — Player's room
- `library.tscn` — Research location
- `research_lab.tscn` — Lab setting
- `old_growth_forest.tscn` — Lichen habitat
- `permaculture_garden.tscn` — Ecosystem area
- `cemetery.tscn`, `cemetery_entrance.tscn` — Exploration areas

Each location scene should include:
- `NavigationRegion2D` with a valid navigation mesh
- `SpawnPoint` nodes (via `spawn_point.gd`)
- Scene-specific setup script (e.g., `campus_quad.gd`)
- Location transition Area2D nodes (via `location_transition.gd`)

### NPC System

NPCs extend `NPCCombatant` → `NPC` class. Character properties set via `@export` in the Inspector:

```
@export var character_id: String      # Must match data/characters/*.json id
@export var character_name: String
@export var dialogue_file: String     # Path to .dialogue file
@export var initial_dialogue_title: String
@export var font_path: String
@export var font_color: Color
@export var font_size: int
```

Character JSON in `data/characters/` defines observable features, personality, relationships, and dialogue memories. Observable features are set at runtime from character JSON data.

**Character JSON Format** (`data/characters/*.json`):
```json
{
  "id": "character_id",
  "name": "Display Name",
  "description": "...",
  "portrait_path": "res://assets/...",
  "dialogue_file": "res://data/dialogues/name.dialogue",
  "character_scale": 2.537,
  "initial_dialogue_title": "start",
  "font_path": "res://assets/fonts/...",
  "font_color": "#hexcolor",
  "font_size": 4,
  "observable_features": {
    "feature_id": {
      "description": "What the player notices",
      "observed": false,
      "memory_tag": "tag_unlocked_when_seen",
      "dialogue_title": "optional_followup_title"
    }
  },
  "personality_traits": ["trait1", "trait2"],
  "interests": ["interest1"],
  "background": "Character backstory",
  "special_items": [],
  "relationships": {
    "OtherCharacter": {"type": "friend", "description": "..."}
  },
  "dialogue_memories": {
    "dialogue_title": {
      "unlock_condition": "required_tag",
      "description": "...",
      "dialogue_title": "title"
    }
  }
}
```

### Interactable Objects

- Base class: `InteractionAgent` (extends Area2D) → `Interactable`
- Add to `"interactable"` group automatically
- Configure via `@export`: `int_id`, `dis_name`, `dia_id`, `dia_tit`, `obj_type`
- Object types: Generic, NPC, Tool, Computer, Lab, Furniture
- Supports mouse hover highlighting

### Scene Transitions

`LocationTransition` (class, extends Area2D) attached to transition zones:
```gdscript
@export var target_scene: String      # .tscn file path
@export var spawn_point: String       # Spawn point ID in destination scene
@export var require_interaction: bool # Needs player to press interact
@export var require_item: String      # Optional item required to enter
@export var locked_hint: String       # Message shown when locked
```

`GameController.change_location()` handles transitions while preserving player state.

### Spawn Points

Use `spawn_point.gd` on a Node2D. Assign unique ID; referenced by `LocationTransition.spawn_point`.

---

## Phone Interface

Full-screen smartphone UI loaded via `PhoneScene.gd` / `PhoneScene.tscn`.
Controlled via `GameController.is_phone_active`.

**Phone Apps** (`scenes/ui/phone/apps/`):
| App | Status |
|-----|--------|
| `SnakeApp` | Fully implemented (playable mini-game) |
| `JournalApp` | Implemented (persistent, saveable entries) |
| `GradesApp` | Implemented (loads from `data/grades/`) |
| `CameraRollApp` | Implemented (uses `CameraRollHelper`) |
| `MessagesApp` | Under development |
| `DiscordApp` | Under development |
| `EmailApp` | Under development |
| `SocialFeedApp` | Under development |
| `SporeApp` | Under development |

Phone app data is stored in `GameState.phone_apps` dictionary and persisted in saves.
App script paths are defined in `GameState.PHONE_APP_SCRIPT_PATHS`.

---

## Data Directory Reference

| Directory/File | Purpose |
|----------------|---------|
| `data/characters/` | Per-character JSON (id, fonts, observable features, relationships) |
| `data/dialogues/` | `.dialogue` files for Dialogue Manager addon |
| `data/memories/` | Memory chain and individual memory JSON definitions |
| `data/quests/` | Quest template JSON files |
| `data/items/item_templates.json` | All item definitions |
| `data/cutscenes/` | Cutscene sequence data |
| `data/cutscene_registry.json` | Index of all cutscenes |
| `data/generated/memory_tag_registry.json` | Auto-generated registry of all memory tags |
| `data/grades/` | Academic grade data (CSV + JSON) |

---

## Input Actions (from project.godot)

| Action | Key |
|--------|-----|
| `ui_left/right/up/down` | WASD + arrow keys |
| `interact` | E |
| `save` | Ctrl+S |
| `toggle_inventory` | I |
| `toggle_quest_journal` | J |
| `mouse_interact` / `click` | Left mouse button |
| `look_at` | V |
| `jump` | Space |
| `toggle_run` | Shift (toggle) |
| `run` | Left Shift (hold) |
| `npc_jump` | 1 |

---

## Memory Management

- Free nodes with `queue_free()` rather than `free()` when removing
- Avoid circular references between autoloaded singletons
- Texture caching via `IconSystem` — use `IconSystem.get_cached_texture(item_id)`

---

## Debugging Features

- **Global debug:** `GameController.sys_debug` — set `const sys_debug: bool = true` to enable globally
- **Script debug:** `const scr_debug: bool = true` per script
- **Memory debug commands:** `memory_list`, `memory_set`, `memory_trigger` (via console)
- **Quest debug:** `debug_complete_quest_objective`, `QuestSystem.debug_quest_state()`
- **Navigation debug:** Set `scr_debug = true` in `navigation_manager.gd`
- **Cutscene debug:** `CutsceneManager.can_trigger_cutscene("id")` to check conditions
- **Memory tag validation:** `GameState.is_valid_memory_tag("tag")` validates against registry
- **Character system check:** `LookAtSystem.find_old_character_system_references()` verifies NPC setup

---

## Addons

### Dialogue Manager (Nathan Hoad, v3.6.3)
- **Autoload name:** `DialogueManager`
- **Location:** `addons/dialogue_manager/`
- **Dialogue format:** `.dialogue` files in `data/dialogues/`
- Supports conditional text, variables, responses, and custom signals
- Integrates with game tags via `DialogMemoryExtension`

### Sound Manager
- **Location:** `addons/sound_manager/`
- Handles music, SFX, and ambient sounds with audio pooling

---

## Recent Updates (as of February 2026)

- **Pickup System:** Fully implemented with per-scene state persistence and save/load integration
- **Cutscene System:** Complete data-driven approach — all cutscenes defined in JSON, no hardcoded scene setups required
- **Navigation Manager:** Dedicated singleton for pathfinding, agent configuration, and scene caching
- **Combat System:** Comprehensive turn-based combat with multiple combatant types (player, NPC, construct, enemy)
- **Save Format v2:** Adds pickup system data and navigation fixes (migration from v1 is automatic)
- **Journal App:** Persistent, saveable journal entries in phone
- **CharacterFontManager:** Per-character dialogue font styling working correctly
- **DialogMemoryExtension:** Full integration of memory tags into dialogue conditions
- **Observable features:** Memory triggers from examining character features fully operational
- **Phone interface:** Framework working; Snake app and Journal app complete; other apps under development
- **Error handling:** Structured `ErrorHandler` class with severity levels established as standard pattern
- **Poison introduction dialogue:** Added and extended
- **Cutscene NPCs:** Scaling and positioning with parent layer working
- **Quest system:** Functional end-to-end
