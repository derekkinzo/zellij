# Keyboard-Driven Text Selection — Design Document

## Problem

Zellij has no keyboard-driven text selection. Text selection is exclusively
mouse-driven via `mouse_handler.rs`. GitHub issues #947 (Dec 2021) and #1288
(Mar 2022) have been open for 4+ years requesting this feature.

## Design Goals

1. **Idiomatic**: Follow Zellij's existing patterns (InputMode, Action routing, Selection struct)
2. **Minimal**: Reuse existing infrastructure — no new data structures where existing ones suffice
3. **Performant**: Incremental rendering via `Selection::diff()`, no full redraws
4. **Correct**: Viewport-relative coordinates, proper scroll adjustment, clipboard integration

## Architecture Decision: New InputMode vs Extending Scroll

### Why a new InputMode is required

Scroll mode binds `j`/`k` to `ScrollDown`/`ScrollUp`. Keyboard selection needs a
**cursor** that moves character-by-character and line-by-line within the viewport.
These are fundamentally different operations that cannot share the same keybindings
without breaking existing Scroll mode behavior.

The precedent is `EnterSearch` — a sub-mode entered from Scroll that changes key
behavior (unbound keys become search input). Our new mode follows the same pattern:
entered from Scroll, changes key behavior to cursor movement + selection.

### Mode name: `Select`

Follows Zellij's single-word naming convention (Normal, Locked, Resize, Pane, Tab,
Scroll, Search, Move, Session, Prompt, Tmux). "Select" is descriptive and concise.

## New Concepts

### 1. Selection Cursor

A viewport-relative `Position` tracked per-pane in the Grid. When `Select` mode is
entered, the cursor appears at the center of the viewport. Navigation keys move the
cursor. When the cursor reaches the viewport edge, the viewport scrolls.

**Storage**: `Grid.selection_cursor: Option<Position>` — `None` when not in Select
mode, `Some(pos)` when active.

### 2. Selection State Machine

```
Scroll mode
    │
    ▼ (user presses 'v' or configured key)
Select mode (cursor visible, no selection yet)
    │
    ├─ hjkl/arrows: move cursor
    ├─ v: start selection at cursor (anchor point)
    │   │
    │   ├─ hjkl/arrows: extend selection from anchor to cursor
    │   ├─ V: switch to line-select mode
    │   ├─ y/Enter: copy selection to clipboard, exit to Normal
    │   └─ Esc: cancel selection, stay in Select mode
    │
    ├─ V: start line selection at cursor line
    │   │
    │   ├─ jk: extend line selection
    │   ├─ y/Enter: copy selection to clipboard, exit to Normal
    │   └─ Esc: cancel selection, stay in Select mode
    │
    ├─ y: copy current line (no selection needed)
    ├─ Esc: exit to Scroll mode
    └─ /: enter search (reuse EnterSearch)
```

## New Actions

```rust
// Cursor movement (in Select mode)
Action::SelectMoveCursorUp
Action::SelectMoveCursorDown
Action::SelectMoveCursorLeft
Action::SelectMoveCursorRight
Action::SelectMoveCursorWordForward
Action::SelectMoveCursorWordBackward
Action::SelectMoveCursorLineStart
Action::SelectMoveCursorLineEnd
Action::SelectMoveCursorHalfPageUp
Action::SelectMoveCursorHalfPageDown
Action::SelectMoveCursorTop
Action::SelectMoveCursorBottom

// Selection control
Action::SelectStart          // Begin character selection at cursor
Action::SelectStartLine      // Begin line selection at cursor
Action::SelectCopy           // Copy selection to clipboard
Action::SelectCopyAndExit    // Copy + switch to Normal mode
Action::SelectCancel         // Cancel selection (keep cursor)
```

## Default Keybindings

```kdl
scroll {
    // ... existing bindings ...
    bind "v" { SwitchToMode "Select"; }  // Enter select mode from scroll
}

select {
    bind "h" "Left"  { SelectMoveCursorLeft; }
    bind "j" "Down"  { SelectMoveCursorDown; }
    bind "k" "Up"    { SelectMoveCursorUp; }
    bind "l" "Right" { SelectMoveCursorRight; }
    bind "w"         { SelectMoveCursorWordForward; }
    bind "b"         { SelectMoveCursorWordBackward; }
    bind "0"         { SelectMoveCursorLineStart; }
    bind "$"         { SelectMoveCursorLineEnd; }
    bind "d"         { SelectMoveCursorHalfPageDown; }
    bind "u"         { SelectMoveCursorHalfPageUp; }
    bind "g"         { SelectMoveCursorTop; }
    bind "G"         { SelectMoveCursorBottom; }

    bind "v"         { SelectStart; }       // Toggle character selection
    bind "V"         { SelectStartLine; }   // Toggle line selection
    bind "y"         { SelectCopyAndExit; } // Copy + exit to Normal
    bind "Enter"     { SelectCopyAndExit; }
    bind "Esc"       { SwitchToMode "Scroll"; }  // Back to scroll
    bind "Ctrl c"    { SelectCancel; SwitchToMode "Normal"; }

    bind "/"         { SwitchToMode "EnterSearch"; SearchInput 0; }
}
```

