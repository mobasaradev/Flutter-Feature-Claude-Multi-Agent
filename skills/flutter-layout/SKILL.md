---
name: flutter-layout
description: Choose the right Flutter layout widgets when building or changing UI, and translate Figma auto-layout into Flutter. Covers Row, Column, Expanded, Flexible, Wrap, Stack, spacing, text overflow, scrolling screens, bottom buttons and RTL. Use when creating or modifying any screen or widget layout, implementing a design, or placing elements side by side, stacked, wrapped or overlaid. Complements flutter-build-responsive-layout (adapting to screen sizes) and flutter-fix-layout-issues (fixing layout errors).
---

# Flutter layout foundations

Agents tend to reach for `Stack` + `Positioned`, fixed widths and `Container` with padding to "make it look right". That breaks on small phones, large text, tablets and RTL. Build layouts from the **intent** instead: side by side, stacked, wrapping or overlaid.

Constraints go down, sizes go up, the parent sets the position. Pick widgets that cooperate with that.

## 1. Pick by intent

| Intent | Use | Never |
|---|---|---|
| Items side by side | `Row` | `Stack` + `Positioned`, fixed widths that add up to the screen |
| Items one below another | `Column` | `Stack` with `top:` offsets |
| One child takes the remaining space | `Expanded` | a hardcoded width or `MediaQuery` arithmetic |
| A child may shrink but not grow past its content | `Flexible` | |
| Split space by ratio (2:1) | `Expanded(flex: 2)` + `Expanded(flex: 1)` | percentages of screen width |
| Chips, tags, filters that wrap to the next line | `Wrap(spacing:, runSpacing:)` | a `Row` that overflows, or manual line breaking |
| Push items to both ends | `MainAxisAlignment.spaceBetween` or `Spacer()` | empty `SizedBox` with a guessed width |
| Gap between children | `spacing:` on Row/Column (or `SizedBox(width/height:)`) using `Dimensions` | padding on every child |
| Content on top of other content (badge on icon, play button on image, gradient over photo) | `Stack` + `Positioned` / `Align` / `Positioned.fill` | |
| Padding | `Padding` | `Container(padding:)` with nothing else |
| Background color or border | `DecoratedBox` / `ColoredBox`, or `Container` when it also needs padding and size | |
| Image with a known shape | `AspectRatio` + `BoxFit.cover` | fixed width and height together |
| Maximum width (forms, cards on tablet and web) | `ConstrainedBox(maxWidth:)` inside `Center` | |

**Stack is only for overlap.** If removing the `Stack` would leave the children not overlapping, it should have been a Row or Column.

## 2. Figma auto-layout → Flutter

| Figma | Flutter |
|---|---|
| Auto layout horizontal | `Row` |
| Auto layout vertical | `Column` |
| Auto layout wrap | `Wrap` |
| Gap | `spacing:` (or `SizedBox`), mapped to the nearest `Dimensions` value |
| Padding | `Padding` with `EdgeInsetsDirectional` |
| Fill container (main axis) | `Expanded` / `Flexible` |
| Fill container (cross axis) | `CrossAxisAlignment.stretch`, or `SizedBox(width: double.infinity)` |
| Hug contents | no `Expanded`; `mainAxisSize: MainAxisSize.min` |
| Fixed size | `SizedBox` only for things that really are fixed: icons, avatars, thumbnails, button height |
| Space between | `MainAxisAlignment.spaceBetween` |
| Absolute position inside a frame | `Stack` only if it overlaps something; otherwise re-think it as Row or Column |
| Frame width 360/375 | design reference only, never a hardcoded width |

## 3. Row and Column rules
- Text inside a `Row` must be able to shrink: wrap it in `Expanded` or `Flexible` and set `maxLines` + `overflow: TextOverflow.ellipsis`.
- A `TextField` inside a `Row` needs `Expanded` or `Flexible`.
- Use `crossAxisAlignment` to align, not padding tricks. `CrossAxisAlignment.start` for multi-line text next to an icon.
- `mainAxisSize: MainAxisSize.min` for rows and columns that should hug their content (buttons, inside a `Card` or dialog).
- `Expanded` and `Flexible` must be direct children of a Row, Column or Flex. `Positioned` must be a direct child of a Stack.
- Equal-height items in a row (two cards side by side): `IntrinsicHeight` + `CrossAxisAlignment.stretch`, only for small rows, never around lists.

## 4. Scrolling screens
- Short screen or form that may not fit (keyboard, small phone, large text): `SingleChildScrollView` + `Column`.
- Long or unknown lists: `ListView.builder` / `ListView.separated` / `GridView.builder`.
- Header + list or several sections: `CustomScrollView` with `SliverToBoxAdapter`, `SliverList`, `SliverGrid`. Not a `ListView` inside a `Column` with `shrinkWrap: true`.
- A `ListView` inside a `Column` needs `Expanded`.
- A horizontal list inside a vertical scroll needs a fixed height (`SizedBox(height:)`), which is acceptable here.

## 5. Bottom buttons and the keyboard
- A primary button fixed at the bottom: `Scaffold.bottomNavigationBar` (or `persistentFooterButtons`) wrapped in `SafeArea` + `Padding`. Not a `Stack` with `Positioned(bottom: 0)`.
- Don't set `resizeToAvoidBottomInset: false` unless the screen really has no input fields.

## 6. Sizes that must not be hardcoded
- No widths that depend on the screen (e.g. `width: 340`, `width: MediaQuery.of(context).size.width * 0.9` for normal content).
- No fixed heights on anything that contains text: text grows with the user's font size.
- Sizes, gaps and radii come from `Dimensions`; text styles from the project's styles; colors from the theme.

## 7. RTL
Use `EdgeInsetsDirectional`, `AlignmentDirectional`, `PositionedDirectional` and `TextAlign.start`/`end` wherever left and right matter.

## 8. Example

The request "text on the left, image on the right":

```dart
// Don't: overlap tricks and fixed widths
Stack(children: [
  Positioned(left: 0, child: SizedBox(width: 200, child: Text(title))),
  Positioned(right: 0, child: Image.network(url, width: 120)),
]);

// Do
Row(
  crossAxisAlignment: CrossAxisAlignment.start,
  spacing: Dimensions.paddingSizeSmall,
  children: [
    Expanded(child: Text(title, maxLines: 2, overflow: TextOverflow.ellipsis)),
    ClipRRect(
      borderRadius: BorderRadius.circular(Dimensions.radiusDefault),
      child: CustomImage(image: url, width: 80, height: 80, fit: BoxFit.cover),
    ),
  ],
);
```
The thumbnail is a real fixed size (an avatar or thumbnail), so `80` is fine. The text takes whatever space is left and never overflows. Use the project's image widget and `Dimensions` names.

## 9. Self-check before finishing a layout
- [ ] No `Stack` / `Positioned` where children don't actually overlap.
- [ ] No hardcoded widths for content; no fixed heights around text.
- [ ] Every `Text` in a `Row` can shrink, with `maxLines` and `overflow`.
- [ ] Long lists use builders or slivers; no `shrinkWrap` lists inside scroll views.
- [ ] It still works at 320 dp width, with a text scale of 1.3, and in RTL.
- [ ] Gaps, padding and radii come from `Dimensions`.
