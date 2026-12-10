# Source cleanup opportunities

The recovered source reproduces the English Steam 1.7.2 executable. Further work
can improve names, types and expressions while preserving that result. The
examples below are still present in the maintained Pascal. Source comments,
callers, serialized layouts and native instructions provide the evidence for a
change. Names from other Rangers versions need confirmation against SR1.

The shared toolchain compiles these Pascal files directly. Start with
`./pasmatch/pasmatch match RoutineName` while editing a routine, then use `./pasmatch/pasmatch check`
and `./pasmatch/pasmatch verify` for the completed change. Changes to declarations, `uses`
or initialized data can affect callers and whole-image layout.
See the [development workflow](development.md) for compiler preparation and commands.

## Names and data models

- `TShip.OrderStateData` combines travel days, black-hole direction, transit
  states and follow modes in one integer. `aShip` already names the travel masks
  and black-hole states. A clearer representation needs to account for each
  order and its saved encoding.
- Quest fields such as `TPath.UnresolvedValue14`,
  `TLocation.UnresolvedText14` and `TfPlanetQuest.UnresolvedFlag52C` have loading,
  clearing or initialization code but little evidence for their intended role.
  Preserve the uncertainty until a resource or reader establishes the meaning.
- `TRelationTypeInfo.Reserved08`, `TOwnerInfo.Reserved10`,
  `TGovernmentGoodsFactors.Reserved10` and `TKlingTypeInfo.Reserved05` contain
  structured table values. Their consumers and record layouts are starting
  points for identifying the fields.
- `TPlanet.UnresolvedValue84` is encoded for saves and
  `TPlayer.UnresolvedCounter1F4` is reset and serialized. Their names can improve
  when those operations can be connected to a game concept.
- `TShip.ScriptShip` and `LiberationGroup`, the galaxy's cached ranger fields,
  `TStar.RangerCenter`, and film references in galaxy records retain `TObject`
  declarations. Several callers perform native `as` checks, and film declarations
  also cross an interface dependency cycle. Any narrower type must preserve
  those runtime checks and compile through the existing unit dependencies.
- Save and quest format checks use numeric versions. Shared names could make
  the supported format transitions easier to follow.

## Expressions to investigate

These expressions currently affect emitted instructions or register reuse.
A simpler spelling should be checked in its full routine and callers.

| Routine | Current expression |
| --- | --- |
| `TShip.DropUnequippedItemsAndGoods` | `Inventory[I * 1]` and `Artefacts[I * 1]` |
| `TEObjInfo.LoadFromStar` | `(Cardinal(Index))` and `Index * 1` in ship-array accesses |
| `TabTex.Load` | `PByte(Integer(Dest) + 0)^` and the corresponding source access |
| `TCGaiEC.LoadFrameGi` | `+ 0` after the frame-table byte offset |
| `TMessageBoxGI.OnOpen` | `(WindowSize.X + 0) div 2` |
| `TTransport.ProcessTrading` | `TGoodsIndex(Good)` in price comparisons |
| `TNormalShip.SelectSituationalMessage` | `TGoodsIndex(Good)` in message substitution |
| `TryReadFloatLiteral` | `Pointer(Current.Next)` in the nil check |
| `TfAB.EnterCurrentSpace` | `TabHit(Wall).MaxHealth` and `HasEnemies <> False` |
| `TGalaxy.BuildConstellationOutlineJunctions` | `Outer <> False` |
| `TGalaxy.GetAverageGoodsQuantity` | `BaseStock * 1` inside `Round` |
| `ab_Item_FindNearestBonus` and `ab_Item_FindBonusRoute` | `TabObject(Obj) is TabItem` despite the narrower local declaration |

`LoadFrameGi` needs the native `MOV EAX, EBP; PUSH EAX` sequence. Removing the
zero addition has produced `PUSH EBP`. `GetAverageGoodsQuantity` needs the native
integer-to-floating conversion and `Round` call. Removing its multiplication
by one has made D7 omit both. These observations explain the current spelling
and leave room for a clearer declaration or expression that reproduces it.

The arcade item routines need their runtime class checks. Changing their local
type also changes receiver caching, so the declaration and uses need to be
considered together.

## Delphi 7 behavior relevant to cleanup

The following observations come from this project's Delphi 7 compiler and
matching work. Their effect depends on the surrounding expression and types.

- Small enum and subrange values can acquire masks when promoted from a
  register. A byte field load and a small enum field load can still compile
  identically. Reusing a domain type therefore needs caller checks as well as
  a size check.
- Enum comparisons are unsigned. `Ord(A) < Ord(B)` can preserve a signed
  comparison. For four-byte enums, the cast spelling can also affect extension.
- Adding or splitting locals changes stack slots and register allocation.
  A narrower goods variable also has to represent the `255` sentinel returned
  by `SelectCheapestCargoGood`.
- `X = True`, `if X` and `Result := C` select different comparisons or Boolean
  result sequences. Control-flow restructuring can change common-subexpression
  caching and field reloads.
- Delphi 7 can remove an `as` check when the declared type already establishes
  the target class. Keep the source capable of emitting every observed native
  `AsClass` call.
- Method declaration order affects D7's virtual-call register pressure. The
  maintained Pascal order participates in the build and must satisfy all callers.
- Grouping can affect code generation. The D7 expression parser can turn an
  eligible parenthesized node into a typed zero-offset address node. That changes
  reuse even when the Pascal value is identical.

Grouping remains visible in the clipping routines in `GR_Main` and `GI_avi`,
`(Galaxy).Stars` in `TGalaxy.CompleteDay`, `(Ship).MovementPath` in
`TShip.BuildOrderMovementPath`, `(Current).Next.Text` in `TryReadFloatLiteral`,
and `(UpdateAlpha)` in `TPSWeapon02GI.Advance`. Grouping a receiver and grouping
its resulting field expression can have different effects. These forms reproduce
the binary without establishing a unique historical source spelling.

Several unusual expressions directly represent native operations. The zero
shifts in hexadecimal conversion and zero subtractions in image/ray routines
have instruction-level counterparts. Floating-point identities can preserve
rounding or conversion behavior. The `TObjectGI(...).SetPosition` casts select
the coordinate setter hidden by `TScrollBarGI.SetPosition(Integer)`. Such cases
need their native or overload context recorded when changing the source.
