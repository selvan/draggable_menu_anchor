# draggable_menu_anchor

A `MenuAnchor`-style pop-up that the user can **drag around the screen**.

`DraggableMenuAnchor` opens where Flutter's `MenuAnchor` would open (at the tap
point, flipped above the button when there's no room below, pushed in from the
screen edges), then lets the user drag it anywhere while keeping it on screen.
It closes like a menu: tap outside, Esc from inside it, or `controller.close()`.

It's built on Flutter's own [`RawMenuAnchor`][raw], the base that
`MenuAnchor` itself is built on. Opening, closing, outside taps and nested
menus are Flutter's; this package adds placement, size limits and dragging.

- Design-neutral core: the main library uses only
  `package:flutter/widgets.dart`, so it works with material, Cupertino or
  your own widgets. `package:draggable_menu_anchor/material.dart` adds
  `DraggableMenuSurface` (a panel styled by your `MenuTheme`) and
  `VerticalMenuScope` (material submenus) for apps on
  [`material_ui`](https://pub.dev/packages/material_ui), Flutter's Material
  library package.
- No state-management assumptions: drive it with a `MenuController` and
  callbacks, from `setState`, MobX, Provider, Bloc or anything else.

[raw]: https://api.flutter.dev/flutter/widgets/RawMenuAnchor-class.html

## Contents

- [Install](#install)
- [Quick start](#quick-start)
- [How it behaves](#how-it-behaves)
- [API](#api)
- [Recipes](#recipes)
- [Compared with `MenuAnchor`](#compared-with-menuanchor)
- [Limitations](#limitations)
- [Example app](#example-app)

## Install

```bash
flutter pub add draggable_menu_anchor
```

or in `pubspec.yaml`:

```yaml
dependencies:
  draggable_menu_anchor: ^2.0.0
```

```dart
import 'package:draggable_menu_anchor/draggable_menu_anchor.dart';
```

Requires Flutter 3.47 or later (Dart 3.13). The package depends on
`material_ui` for its `material.dart` helpers; the main library doesn't use
it.

## Quick start

Open a panel at the point where the button was tapped:

```dart
class PanelButton extends StatefulWidget {
  const PanelButton({super.key});

  @override
  State<PanelButton> createState() => _PanelButtonState();
}

class _PanelButtonState extends State<PanelButton> {
  final MenuController _controller = MenuController();
  Offset? _tap; // where the finger went down, relative to the button

  @override
  Widget build(BuildContext context) {
    return DraggableMenuAnchor(
      controller: _controller,
      menuChildren: const [
        Card(
          child: SizedBox(
            width: 280,
            height: 160,
            child: Center(child: Text('Drag me')),
          ),
        ),
      ],
      builder: (context, controller, child) => Listener(
        onPointerDown: (e) => _tap = e.localPosition,
        child: FilledButton(
          onPressed: () => controller.isOpen
              ? controller.close()
              : controller.open(position: _tap),
          child: const Text('Open'),
        ),
      ),
    );
  }
}
```

The menu draws **no surface of its own**: give `menuChildren` a background.
In a material app, `DraggableMenuSurface` (from `material.dart`) styles it
from your `MenuTheme`, exactly like Flutter's own menus. It's built on
`material_ui` (`import 'package:material_ui/material_ui.dart'` in your app),
so it reads the theme a `material_ui` `MaterialApp` provides:

```dart
import 'package:draggable_menu_anchor/material.dart';

DraggableMenuAnchor(
  controller: _controller,
  menuChildren: [
    DraggableMenuSurface(
      header: const DraggableMenuGrip(), // optional
      children: [
        MenuItemButton(onPressed: copy, child: const Text('Copy')),
        MenuItemButton(onPressed: paste, child: const Text('Paste')),
      ],
    ),
  ],
  builder: /* … as above */,
);
```

Otherwise use any widget, e.g. a `Card`, a `Material` with a shape and
elevation, or a Cupertino-styled container.

## How it behaves

### Placement (like `MenuAnchor`)
The first time it opens, the menu's top-left is placed by
`menuAnchorPosition`, which follows `_MenuLayout` in Flutter's
`material/menu_anchor.dart` for a top-level menu:

1. **Start** at the open point: `anchor.topLeft + position`. When `open()`
   gets no position, start at the `alignment` point of the anchor (default:
   its bottom-start corner) plus `alignmentOffset` (default `Offset(0, 6)`,
   a 6px gap below). Start/end alignments follow the text direction.
2. **Horizontally:** wider than the screen → at its left edge. Otherwise,
   past the left or right edge → pushed back in.
3. **Vertically:** taller than the screen → at its top edge.
   - Past the top → just below the anchor (or at the top edge).
   - Past the bottom → **directly above the anchor**, `alignmentOffset.dy`
     clear (or against the bottom edge).

`rememberPosition` can override this (see [Position](#position)).

"The screen" is the overlay minus the system insets (`MediaQuery.padding`,
`viewInsets`, for example the keyboard) minus `screenPadding`.

### Size (like `MenuAnchor`)
The menu is never larger than that area. With `scrollable: true` (the
default) taller content scrolls vertically, as a `MenuAnchor`'s does. Wider
content is constrained, and has to fit itself into the width.

### Dragging
- Drag **anywhere** on the menu to move it, or, with
  `dragFrom: MenuDragFrom.handle`, only from `DraggableMenuHandle`s you
  place inside it (e.g. around a grip icon or title bar), or the ready-made
  `DraggableMenuGrip`. It always stays inside the screen.
- Drags follow the finger from where it went down, with no jump by the touch
  slop.
- **Scrollables inside win drags along their own axis.** A horizontal list
  scrolls on sideways drags and the menu moves on vertical ones. This happens
  naturally: their drag slop is half the menu's.
- **Trackpad** two-finger gestures are left to scrolling and never move the
  menu.
- Once placed, the menu **keeps its position when its size changes** (for
  example content expanding), pulled back inside the screen if needed.
- `onDragStart` / `onDragEnd` report drags (one of each per drag), for
  example to show a "lifted" look.

### Position
Positions are the menu's top-left in the overlay's coordinates (the
screen's, for the usual full-screen overlay).
- `onMoved` reports it whenever it changes: when placed after opening
  (reported after that frame), on every drag update, and when pulled back
  inside after a size change.
- Reopening normally places it afresh from the new open point. With
  `rememberPosition: true` it reopens where it was last (for the widget's
  lifetime).
- To open it at a given spot, e.g. one saved from `onMoved` in your own
  state so it survives restarts, pass it to `controller.open(position:)`,
  relative to the anchor's top-left.
- When opening: the remembered position comes first, then the placement
  rules. Either is kept inside the screen.

### Closing
- **Tap outside:** closes it. The tap is absorbed by default
  (`consumeOutsideTap`), so it doesn't also press what's underneath.
  As with any Flutter menu, the tap has to land on something hit-testable
  (your page's `Scaffold`, a `ColoredBox` background, …), and a tap on the
  anchor itself isn't "outside".
- **Esc** (a `DismissIntent` from a focused widget inside the menu): closes it.
- **`controller.close()`** from code.
- **`closeOnOutsideTap: false`:** outside taps leave the menu open and
  reach the page underneath (they still close open submenus), e.g. for a
  tool palette that stays up while the user works. Close it with
  `controller.close()` or Esc.
- **`onClose`** fires in every case, so you can sync your own state.

### Nested menus
A `MenuAnchor` (or another `DraggableMenuAnchor`) opened from inside
`menuChildren` is part of the same menu system:
- tapping in it doesn't count as outside;
- closing the outer menu closes it;
- a tap outside everything closes them all, as Flutter's nested menus do.

### Submenus
Two ways, both open **beside** the menu and **flip to the other side** near
the screen edge:

**`DraggableSubmenu`**: the package's own, for any design (material,
Cupertino or custom). Put it in the menu as a row; it draws nothing itself.

```dart
DraggableSubmenu(
  menuChildren: [
    MySurface(child: Column(children: [/* rows */])),
  ],
  // With `child` alone, a tap on the row toggles the submenu:
  child: const MyRow(label: 'Insert'),
)

// Or, for a row that handles its own taps (e.g. a MenuItemButton):
DraggableSubmenu(
  menuChildren: [/* … */],
  builder: (context, submenu, _) => MenuItemButton(
    trailingIcon: const Icon(Icons.arrow_right),
    closeOnActivate: false, // see below
    onPressed: () => submenu.isOpen ? submenu.close() : submenu.open(),
    child: const Text('Insert'),
  ),
)
```

With a `MenuItemButton` as the row, set `closeOnActivate: false`. By
default a pressed `MenuItemButton` closes its menu's submenus before its
`onPressed` runs, so a tap on an open submenu's row would close it and
then open it again instead of closing it.

- Opening one closes any other open submenu of the menu.
- Taps in it aren't "outside"; closing or **dragging** the menu closes it;
  a tap outside everything closes them all; Esc closes just the submenu.
- Submenus nest: a `DraggableSubmenu` in `menuChildren` opens beside it.
- Choosing an item closes nothing by itself: close the menu when an item
  is chosen.
- Not built in (unlike `SubmenuButton`): opening on hover, arrow-key
  navigation, styling.

**Material `SubmenuButton` + `VerticalMenuScope`** (from `material.dart`):
a `SubmenuButton` learns how to open from the `MenuAnchor` around it. A
draggable menu isn't one, so on its own a `SubmenuButton` there acts like
an item of a menu bar: its submenu opens **below** it. Wrap the menu's
contents in `VerticalMenuScope` and they behave as in a `MenuAnchor`'s menu,
with `SubmenuButton`'s hover, keyboard and styling.

```dart
import 'package:draggable_menu_anchor/material.dart';

Material(
  elevation: 8,
  child: VerticalMenuScope(
    child: IntrinsicWidth(
      child: Column(crossAxisAlignment: CrossAxisAlignment.stretch, children: [
        MenuItemButton(onPressed: copy, child: const Text('Copy')),
        SubmenuButton(
          menuChildren: [MenuItemButton(onPressed: addImage, child: const Text('Image'))],
          child: const Text('Insert'),
        ),
      ]),
    ),
  ),
)
```

### Material helpers and `material_ui`
`DraggableMenuSurface` and `VerticalMenuScope` use
[`material_ui`](https://pub.dev/packages/material_ui), Flutter's Material
library as a package, and work with its `MaterialApp`, `Theme`,
`MenuTheme`, `MenuItemButton` and `SubmenuButton`. An app still on the
built-in `package:flutter/material.dart` has separate copies of those
types: the helpers wouldn't see its theme. Such apps can use everything
else in the package (anchor, submenu, grip) and give the menu a surface of
their own.

## API

### `DraggableMenuAnchor`

| Parameter | Default | |
|---|---|---|
| `menuChildren` | required | The menu's contents, in a column. |
| `controller` | created internally | A `MenuController` used to `open({position})` and `close()`. |
| `builder` | — | Builds the anchor: `(context, controller, child)`. |
| `child` | — | The anchor, or the `builder`'s child. |
| `onOpen` / `onClose` | — | Called when the menu opens / closes (for any reason). |
| `onDragStart` / `onDragEnd` | — | Called when a drag of the menu starts / ends. |
| `draggable` | `true` | Whether the menu can be dragged at all. |
| `dragFrom` | `MenuDragFrom.anywhere` | `anywhere` on the menu, or only `handle`s (`DraggableMenuHandle`). |
| `onMoved` | — | Called with the menu's top-left whenever it changes. |
| `rememberPosition` | `false` | Reopen where it was last. |
| `consumeOutsideTap` | `true` | Whether the tap that closes the menu is kept from what's underneath. |
| `closeOnOutsideTap` | `true` | Whether a tap outside closes the menu. `false`: it stays open (the page keeps working) until `controller.close()` or Esc. |
| `scrollable` | `true` | Whether content taller than the screen scrolls. |
| `screenPadding` | `EdgeInsets.all(8)` | Space kept between the menu and the screen's safe area. |
| `alignment` | `AlignmentDirectional.bottomStart` | Without an open position: the point on the anchor where the menu's top-left starts. |
| `alignmentOffset` | `Offset(0, 6)` | Added to that point; its `dy` is also the gap when flipped above the anchor. |
| `useRootOverlay` | `false` | Show the menu in the root `Overlay` (see `RawMenuAnchor.useRootOverlay`). |

### `DraggableSubmenu`
A submenu row for the menu, needing neither material nor Cupertino (see
[Submenus](#submenus)).

| Parameter | Default | |
|---|---|---|
| `menuChildren` | required | The submenu's contents, in a column. |
| `child` | — | The row. With no `builder`, a tap on it toggles the submenu. |
| `builder` | — | Builds the row: `(context, controller, child)`. |
| `controller` | created internally | A `MenuController` to `open()` / `close()` it. |
| `onOpen` / `onClose` | — | Called when it opens / closes. |
| `offset` | `Offset.zero` | `dx`: gap from the row's side; `dy`: shift down. |
| `screenPadding` | `EdgeInsets.all(8)` | Space kept from the screen's safe area. |
| `scrollable` | `true` | Whether contents taller than the screen scroll. |

### `DraggableMenuSurface` (`material.dart`)
A menu panel that looks like a `MenuAnchor`'s: its background, shadow and
surface-tint colours, elevation, shape and side, padding, size limits and
visual density come from `style`, then the app's `MenuTheme`, then
Material 3's menu defaults, resolved the same way `MenuAnchor` does. It
follows light/dark themes and any `MenuThemeData` you set.

| Parameter | Default | |
|---|---|---|
| `children` | required | The rows (e.g. `MenuItemButton`, `SubmenuButton`), stretched to the widest. |
| `header` | — | Above the rows, flush with the top and sides (e.g. `DraggableMenuGrip`). |
| `style` | — | Overrides the `MenuTheme`'s style, as `MenuAnchor.style` does. |
| `clipBehavior` | `Clip.hardEdge` | As `MenuAnchor.clipBehavior`. |
| `verticalSubmenus` | `true` | `SubmenuButton`s open beside the menu. Turn off if the rows hold `MenuAnchor`s that should keep their own placement. |

`SubmenuButton`s in it open beside the menu (`VerticalMenuScope` is built
in). Use it in `DraggableSubmenu`s too, so submenus match. It doesn't
scroll by itself; the anchor scrolls it when it's taller than the screen.

### `VerticalMenuScope` (`material.dart`)
`VerticalMenuScope(child: …)`: `SubmenuButton`s inside it open beside the
menu and flip near the edge, as in a `MenuAnchor`'s menu (see
[Submenus](#submenus)). It places its child inside an empty,
never-opened `MenuAnchor`, which is what Flutter's submenus look for.

### `DraggableMenuHandle`
`DraggableMenuHandle(child: …)`: a part of the menu that drags it. It's
required with `dragFrom: MenuDragFrom.handle` and harmless otherwise. It
shows a "grab" cursor; outside a draggable menu it just shows its child.

### `DraggableMenuGrip`
A ready-made `DraggableMenuHandle`: a band of tiny staggered dots across
the menu's width (each a light dot with a darker one beside it). Put it at
the top of the menu, flush with its edges. Needs neither material nor
Cupertino.

| Parameter | Default | |
|---|---|---|
| `color` | `IconTheme` colour at 55% | The light dots. |
| `shadowColor` | black at 70% | The darker dot beside each light one. |
| `dotSize` | `1.5` | One dot's side; dots repeat every 4× across, rows every 2× down. |
| `rows` | `4` | How many rows of dots. |
| `padding` | `EdgeInsets.only(bottom: 4)` | Space around the band. |

It fills the width it's given and is `rows × 2 × dotSize` tall, plus
`padding`. For a grip of your own, wrap any widget in `DraggableMenuHandle`.

### `MenuDragFrom`
`anywhere` or `handle`.

### `menuAnchorPosition(...)`
The placement rules on their own, as a pure function, for laying out your own
pop-ups:

```dart
final topLeft = menuAnchorPosition(
  anchor: buttonRect,   // in the same coordinates as bounds
  child: popupSize,
  bounds: safeAreaRect, // where the popup must stay
  position: tapPoint,   // relative to anchor.topLeft; null = use alignment
  alignment: Alignment.bottomLeft,   // MenuAnchor's default
  alignmentOffset: Offset.zero,      // MenuAnchor's default
);
```

### `submenuPosition(...)`
Where `DraggableSubmenu` puts a submenu, as a pure function: beside the
`anchor` row (right first, or left in right-to-left), flipped to the other
side when it doesn't fit, else pushed in; level with the row's top, or
growing upwards from its bottom near the bottom edge.

### `keepInside(topLeft, size, bounds)`
`topLeft` moved the least needed for a `size` box to fit in `bounds`. A box
bigger than `bounds` sits at its top/left edge.

## Recipes

**Open from code, below the anchor.**
```dart
controller.open(); // no position: alignment + alignmentOffset
```

**Open beside the anchor** (to its right, 8px clear, tops lined up).
```dart
DraggableMenuAnchor(
  alignment: AlignmentDirectional.topEnd,
  alignmentOffset: const Offset(8, 0),
  // … then controller.open() with no position
);
```

**Add a grip.** The ready-made dotted band, or any widget of your own:
```dart
Card(
  clipBehavior: Clip.antiAlias, // so the grip follows the rounded corners
  child: IntrinsicWidth(
    child: Column(crossAxisAlignment: CrossAxisAlignment.stretch, children: [
      const DraggableMenuGrip(), // or DraggableMenuGrip(rows: 2, dotSize: 2, color: …)
      // … rows
    ]),
  ),
)

// Your own grip: anything inside a DraggableMenuHandle drags the menu.
const DraggableMenuHandle(child: Icon(Icons.drag_indicator))
```

**Drag only by a grip.**
```dart
DraggableMenuAnchor(
  dragFrom: MenuDragFrom.handle,
  menuChildren: [
    Card(child: Column(children: [
      const DraggableMenuGrip(), // or a DraggableMenuHandle of your own
      // … content that doesn't move the menu
    ])),
  ],
);
```

**Remember where the user left it.**
```dart
// For the widget's lifetime:
DraggableMenuAnchor(rememberPosition: true, /* … */);

// Across restarts: keep it in your own state, relative to the anchor
// (onMoved reports screen coordinates), and open there.
final anchorKey = GlobalKey();
DraggableMenuAnchor(
  controller: controller,
  onMoved: (topLeft) {
    final anchor = anchorKey.currentContext!.findRenderObject() as RenderBox;
    settings.panelPosition = anchor.globalToLocal(topLeft);
  },
  child: SizedBox(key: anchorKey /* … */),
  // …
);
controller.open(position: settings.panelPosition);
```

**Keep open/closed in your own state** (MobX, Provider, …).
```dart
DraggableMenuAnchor(
  controller: controller,
  onClose: () => myState.menuOpen = false, // the user closed it
  // …
);
// When your state changes (after the frame, e.g. from a post-frame callback):
myState.menuOpen ? controller.open(position: at) : controller.close();
```

**Share an anchor with another menu.** Stack the two anchors over the same
widget. Make the second one's anchor transparent to touches:
```dart
Stack(children: [
  MenuAnchor(/* list menu */ builder: (_, c, __) => myButton),
  Positioned.fill(
    child: DraggableMenuAnchor(
      controller: panelController,
      menuChildren: [panel],
      child: const IgnorePointer(child: SizedBox.expand()),
    ),
  ),
]);
```

**Not draggable, just `MenuAnchor` placement for any widget.** Set
`draggable: false`.

## Compared with `MenuAnchor`

| | `MenuAnchor` | `DraggableMenuAnchor` |
|---|---|---|
| Open/close, outside tap, nested menus | ✓ | ✓ (same `RawMenuAnchor` base) |
| Placement at tap / flip above / push in | ✓ | ✓ (same rules) |
| Size limited to screen, scroll when taller | ✓ | ✓ |
| Draggable after opening | — | ✓ |
| Keeps position when content resizes | — (re-placed) | ✓ |
| `alignment` / `alignmentOffset` | ✓ | ✓ |
| Drag from a grip only | — | ✓ (`DraggableMenuHandle`, `DraggableMenuGrip`) |
| Report / restore / remember position | — | ✓ |
| Menu surface (background, elevation, padding) | `MenuStyle` / `MenuTheme` | `DraggableMenuSurface` (same `MenuStyle` / `MenuTheme`), or your own |
| Keyboard arrow-key traversal of items | ✓ | — |
| Open/close animation | ✓ | — |

## Limitations

- **Right-to-left:** `alignment` follows the text direction, but the
  push-in rules and the open `position` work the same in both directions.
- **No open/close animation.** The anchor itself takes no `MenuStyle`;
  style the contents, e.g. with `DraggableMenuSurface`.
- **Display features** (hinge/fold areas) aren't avoided, unlike
  `MenuAnchor`.

## Example app

[`example/`](example/) is one screen: tap anywhere to open a draggable
vertical menu at that point, with a `DraggableMenuGrip` along its top and
two submenus (`DraggableSubmenu`s with material rows: they open beside it
and flip near the edge). A light/dark switch shows the menu following the
app's theme.

```bash
cd example
flutter run
```

## Tests

```bash
flutter test            # placement rules + widget behaviour
cd example && flutter test
```
