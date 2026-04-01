# Godot Engine — Copilot Instructions

You are working in a **Godot 4.6** project using **GDScript 2.0**.
GDScript is superficially similar to Python but has many engine-specific
idioms. Do NOT use Python conventions, stdlib, or syntax that doesn't
exist in GDScript.

---

## MCP Tools Available

### Godot Docs (godot-doc-mcp)
Offline API reference generated from this project's exact Godot version.
**Always prefer these tools over guessing** when unsure about a class,
method, signal, or property.

| Tool                | Purpose                              | When to Use                                                |
| ------------------- | ------------------------------------ | ---------------------------------------------------------- |
| `godot_search`      | Semantic search across class reference | Finding API by description ("how to detect 3D collisions") |
| `godot_get_class`   | Full class documentation             | When you know the class name (`CharacterBody3D`)           |
| `godot_get_symbol`  | Method/property/signal lookup        | Quick param/return type check (`Node._ready`)              |
| `godot_list_classes` | List engine classes by prefix       | Discovering available classes (`Visu` → `VisualShader...`) |

**Workflow:** Call `godot_search` first to confirm a class/method exists,
then `godot_get_class` or `godot_get_symbol` for full details. Never
assume a method exists without checking.

### Tool Priority
1. **Check docs first** — before writing any code that uses an engine API
   you're not certain about, call `godot_search` or `godot_get_symbol` to
   confirm it exists and understand its signature.
2. **Check the project** — read existing scripts to understand patterns
   already in use before adding new code.
3. **Verify after writing** — check the diagnostics/problems panel for
   errors. The GDScript LSP (via the godot-tools extension) reports parse
   and type errors in real time when the Godot editor is running.

---

## GDScript Style

### Type Safety
Always use static typing. This improves performance, enables better LSP
completions, and catches errors at parse time.

```gdscript
# GOOD
var speed: float = 200.0
var health: int = 100
var player: CharacterBody3D
var enemies: Array[Enemy] = []
var loot_table: Dictionary[String, float] = {}

func calculate_damage(base: float, multiplier: float) -> float:
    return base * multiplier

# BAD — never do this
var speed = 200.0
var enemies = []
func calculate_damage(base, multiplier):
    return base * multiplier
```

### Naming Conventions
- `snake_case` for variables, functions, files, and folders
- `PascalCase` for classes and node names
- `SCREAMING_SNAKE_CASE` for constants and enums values
- `_leading_underscore` for private/virtual methods and variables
- Signals: past tense verb describing what happened

```gdscript
class_name PlayerController
extends CharacterBody3D

const MAX_SPEED: float = 600.0

signal health_changed(new_health: int)
signal died

var _current_health: int = 100

@export var move_speed: float = 200.0

func _physics_process(delta: float) -> void:
    pass

func take_damage(amount: int) -> void:
    _current_health -= amount
    health_changed.emit(_current_health)
    if _current_health <= 0:
        died.emit()
```

### Node References
Prefer `@onready` with unique names (`%`). Avoid long `$Path/Chains`.
Never use `get_node()` when `$` or `%` is cleaner.

```gdscript
# GOOD — unique name, set in scene with "Access as Unique Name"
@onready var health_bar: ProgressBar = %HealthBar
@onready var animation_player: AnimationPlayer = %AnimationPlayer

# ACCEPTABLE — short, stable path
@onready var sprite: Sprite2D = $Sprite2D

# BAD — fragile, breaks on scene restructure
@onready var label = $UI/VBoxContainer/MarginContainer/Label
```

### Exports
Use `@export` for inspector-configurable properties. Group related
exports with `@export_group` and `@export_subgroup`.

```gdscript
@export_group("Movement")
@export var move_speed: float = 200.0
@export var jump_force: float = 400.0
@export var gravity_scale: float = 1.0

@export_group("Combat")
@export var max_health: int = 100
@export var attack_damage: int = 10
@export var attack_range: float = 50.0
```

### Signals Over Direct Calls
Use signals for communication between siblings or upward in the tree.
Direct method calls are fine downward (parent → child) or to autoloads.

