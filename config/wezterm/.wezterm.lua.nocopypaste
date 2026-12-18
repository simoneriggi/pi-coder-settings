local wezterm = require 'wezterm'
local act = wezterm.action
local config = wezterm.config_builder()

-- 1. Exact MATE Font ('Ubuntu Mono 13') + Match allow-bold=false & GTK Hinting
config.font = wezterm.font('Ubuntu Mono', { weight = 'Regular' })
config.font_size = 13.0
config.freetype_load_target = 'Light'
config.font_rules = {
  {
    intensity = 'Bold',
    font = wezterm.font('Ubuntu Mono', { weight = 'Regular' }),
  },
}

-- 2. Window & Tab Bar Behavior + Light GTK Frame Styling
config.window_decorations = "TITLE | RESIZE"
config.initial_cols = 80
config.initial_rows = 24
config.enable_scroll_bar = true
config.scrollback_lines = 1000000
config.hide_tab_bar_if_only_one_tab = false
config.use_fancy_tab_bar = true
config.show_new_tab_button_in_tab_bar = true

config.window_frame = {
  font = wezterm.font({ family = 'Ubuntu', weight = 'Regular' }),
  font_size = 10.5,
  active_titlebar_bg = '#E2E1DF',   -- Ubuntu MATE Ambiant-MATE light grey bar
  inactive_titlebar_bg = '#EAE9E7',
}

-- 3. Exact MATE Profile Colors + Light GTK Tab Bar Colors
config.bold_brightens_ansi_colors = false
config.colors = {
  foreground = '#000000',
  background = '#FFFFFF',
  cursor_bg = '#000000',
  cursor_fg = '#FFFFFF',
  cursor_border = '#000000',
  selection_fg = '#FFFFFF',
  selection_bg = '#87A752',
  scrollbar_thumb = '#CCCCCC',

  -- Light GTK Tab Bar Theme
  tab_bar = {
    background = '#E2E1DF',
    inactive_tab_edge = '#C8C7C5', -- Subtle divider line between tabs

    active_tab = {
      bg_color = '#FFFFFF',        -- Blends seamlessly into the white terminal
      fg_color = '#000000',
      intensity = 'Bold',
    },
    inactive_tab = {
      bg_color = '#DCDAD7',        -- Slightly darker grey for background tabs
      fg_color = '#3C3B37',
    },
    inactive_tab_hover = {
      bg_color = '#EAE9E7',
      fg_color = '#000000',
    },
    new_tab = {
      bg_color = '#E2E1DF',
      fg_color = '#3C3B37',
    },
    new_tab_hover = {
      bg_color = '#FFFFFF',
      fg_color = '#87A752',        -- Ubuntu MATE green accent on hover
    },
  },

  ansi = {
    '#000000', -- Black
    '#CC0000', -- Red
    '#4E9A06', -- Green
    '#C4A000', -- Yellow
    '#3465A4', -- Blue
    '#75507B', -- Magenta
    '#06989A', -- Cyan
    '#D3D7CF', -- White
  },
  brights = {
    '#555753', -- Bright Black
    '#EF2929', -- Bright Red
    '#8AE234', -- Bright Green
    '#FCE94F', -- Bright Yellow
    '#729FCF', -- Bright Blue
    '#AD7FA8', -- Bright Magenta
    '#34E2E2', -- Bright Cyan
    '#EEEEEC', -- Bright White
  },
}

-- 4. Keyboard Shortcuts
config.keys = {
  -- Edit -> Copy / Paste
  { key = 'c', mods = 'CTRL|SHIFT', action = act.CopyTo 'Clipboard' },
  { key = 'v', mods = 'CTRL|SHIFT', action = act.PasteFrom 'Clipboard' },

  -- File -> Open Tab / Close Tab / New Window / Quit
  { key = 't', mods = 'CTRL|SHIFT', action = act.SpawnTab 'CurrentPaneDomain' },
  { key = 'w', mods = 'CTRL|SHIFT', action = act.CloseCurrentTab { confirm = true } },
  { key = 'n', mods = 'CTRL|SHIFT', action = act.SpawnWindow },
  { key = 'q', mods = 'CTRL|SHIFT', action = act.QuitApplication },

  -- Terminal -> Set Tab Title (Interactive Prompt)
  {
    key = 'e',
    mods = 'CTRL|SHIFT',
    action = act.PromptInputLine {
      description = 'Enter new name for tab (leave empty to reset)',
      action = wezterm.action_callback(function(window, pane, line)
        if line then
          window:active_tab():set_title(line)
        end
      end),
    },
  },

  -- Search -> Find
  { key = 'f', mods = 'CTRL|SHIFT', action = act.Search 'CurrentSelectionOrEmptyString' },

  -- View -> Zoom In / Out / Reset / Fullscreen
  { key = '+', mods = 'CTRL|SHIFT', action = act.IncreaseFontSize },
  { key = '-', mods = 'CTRL', action = act.DecreaseFontSize },
  { key = '0', mods = 'CTRL', action = act.ResetFontSize },
  { key = 'F11', mods = 'NONE', action = act.ToggleFullScreen },

  -- Tabs -> Switch Tabs Left / Right & by Number
  { key = 'LeftArrow', mods = 'CTRL', action = act.ActivateTabRelative(-1) },
  { key = 'RightArrow', mods = 'CTRL', action = act.ActivateTabRelative(1) },
  { key = 'PageUp', mods = 'CTRL', action = act.ActivateTabRelative(-1) },
  { key = 'PageDown', mods = 'CTRL', action = act.ActivateTabRelative(1) },
  { key = '1', mods = 'ALT', action = act.ActivateTab(0) },
  { key = '2', mods = 'ALT', action = act.ActivateTab(1) },
  { key = '3', mods = 'ALT', action = act.ActivateTab(2) },
  { key = '4', mods = 'ALT', action = act.ActivateTab(3) },

  -- Tabs -> Move / Reorder Active Tab Left / Right
  { key = 'LeftArrow', mods = 'CTRL|SHIFT', action = act.MoveTabRelative(-1) },
  { key = 'RightArrow', mods = 'CTRL|SHIFT', action = act.MoveTabRelative(1) },
  { key = 'PageUp', mods = 'CTRL|SHIFT', action = act.MoveTabRelative(-1) },
  { key = 'PageDown', mods = 'CTRL|SHIFT', action = act.MoveTabRelative(1) },
}

return config

