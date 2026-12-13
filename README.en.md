# OSPT Integration for QGIS

[Українська](README.md) · **English** · [Download the latest release](https://github.com/brych92/OSPT_integration/releases/latest)

This module brings commands from multiple QGIS Python plugins together in the **OSPT Plugins** menu and the **OSPT Toolbar**. Each plugin ships its own copy of the module. Users can hide individual toolbar buttons and still run those commands from the menu.

## 1. Add the module to your plugin

Download `OSPT_integration_1.0.0.zip` from the [v1.0.0 release](https://github.com/brych92/OSPT_integration/releases/tag/v1.0.0). This is a developer bundle. Skip the QGIS Plugin Manager and extract the archive directly.

Copy **both `OSPT_integration.py` and the entire `OSPT_integration/` directory** next to your plugin module. Include both in your plugin build. Preserve the exact capitalization. The directory contains only icons and needs no `__init__.py`.

```text
my_plugin/
├── __init__.py
├── metadata.txt
├── plugin.py
├── OSPT_integration.py
└── OSPT_integration/
    ├── OSPT_icon.png
    ├── ospt_about.svg
    ├── ospt_heart.svg
    └── ospt_settings.svg
```

## 2. Register a command

This example uses the built-in QGIS **Zoom Full** action. Replace it with a `QAction` that you have already connected to your plugin's handler. If your plugin already has `initGui()` and `unload()` methods, add the calls to those methods.

```python
from .OSPT_integration import uaSPT


class MyPlugin:
    def __init__(self, iface):
        self.iface = iface
        self.ospt = None

    def initGui(self):
        self.ospt = uaSPT(
            iface=self.iface,
            plugin_id="my_plugin",
            plugin_menu_name="My Plugin",
        )
        self.ospt.add_action("zoom_full", self.iface.actionZoomFullExtent(), toolbar=True)

    def unload(self):
        if self.ospt is not None:
            self.ospt.unload()
            self.ospt = None
```

Choose a unique `plugin_id` for your plugin and a unique `item_id` for each item across the plugin, including nested menus. Keep these IDs stable across releases and translations so the module can restore button visibility. Call `self.ospt.unload()` before disposing of your own actions and menus. Leave built-in QGIS actions under QGIS ownership.

## 3. Check the result in QGIS

1. Enable your plugin. Look for the command under **Plugins → OSPT Plugins** and on the OSPT toolbar. If the whole toolbar is hidden, enable it in the QGIS list of toolbars.
2. Choose **Customize toolbar…** in the OSPT menu and clear the checkbox for your command. The button should disappear while the menu command stays available.
3. Reload your plugin. Check that the button stays hidden and the menu contains one copy of the command. Choose **Restore default visibility** to reset the buttons.

## Menus and buttons

A single command appears directly in the OSPT menu. Multiple top-level commands are grouped under `plugin_menu_name`. By default, `toolbar=False` adds a command to the menu only. To put several commands behind one toolbar button, create a submenu.

```python
# In initGui(), after creating self.ospt
tools = self.ospt.add_submenu("tools", "My tools", toolbar=True)
tools.add_action("run", self.run_action)
tools.add_separator()
tools.add_action("settings", self.settings_action)
```

| Goal | How to do it |
| --- | --- |
| Use an existing `QMenu` | `self.ospt.add_menu("sources", self.sources_menu, toolbar=True)` |
| Populate a menu when it opens | Connect `aboutToShow` and pass `lazy=True` to `add_menu()`. Empty static menus are disabled. |
| Keep a primary action and a menu arrow | Call `action.setMenu(menu)` before `add_action()`. The button runs the action and the arrow opens the menu. |
| Start with a hidden button | Pass `toolbar=True, default_visible=False`. A saved user preference takes precedence. |
| Remove a button but keep its menu command | `self.ospt.update_item("zoom_full", toolbar=False)` |
| Remove a command or an entire submenu | `self.ospt.remove_item("tools")` also removes its children. |

Change text, icons, state and availability on the original `QAction`. The only options accepted by `update_item()` are `toolbar`, `default_visible`, `lazy` and `parent_id`. To move an item, use the ID of a submenu created with `add_submenu()`, or `None` to return to the top level. To replace an object under the same ID, call `remove_item()` first.

### Toolbar widgets

For a `QWidgetAction` with a `defaultWidget()`, supply a separate action for the menu. For example, the menu command could open a mode selection dialog.

```python
self.ospt.add_widget_action(
    "mode", self.mode_widget_action, menu_action=self.open_mode_action
)
```

A widget can belong to only one toolbar at a time. If your widget needs to be recreated, use `add_widget_adapter("mode", adapter, menu_action=self.open_mode_action)`. Implement `create(parent)`, `save(widget)`, `restore(widget, state)` and `release(widget)` on the adapter.

## Updates and compatibility

- **Release 1.0.0 · API 1 · implementation 14.** Update the Python file and assets together. Compatible copies in the same QGIS window share one controller. A newer implementation can take over existing registrations without duplicating the menu or toolbar.
- When migrating from `ua_SPT.py`, replace your old registration code with the `uaSPT` calls above. Other plugins' commands in `ua_spt_menu` and `ua_spt_panel` are mirrored automatically. Visibility choices for legacy items without stable IDs last for the current session only.
- The module uses `qgis.PyQt`. The shared interface uses Ukrainian for the QGIS `uk` locale and English for other locales. Plugins supply their own command translations. Profile settings are stored under `OSPT/toolbar/v1/`.
- Isolated PyQGIS and Qt tests passed on Windows with QGIS 3.28.15, 3.44.11, 4.0.3 and 4.4.0. Test your packaged plugin in your own QGIS Desktop environment.

[Open Spatial Planning Tools in Ukraine](https://ospt.in.ua/en/?utm_source=qgis_ospt_plugin) · © 2026 Stepan Brych · [GPL-3.0-or-later](LICENSE)