## Implementation Plan

### Phase 1: Core Infrastructure

1. **InputMode::Select** — Add variant to enum + all parallel definitions
   - `zellij-utils/src/data.rs` — enum variant
   - `zellij-utils/src/data.rs` — FromStr impl
   - Proto files (plugin API + IPC)
   - Conversion layers (plugin_api/input_mode.rs, ipc/protobuf_conversion.rs)

2. **New Action variants** — Add to Action enum + routing
   - `zellij-utils/src/input/actions.rs` — enum variants
   - `zellij-utils/src/kdl/mod.rs` — KDL parsing + serialization
   - `zellij-server/src/route.rs` — route_action() dispatch
   - `zellij-server/src/screen.rs` — ScreenInstruction variants + handlers

3. **Selection cursor in Grid**
   - `zellij-server/src/panes/grid.rs` — `selection_cursor: Option<Position>` field
   - Cursor movement methods with viewport bounds checking
   - Auto-scroll when cursor reaches viewport edge

### Phase 2: Selection Logic

4. **Keyboard selection flow in Grid**
   - `grid.start_keyboard_selection()` — anchor at cursor, reuse `Selection::start()`
   - `grid.update_keyboard_selection()` — extend to cursor, reuse `Selection::to()`
   - `grid.end_keyboard_selection()` — finalize, reuse `Selection::end()`
   - Line selection variant

5. **Tab-level wiring**
   - New Tab methods for each action
   - Delegate to active pane's grid

### Phase 3: Rendering

6. **Cursor rendering**
   - Render cursor position with distinct style (inverted colors)
   - Reuse `HighlightSelection` with a different `HighlightLayer`

7. **Selection rendering** — Already handled by existing pipeline

### Phase 4: Mode Transitions

8. **Screen::change_mode() updates**
   - Clear cursor when leaving Select mode
   - Clear selection when leaving Select to Normal/Locked
   - Preserve selection when transitioning Select ↔ EnterSearch

9. **Default keybindings** — Add `select` block to default.kdl

### Phase 5: Status Bar

10. **Status bar hints** — Add Select mode to status bar plugins
    - `default-plugins/status-bar/src/second_line.rs`
    - `default-plugins/compact-bar/src/action_types.rs`

### Phase 6: Tests

11. **Unit tests** — `selection_tests.rs` additions for keyboard selection
12. **Grid tests** — Cursor movement, selection with cursor, auto-scroll
13. **Integration tests** — Full flow from keybinding to clipboard

## Files to Modify (Complete List)

### zellij-utils (shared types)
- `src/data.rs` — InputMode::Select variant
- `src/input/actions.rs` — New Action variants
- `src/input/keybinds.rs` — Default action for Select mode
- `src/kdl/mod.rs` — KDL parsing/serialization for new actions + mode
- `src/plugin_api/input_mode.proto` — Proto enum value
- `src/plugin_api/input_mode.rs` — Conversion
- `src/client_server_contract/common_types.proto` — Proto enum value
- `src/ipc/protobuf_conversion.rs` — Conversion
- `assets/config/default.kdl` — Default keybindings
- `assets/prost/` — Regenerated proto code

### zellij-server (core logic)
- `src/screen.rs` — ScreenInstruction variants + handlers + mode transitions
- `src/route.rs` — Action → ScreenInstruction routing
- `src/tab/mod.rs` — Tab methods for selection actions
- `src/panes/grid.rs` — Selection cursor + keyboard selection methods
- `src/panes/selection.rs` — No changes needed (reuse as-is)
- `src/panes/terminal_pane.rs` — Pane trait delegation

### zellij-client
- `src/input_handler.rs` — Paste handling for Select mode (if needed)

### default-plugins (UI)
- `status-bar/src/second_line.rs` — Select mode hints
- `status-bar/src/one_line_ui.rs` — Select mode hints
- `compact-bar/src/action_types.rs` — Select mode action types

### Tests
- `zellij-server/src/panes/unit/selection_tests.rs` — Keyboard selection tests
- `zellij-server/src/panes/unit/grid_tests.rs` — Cursor + selection tests
