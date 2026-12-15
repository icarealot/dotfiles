# Unity Coding Standards

## Naming

### Assets and ScriptableObjects

Use the asset type prefix followed by a PascalCase name without spaces.

| Asset type | Prefix |
| --- | --- |
| Material | `Mat_` |
| ScriptableObject asset | `SO_` |
| Prefab | `Prefab_` |
| Scene | `Scene_` |

- Place ScriptableObject scripts in `Scripts/SO/` and append `SO` to class and file names.
- Put `CreateAssetMenu` entries under `Scriptable Object/` with a readable display name.

### Code

- Constants: `UPPER_SNAKE_CASE`.
- Private fields: `_camelCase`.
- Methods returning `IEnumerator`: prefix with `IE_`.

## Member order

Order class members as follows, with a blank line between groups. Apply the same order within nested classes.

1. Public constants
2. Private constants
3. Events
4. Properties
5. `[SerializeField]` fields
6. `readonly` fields
7. Remaining fields
8. Unity lifecycle methods (in lifecycle order)
9. Constructors, destructors, `Construct`, and `Dispose`
10. Remaining public methods
11. Remaining private methods

## C# and Unity conventions

- Declare every concrete class `sealed` unless intentionally designed for inheritance.
- Use only `public`, `protected`, and `private` access modifiers.
- Use `string.Empty` instead of `""`.
- Never use `?.`, `??`, or `??=` on Unity objects (`MonoBehaviour`, `ScriptableObject`, `Component`, etc.).

## Serialization and Inspector

- Group `[SerializeField]` fields under Inspector headers in this order, using `[Space]` between subgroups within a header:
  1. `[Header("Assets")]` — asset references
  2. `[Header("References")]` — scene or prefab objects and components
  3. `[Header("Configs")]` — settings
- Avoid calling `GetComponent` at runtime for components that can be assigned in the Inspector; serialize and assign the reference instead.
- Never use `[FormerlySerializedAs]` when renaming serialized fields. Rename the field in code and reassign its references in every affected prefab and scene.

## Prefabs and runtime object creation

- Never call `AddComponent` at runtime; attach required components in the Unity Editor.
- Place children that always exist for their parent's lifetime directly in the parent prefab or scene, and assign their `[SerializeField]` references in the Inspector.
- Use nested prefabs for reusable children that share their parent's lifetime.
- Use `Instantiate` with complete prefabs when runtime data determines instance count or when objects must be created on demand.
- Keep procedural data generation separate from GameObject creation; assign generated meshes, sprites, and textures to existing components.

## Frame loop and UI

- Keep only genuinely continuous work in `FixedUpdate`, `Update`, and `LateUpdate` (e.g., fixed-timestep simulation, per-frame visual interpolation, or polling values without a Unity event such as `Screen.safeArea`).
- Drive discrete state transitions (input callbacks, UI button actions, state-change popups, and resets) directly from events or transition calls instead of polling flags or state every frame.
- For UI Toolkit `DataBinding`, configure `BindingUpdateTrigger.OnSourceChanged` with `INotifyBindablePropertyChanged` and `[CreateProperty]` in C#, and clear bindings on unbind, instead of relying on the default `EveryUpdate` polling trigger.
- Leave prefab `On Click ()` lists empty. Serialize button fields, add `onClick` listeners in `Awake()`, and remove them in `OnDestroy()`.
- Use `SetText(...)` instead of assigning directly to TextMesh Pro's `text` property.

## Validation

- Do not add `OnValidate()` methods. Use Inspector attributes (`[Range]`, `[Min]`) for single-field config bounds instead of duplicating clamping in property getters.
- Assume `[SerializeField]` references and UXML-queried elements are validly wired; do not add null checks for missing Inspector references or UXML schema mismatches.
- Keep only guards that affect runtime logic or lifecycle (e.g., UI `Root`/`panel` readiness, screen/layout zero-size checks, gameplay/input state gates, and cross-field constraints). Do not add redundant clamps, unreachable branches, or null checks for values already guaranteed by internal callers or Unity lifecycle order (`Awake`/`OnEnable` before `OnDisable`/`OnDestroy`).
