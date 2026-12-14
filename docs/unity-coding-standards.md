# Coding Standards

## Unity asset and ScriptableObject naming

Use the asset type prefix followed by a PascalCase name without spaces.

| Asset type | Prefix |
| --- | --- |
| Material | `Mat_` |
| ScriptableObject asset | `SO_` |
| Prefab | `Prefab_` |
| Scene | `Scene_` |

- Place ScriptableObject scripts in `Scripts/SO/` and append `SO` to the class and file names.
- Put `CreateAssetMenu` entries under `Scriptable Object/`. Use a readable display name.

## Prefabs and runtime object creation

- Never call `AddComponent` at runtime. Attach required components in the Unity Editor.
- Place children that always exist for the lifetime of their parent directly in the parent prefab or scene. Assign their `[SerializeField]` references in the Inspector.
- Use nested prefabs for reusable children that share their parent's lifetime.
- Use `Instantiate` with complete prefabs when runtime data determines the number of instances or when objects must be created on demand.
- Keep procedural data generation separate from GameObject creation. Assign generated meshes, sprites and textures to existing components.

## Member order

Use this order for class members.

1. Public constants
2. Private constants
3. Events
4. Properties
5. Fields marked with `[SerializeField]`
6. `readonly` fields
7. Remaining fields
8. Unity lifecycle methods in lifecycle order
9. Constructors, destructors, `Construct`, and `Dispose`
10. Remaining public methods
11. Remaining private methods

Add space between each group. Apply the same order within each nested class.

## Do

- Declare every concrete class `sealed` unless it is intentionally designed for inheritance.
- Use only `public`, `protected` and `private` access modifiers.
- Use `UPPER_SNAKE_CASE` for constants.
- Use `_camelCase` for private fields.
- Prefix methods that return `IEnumerator` with `IE_`. Keep sentence-style names for methods marked with `[UnityTest]`.
- Use `string.Empty` instead of `""`.
- Group `[SerializeField]` fields under these Inspector headers in order. Use `[Header("Assets")]` for asset references, `[Header("References")]` for scene or prefab objects and components, and `[Header("Configs")]` for settings. Use `[Space]` between subgroups within a header.
- When renaming a serialized field, update its name in code and reassign its references in every affected prefab and scene.
- Name tests as readable sentences with underscores between words, such as `Available_inventory_space_item_is_accepted()`.

## Don’t

- Never use `[FormerlySerializedAs]` when renaming serialized fields.
- Avoid calling `GetComponent` at runtime for components you can assign in the Inspector. Serialize the reference and assign it there.
- Never use `?.`, `??`, or `??=` on Unity objects such as `MonoBehaviour`, `ScriptableObject`, and `Component`.
- Leave prefab `On Click ()` lists empty. Serialize button fields, add `onClick` listeners in `Awake()`, and remove them in `OnDestroy()`.
- Avoid assigning directly to TextMesh Pro's `text` property. Use `SetText(...)`.
