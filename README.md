# NeiDarkly

A dark, translucent color scheme for KDE Plasma 6, based on Darkly and Darkly Glass. Title bars and sidebars let more of the desktop background show through, while content areas and controls are more opaque. Selections use an opaque deep teal background with light text.

## Install the color schemes

Import [NeiDarkly.colors](schemes/NeiDarkly.colors) from **System Settings → Colors & Themes → Colors → Install from File**, then apply it. You can also import [NeiDarkly (Dolphin)](schemes/NeiDarklyDolphin.colors) and select it from **Settings → Window Color Scheme** in Dolphin. This variant softens the column headers and blends the divider between Places and the file view into the sidebar.

For the full effect, use the [Darkly](https://github.com/Bali10050/Darkly) application style and window decoration. The amount of transparency varies with how each app draws its backgrounds.

## Optional Darkly settings

The [darklyrc preset](presets/darklyrc) sets Dolphin's Places sidebar and toolbar to 44% opacity, sets the file view to 58%, and turns off several decorative frames and dividers. These settings apply globally to Darkly. Back up your existing `darklyrc` before replacing it.

```bash
config_dir="${XDG_CONFIG_HOME:-$HOME/.config}"
mkdir -p "$config_dir"
cp -i presets/darklyrc "$config_dir/darklyrc"
```

Quit and reopen your apps to load the settings.

## System Settings

The [optional launcher](extras/neidarkly-systemsettings) keeps Qt Quick modules in System Settings from stacking multiple backgrounds when NeiDarkly is active. On the **Global Theme** page, the title bar and sidebar are 44% opaque, and the content area and bottom button bar are 70% opaque. The launcher generates the adjustments in a temporary directory using the installed QML modules. It also removes the extra backgrounds behind the monitor layout and thumbnail grid on the **Wallpaper** page.

With NeiDarkly active, close System Settings and run this command from the repository:

```bash
./extras/neidarkly-systemsettings kcm_lookandfeel
```

To launch it from the Plasma application menu, install the launcher and a local copy of the desktop entry. The example uses the desktop entry path on Fedora and Bazzite. Back up any existing local desktop entry before replacing it.

```bash
applications_dir="${XDG_DATA_HOME:-$HOME/.local/share}/applications"
mkdir -p "$HOME/.local/bin" "$applications_dir"
install -m 755 extras/neidarkly-systemsettings "$HOME/.local/bin/neidarkly-systemsettings"
sed "s|^Exec=systemsettings|Exec=$HOME/.local/bin/neidarkly-systemsettings|" \
    /usr/share/applications/systemsettings.desktop > "$applications_dir/systemsettings.desktop"
kbuildsycoca6
```

Tested on Bazzite with Plasma 6.8.4 and Darkly 0.6.1. The visual check for the launcher covered the **Global Theme** and **Wallpaper** pages. If the structure of the QML modules changes, the launcher opens System Settings normally.

## Credits

The color schemes are derived from [Darkly](https://github.com/Bali10050/Darkly) and the Darkly Glass variant. The transparency levels are inspired by [Neikon's GitHub stylesheet](https://github.com/Neikon/my-internet/blob/main/websites/github.com.css). NeiDarkly is distributed under GPL-2.0-or-later. See [COPYING](COPYING).