```gdscript
# GOOD — emitter doesn't know who listens
signal item_collected(item: Item)

# Connection in the parent or via editor
func _ready() -> void:
    player.item_collected.connect(_on_item_collected)

# BAD — tight coupling to sibling structure
func _ready() -> void:
    get_parent().get_node("Inventory").add_item(item)
```

---

## Code Organization

### Declaration Order in Scripts
Follow this order within a script file:

1. `class_name` and `extends`
2. Docstring (`##` comments)
3. Enums
4. Constants
5. Signals
6. `@export` variables (grouped)
7. Public variables
8. Private variables (`_prefixed`)
9. `@onready` variables
10. Built-in virtual methods (`_ready`, `_process`, `_physics_process`, etc.)
11. Public methods
12. Private methods

### File Organization
- One script per scene root (usually)
- Scenes: `res://scenes/` or `res://entities/`
- Standalone scripts/classes: `res://scripts/` or `res://classes/`
- Resources (`.tres`): `res://resources/`
- Autoloads/singletons: `res://autoloads/`
- Addons: `res://addons/`
- Art, audio, fonts: `res://assets/`

---

## Architecture

### Composition Over Deep Inheritance
Keep inheritance chains shallow. Prefer composing behavior from child
nodes or resources rather than building 5-level class hierarchies.

```gdscript
# GOOD — HitboxComponent is a reusable scene/node
# Attach to any entity that needs combat
class_name HitboxComponent
extends Area3D

signal hit(damage: int)

@export var damage: int = 10
```

### Resources for Data
Use custom `Resource` subclasses for data that's shared, serialized, or
configured in the inspector.

```gdscript
class_name WeaponData
extends Resource

@export var name: StringName
@export var damage: int = 10
@export var fire_rate: float = 0.5
@export var projectile_scene: PackedScene
```

### Autoloads Sparingly
Use autoloads only for truly global services (event bus, save system,
audio manager). Not for game state that belongs to a scene.

---

## Things to NEVER Do

- Do NOT use Python builtins (`len()`, `list()`, `dict()`, `print()` with f-strings,
  list comprehensions, `__init__`, `self`, `import`)
- Do NOT use `yield` — use `await` instead (GDScript 2.0)
- Do NOT use `.new()` on a `PackedScene` — use `.instantiate()`
- Do NOT call `get_node()` when `$` or `%` works
- Do NOT create circular dependencies between scripts
- Do NOT use `setget` — use property syntax with `set` and `get`
- Do NOT assume a method or class exists — verify with `godot_search` or
  `godot_get_symbol` first
- Do NOT mix up Godot 3.x and 4.x syntax (common mistakes: `yield` → `await`,
  `onready` → `@onready`, `export` → `@export`, `connect("signal", obj, "method")`
  → `signal.connect(method)`, `instance()` → `instantiate()`)

---

## GDScript Quick Reference

Common patterns the agent should know and use correctly:

```gdscript
# Awaiting signals
await get_tree().create_timer(1.0).timeout
var result = await some_async_function()

# Typed arrays
var items: Array[Item] = []
var scores: Array[int] = [10, 20, 30]

# Typed dictionaries (Godot 4.4+)
var stats: Dictionary[String, int] = {"hp": 100, "mp": 50}

# Lambda / callable
var my_func: Callable = func(x: int) -> int: return x * 2
enemies.sort_custom(func(a, b): return a.distance < b.distance)

# Pattern: state machine enum
enum State { IDLE, RUNNING, JUMPING, FALLING }
var _state: State = State.IDLE

# StringName for frequent comparisons
var action_name: StringName = &"jump"

# Ternary
var direction: float = -1.0 if is_flipped else 1.0

# Null-safe calls
var parent_name: String = get_parent().name if get_parent() else ""

# Super calls
func _ready() -> void:
    super()
    # additional setup

# Groups
add_to_group("enemies")
get_tree().get_nodes_in_group("enemies")
get_tree().call_group("enemies", "take_damage", 10)

# Scene instantiation
var bullet: Bullet = bullet_scene.instantiate() as Bullet
get_tree().current_scene.add_child(bullet)
bullet.global_position = muzzle.global_position
```