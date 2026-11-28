# Mod Menu Framework

Gives mods a configuration menu inside the game's own menus, in The Last of Us
Part I and The Last of Us Part II. It adds a Mod Configuration entry to the
game's Options page, in the main menu and the pause menu, built from the game's
own menu assets so it matches the shipped interface. Selecting it lists the
mods' pages; opening a mod's page lists that mod's settings.

A mod adds its page by dropping one `.menupage` file, which describes the mod's
settings and names the mod's ini. The framework does the menu work and edits
that ini directly, so a mod needs no menu code of its own.

Version 1.3.0, for The Last of Us Part I 1.1.5.0 (`tlou-i.exe`) and The Last
of Us Part II 1.6.10721.105 (`tlou-ii.exe`), both from Steam, with the version
numbers each game's Options menu shows. In `tlou-i-l.exe` and `tlou-ii-l.exe`,
and in any other version of the games, it does nothing, and says so in its
log.

It loads through
[Endure and Survive: Universal Mod Loader](https://github.com/mwith77/Endure-and-Survive)
(called TLOU Plugin Loader up to version 1.1.0), version 2.0.0 or later, and
does nothing without it.

The release ZIPs, one for each game, are on this repository's Releases page and
on Nexus Mods:
[The Last of Us Part I](https://www.nexusmods.com/thelastofuspart1/mods/227),
[The Last of Us Part II](https://www.nexusmods.com/thelastofuspart2/mods/869).
The loader is on Nexus Mods for
[The Last of Us Part I](https://www.nexusmods.com/thelastofuspart1/mods/226)
and [The Last of Us Part II](https://www.nexusmods.com/thelastofuspart2/mods/868).

## What changed in 1.3.0

- Pages with tabs, built as the game builds its own Controls page.
- Overlay pages, drawn centred over the page they are opened from.
- The title bar shows where a page was opened from: OPTIONS | MOD
  CONFIGURATION, then MOD CONFIGURATION | the mod's page, then the mod's page |
  a submenu.
- Keybind rows as the game's Customise Controls rows: a key, a second key and a
  controller button, each with its own default, mouse buttons, Unbind, and
  boxes that must be set.
- New rows: Heading, KeybindHeading, Separator and Text.
- Several blocks may name one setting; names and settings files without
  sections.
- Step bands for sliders.
- `//` comments in menupages.
- Presets are set on the controls they set (PresetID, PresetNames,
  PresetDefault, PresetControlID, PresetValue). 1.2.0's PresetValues and
  PresetOff are no longer read.
- Rows as tall as their titles. A page under a full-screen page gives up its
  rows until it is shown again, and a page that would take the game too close
  to its limit of objects does not open (PAGE NOT OPENED).
- While a mod's page is open, the Options menu's version line shows the mod's
  name and version.
- While the framework starts, a locked row's default waits to be written into
  a mod's settings file until the loader has started that mod's plugin.
- Two exports for plugins: `ModMenuShowMessageBox` and `ModMenuSetOpeningTab`.
- Within one change each settings file is read once and written once, so
  choosing a preset no longer makes a long frame.
- Room for 4,096 settings in 4,096 blocks and 4,096 menupages.
  `extraSourceSlots` and `maxFrameworkSources` default to 1024 (were 512) and
  are now only minimums.
- A page shows Reset to Defaults only when one of its rows holds a value it
  would put back; a page of buttons shows only Back.
- A slider limit or a SelectorCount written as a calculation is used only once
  it can be worked out.
- Fixed: two blocks with the same key in different sections, or in different
  settings files, were one setting; a Logarithmic slider starting at 0.7 or 0.9
  showed two stops with the same value; a description whose text changes with
  the settings filled the framework's store of texts.
- The build script is `build_framework.bat` (was
  `build_mod_menu_framework.bat`).

## Files

| File | Contents |
| --- | --- |
| `mod_menu_framework.cpp` | The framework: builds the menu pages and edits each mod's ini. |
| `mod_menu_framework.rc` | The version resource, and `mod_menu_framework.ini` built into the DLL as its default settings. |
| `mod_menu_framework.ini` | The framework's own settings: the Mod Configuration entry's position; the colour, the blank lines before it and the bold of the text shown under a locked setting; the least number of data sources made. |
| `tlou_plugin_sdk.h` | The loader header the framework includes (Endure and Survive 2.0.0's). |
| `build_framework.bat` | Builds the DLL. |
| `Part I\mod_menu_framework.menupage`, `Part II\mod_menu_framework.menupage` | The framework's own settings page, one for each game. |
| `Game Menus\options.menupage`, `Game Menus\Menu Templates\` | The Options page with the Mod Configuration entry, and the layouts the framework builds its menus from. |
| `Examples\` | The feature examples: four menupages and the two settings files they edit, showing every feature of the format. |
| `menupage.xml` | A Notepad++ language for menupages. |

## Building

From the x64 Native Tools Command Prompt for Visual Studio, which provides
`cl` and `rc`, run `build_framework.bat` in this folder. It builds
`mod_menu_framework.dll` and its map, `mod_menu_framework.map`.

## Installing

Laid out as it goes into the game folder, under a folder of its own in `Mods`:

    Mods\Mod Menu Framework\                mod_menu_framework.dll
    Mods\Mod Menu Framework\Mod Menus\      mod_menu_framework.menupage (that game's page)
    Mods\Mod Menu Framework\Game Menus\     options.menupage and Menu Templates

Each game's release ZIP holds these files under `Mods`, and is extracted into
that game's folder, the one holding `tlou-i.exe` or `tlou-ii.exe`. It needs
Endure and Survive: Universal Mod Loader 2.0.0 or later in the same game, which
loads it.

At its first start the framework writes `mod_menu_framework.ini` beside its
DLL where it is missing or empty, and adds any setting it lacks, so updating
never resets it. Beside it the framework keeps `Mod_Settings_Cache.ini`, which
holds what it puts aside, such as the values of locked settings. A mod adds its
page by putting its `.menupage` in `Mods\Mod Menu Framework\Mod Menus`.

The framework's own page, MOD MENU FRAMEWORK, has one setting, Menu position:
which entry of the Options page the Mod Configuration entry is drawn after. The
pages are built when the game starts, so a change takes effect at the next
start.

Updating from 1.2.0:

1. Update the loader to Endure and Survive: Universal Mod Loader 2.0.0, as its
   README says.
2. Copy the files of the 1.3.0 ZIP over the old ones. Only
   `mod_menu_framework.dll` differs from 1.2.0: `Game Menus` and the
   framework's own page are unchanged.
3. `mod_menu_framework.ini`, `Mod_Settings_Cache.ini` and the mods' settings
   files are kept. A `mod_menu_framework.ini` kept from 1.2.0 keeps its
   `extraSourceSlots` and `maxFrameworkSources` of 512, which no longer limit
   the pages.

A mod page whose presets are written in 1.2.0's form (PresetValues,
PresetOff) shows no Preset row under 1.3.0 until it is written in the new form;
the log names each such block.

Uninstalling is deleting `Mods\Mod Menu Framework`, which also removes the
pages other mods put in its `Mod Menus` folder; settings files in the mods' own
folders stay. No file of the game's own is changed, and nothing in a save
depends on the framework.

## Writing a mod page

A `.menupage` names the mod, points at the mod's ini, and lists each setting as
a control with its ini key, default and description. The framework draws the
page and writes each change straight to the named ini. The mod reads its ini as
it normally would. The framework reads every menupage when the game starts, so
a changed page shows from the next start. The pages in `Examples` show every
feature, each with comments on how it is written.

Each game has its own `Mods` folder, so a mod made for both games puts a page
into each game's `Mods\Mod Menu Framework\Mod Menus`; the two may be
identical. This folder keeps the framework's own page that way, in `Part I`
and `Part II`.

Every key is followed by its value in square brackets, and blocks stand in
curly brackets. A short page:

    DefineMenuPage: [MY MOD]
    ConfigurationFile: [My Mod\my_mod.ini]
    Content: {
        {   ItemType: [Control]
            ControlTitle: [Enable My Mod]
            Section: [settings]
            SettingName: [enabled]
            ControlType: [Toggle]
            ToggleDisabledValue: ["OFF" = 0]
            ToggleEnabledValue: ["ON" = 1]
            DefaultValue: [1]
            MarkAsModified: [True]
            ControlDescription: [Switches My Mod on and off.]
        }
    }

The keys at the top of a menupage:

| Key | What it is |
| --- | --- |
| `DefineMenuPage` | The page's title: the label of its button on the MOD CONFIGURATION list, and the heading at the top of the page. |
| `ConfigurationFile` | The settings file the page's controls read and write. A name alone is a file beside `mod_menu_framework.dll`; a name with a backslash, such as `[My Mod\my_mod.ini]`, is a path inside the game's `Mods` folder. |
| `PageType` | `Fullscreen` (the default), `Overlay` or `Fullscreen-With-Tabs`; see below. `OpenAs`, its older name, is still read and takes `Fullscreen` and `Overlay`. |
| `MenuTemplate` | The layout the page is built on, a file of `Game Menus\Menu Templates` named without its `.json`. Left out, `page-framework` is used; a page that names a template is built from it alone, so a page that is to open as an overlay leaves the key out. |
| `ReplacesPage` | Makes a page stand in for one of the game's own pages, named as the game names it. It belongs in a menupage in `Game Menus`, whose pages are not listed on MOD CONFIGURATION, as `options.menupage` shows. |
| `Formula` | A calculation of the page's own, written `name(inputs) = calculation`, which any value on the page may use as it uses a function. One formula to each `Formula` key. |
| `Content` | The page's blocks. |

Each block states its `ItemType`; a block without one, or with a key the
format does not have, is skipped and named in the log.

| ItemType | What it is |
| --- | --- |
| `Control` | A setting's row. Its `ControlType` says which kind. |
| `Submenu` | A button, labelled with `SubmenuTitle`, that opens a page of its own holding the blocks in its `Content`. |
| `PageLink` | A button, labelled with `PageTitle`, that opens another page: `ModPage` names another menupage of `Mod Menus` by its file name without `.menupage`, and `PageName` any page as the game names it. `PageTextId` labels the button with one of the game's own texts, and `PageDataSource` names a data source of the game's that decides whether the button is shown. |
| `List` | Several entries kept in one setting, separated by commas. Each block of its `ListItems` draws one row. `ListDependency` locks all of them while its condition does not hold, and `ListDependencyDescription` is the text shown meanwhile. |
| `ListControl` | A Toggle that belongs to a List: while it is ON, its `ListItemValue` is one of the List's entries. A `ListItemValue` written as a block, `[{ ... }]`, links a control to the entry: while the entry is ON, the List holds that control's value. |
| `Heading` | A title with a line beside it, `HeadingTitle`, drawn as written. It holds no value and cannot be chosen. |
| `KeybindHeading` | The heading the game's Customise Controls page has over its keybind rows, with the keyboard-and-mouse icon over the two key boxes and the controller icon over the third. It takes `HeadingTitle`. |
| `Separator` | A plain line across the page. |
| `Text` | A row that can be chosen, showing its title (`ControlTitle`) and its description (`ControlDescription`), with no setting. |
| `Tab` | One tab of a page with tabs; see below. |

A Heading or KeybindHeading takes, besides its `HeadingTitle`, only
`PageIndex`, `PageIndexSetting` and `BlockId`, and a Separator only those
three. A Text takes `ControlTitle`, `ControlDescription`, `DescriptionHTML`,
`PageIndex`, `PageIndexSetting` and `BlockId`, and its title and description
are never worked out as calculations.

A control's `ControlType` is one of these:

| ControlType | What it is |
| --- | --- |
| `Toggle` | Two values, such as OFF and ON: `ToggleDisabledValue` and `ToggleEnabledValue`, each written `["label" = value]`. |
| `Selector` | A list of named values, up to 12: `SelectorValues: ["Low" = 1, "High" = 2]`. Or `SelectorCount`, the number of options as a calculation, kept as 1, 2, 3 and so on, with `SelectorLabel` giving each option's label, `OPTION` standing for its number. |
| `Slider` | A number from `SliderMinValue` to `SliderMaxValue` (either may be a calculation), in steps of `SliderStepSize`: a number, `Logarithmic`, or step bands (below). `SliderSmallestStep` is the finest step a Logarithmic slider takes. `SliderValueText` can show text in place of the number, `VALUE` standing for it, for example `[IF(VALUE > 30, "Persistent", VALUE)]`. |
| `Preset` | A selector whose options each set several settings at once, followed by Custom; see below. |
| `Keybind` | A key, a second key and a controller button, set as on the game's Customise Controls page; see below. |

Other keys of a block:

- `ControlTitle`, `Section`, `SettingName` (the key in the settings file),
  `DefaultValue` (what Reset to Defaults puts back) and `ControlDescription`.
- `MarkAsModified: [True]` draws a bullet point beside the title while the
  value differs from its default.
- `ControlDependency` locks the row while its condition does not hold, and
  `ControlDependencyDescription` is the text shown under the description
  meanwhile. A condition compares with `=`, `!=`, `<`, `>`, `<=` and `>=`, and
  joins comparisons with AND, OR, XOR, NOT, NAND, NOR and XNOR, with brackets
  to group them. `ControlVisibility` hides the row while its condition does
  not hold.
- `DescriptionHTML: [False]` shows a description exactly as written. Left out,
  `<b>`, `<br>` and `<font color=...>` in it are read as markup.
- `PageIndex` places a row by number, lowest first; `PageIndexSetting` places
  it after the row whose `PageIndex` a control's value names (0 above them
  all).
- `InheritFromParent`, as a key's value, takes that value from the block this
  one stands in.
- Calculations: a title, a description, a `SettingName`, a `DefaultValue` or
  an option's label is worked out as a calculation when it begins with the name
  of a function or a Formula and a bracket. The functions are IF, IFS,
  IFERROR, CONCAT, FRACTION, LET, CHOOSE, SETTING and STEPUP, with `+ - * /`
  and brackets. A minus sign needs spaces around it: `a-b` is read as one name.
  A slider limit or a SelectorCount that cannot be worked out yet is not used
  until it can be.

### Page types and tabs

`PageType` is written at the top of a menupage, for the page itself, or on a
Submenu or PageLink, for the page its button opens.

- `Overlay` at the top of a menupage opens its page over the MOD CONFIGURATION
  list; on a Submenu or PageLink it opens that page over the page it is on. An
  overlay is drawn centred on the screen, as the game's Accessibility page is,
  with no heading or description pane, and the page under it stays in view. A
  row on an overlay opens its page full-screen, and a page with tabs or from
  `Game Menus` is always full-screen.
- `Fullscreen-With-Tabs` makes a page with tabs, built as the game builds its
  own Controls page. Its `Content` holds only `Tab` blocks, up to 15, each with
  a `TabTitle` drawn as written. Q and E, the bumpers on a controller, or a
  click on a tab's title change the tab, and only the tab shown is built.
  Reset to Defaults on a page with tabs resets every tab.

A Tab's rows are its own `Content`, or the rows of a block of another
menupage: `TabContentFile` names the menupage in `Mod Menus` and
`TabContentBlock` the `BlockId` written on that block (a Tab with `Content` of
its own, a Submenu without tabs, or a List). `BlockId` may be written on any
block, once in a file. A menupage used only for tab content gets no button on
the MOD CONFIGURATION list.

A page with tabs opens on its first tab, unless the button that opens it has
`FollowTabs: [True]` (a Submenu or PageLink, which then opens its page on the
tab with the title of the tab its button stands in), or the mod's plugin has
named a tab with `ModMenuSetOpeningTab` (below).

### Settings and sections

- A setting is its settings file, its section and its key: two sections may
  hold keys of the same name, and they are two settings.
- Several blocks may name one setting, for example a Selector for fixed steps
  and a Slider for fine tuning. Each is its own row, with its own options,
  limits, title, description, lock and visibility, and a change on one shows
  on the others at once. The setting's default is the first `DefaultValue` in
  reading order. A Selector or Toggle shows a value set on another of the
  setting's rows even where it is not one of its options, and its next press
  goes to the nearest option that way.
- In a condition or a calculation, a name written without a section means the
  block's own section, and `section.key` names another. On a block with no
  `Section`, a name is looked for among the controls of the settings file,
  then in the file's sections in order, and a key no section holds is added to
  `[settings]`.
- A settings file with no `[section]` lines can be used.

### Step bands

`SliderStepSize` may be a list of (step size,limit) pairs, such as
`[(0.1,5),(0.5,10),(1,20)]`: from `SliderMinValue` to 5 the slider moves by
0.1, from 5 to 10 by 0.5, and from 10 to 20 by 1. A list written wrongly, or
one whose last limit is below `SliderMaxValue`, writes one line in the log,
and the slider steps as `[Logarithmic]`.

### Keybinds

A Keybind row has three boxes, as the game's Customise Controls rows: a key
(`SettingName`), a second key (`SecondarySettingName`) and a controller button
(`ControllerSettingName`), each kept under its own name in the block's section.
A row without a second key or a controller button shows that box disabled.

- A key is kept as its Windows virtual-key code in hexadecimal (F9 is `0x78`);
  mouse buttons can be bound too. A controller button is kept as its name:
  `PadA`, `PadB`, `PadX`, `PadY`, `PadLB`, `PadRB`, `PadLT`, `PadRT`,
  `PadStart`, `PadBack`, `PadLS`, `PadRS`, `PadUp`, `PadDown`, `PadLeft` or
  `PadRight`. An empty box holds `0x00`, or `None` for the controller button.
- `DefaultValue`, `SecondaryDefaultValue` and `ControllerDefaultValue` are the
  three boxes' defaults; one left out puts its box back empty.
- The mouse pointer, or Left and Right, chooses a box, and a key is set by
  holding it. While a key is being set every other command is blocked but Esc,
  which cancels, as do 10 seconds with no key pressed. Unbind empties the
  chosen box.
- `KeybindAllowMenuKeys` and `KeybindAllowGameplayKeys` say whether a box may
  take a key the game already uses in its menus or in play; by default menu
  keys are allowed and gameplay keys are refused.
- `KeybindRequired: [Key, SecondKey, Controller]` names the boxes that must be
  set, any of the three in any order. An empty required box has a red outline,
  the description pane counts them ("1 UNBOUND BUTTON REMAINING"), the game's
  JUMP TO UNBOUND chooses the first, and leaving the page while one is empty
  asks first (INCOMPLETE KEYBINDS): Yes puts the page's keybinds back as they
  were when it opened, No stays. A box whose default is empty is not required,
  so Reset to Defaults never leaves a required box empty. A required box that
  is emptied and then locked takes back the last key it held, which is kept in
  `Mod_Settings_Cache.ini` from one start of the game to the next.

### Presets

A Preset block names its options in `PresetNames`, up to 11, numbered from 1,
and has an identifier, `PresetID` (letters, digits, `-` and `_`, at most 56,
used by no other Preset of any page). Each control a preset sets, on any page,
names the Preset in `PresetControlID` and gives its values in `PresetValue`,
one pair for each preset that sets it:

    PresetControlID: [mymodstrength]
    PresetValue: [(0, 3), (1, 1), (2, 6)]

0 stands for the settings' defaults and 1 for the first name in
`PresetNames`. A value is anything the control takes, a calculation included.
A preset sets up to 128 controls, and a control it gives no value keeps its
own. `PresetDefault` is the label shown while every control given a value for
0 holds that value (Default where it is not written); it is never offered as a
choice. `PresetCustomText` labels the option shown while the settings match no
preset (Custom where it is not written). A control changed by hand turns its
Preset to Custom, and Custom puts back the values set before. A Preset keeps no
value of its own, so it needs no `SettingName`.

### Comments

A line whose first characters, after spaces or tabs, are `//` is a comment, and
so is a `//` after a closing `]` or `}` on the same line, or at the end of a
line of `SelectorValues`, `PresetNames` or `PresetValue` that ends in a comma,
`}` or `]`. Anywhere else `//` is text. A UTF-8 byte-order mark at the start of
a menupage is stepped over.

### Limits

- Room for 4,096 settings in 4,096 blocks and 4,096 menupages.
- A menupage file up to 10 MB, its name without `.menupage` up to 63
  characters. Blocks nested more than 16 deep stop the page from loading.
- 15 tabs on a page; 12 options on a Selector; 11 names on a Preset, besides
  Custom; 128 controls set by one preset; a PresetID of up to 56 characters.
- In a title, a description or an option's label, a `|` must find a second `|`
  within 63 characters, with no space, tab or line break between them; and
  where the text is read as markup (a title or label always, a description
  unless `DescriptionHTML` is False), a `<` must find its `>` within 125
  characters. A page that breaks this is not loaded, since the game's text code
  would end the game on it.

### Pages written for earlier versions

A page that uses a key or a comment new in 1.3.0 needs 1.3.0. 1.2.0's preset
keys, PresetValues and PresetOff, are no longer read: a block holding them is
skipped and named in the log, and its page shows no Preset row until its
presets are written in the new form. Each key or block the framework cannot
read writes a MODPAGE line in the log, naming the page.

## For plugin authors

The framework's exports are found at run time with
`GetModuleHandleA("mod_menu_framework.dll")` and `GetProcAddress`; no header
file is needed. The loader starts plugins in its load order, so the framework
may not be loaded yet when a plugin starts.

### The version line

While a mod's page opened from the MOD CONFIGURATION list is shown, the version
line at the bottom left of the Options menu adds the page's title in capitals
and the mod's version, for example
`VER 1.1.5.0  -  ENDURE AND SURVIVE v2.0.0  -  MOD MENU FRAMEWORK v1.3.0`. The
version is the ProductVersion (FileVersion where there is none) of the version
resource of the first `.dll` in the mod's folder, or of its first `.asi` where
it has no `.dll`, shown as written. The mod's folder is the folder in `Mods`
that the page's `ConfigurationFile` names. A mod whose file has no version
resource, or a page other than the framework's own whose `ConfigurationFile`
names no folder, adds nothing; so a mod's DLL should carry a version resource.

### Settings files

While the framework starts, a locked row's default, and a value given back to
a row that was locked when the game last ran, are not written into a mod's
settings file: they wait until the file exists and the loader has started the
plugin in the mod's folder, or until the row is drawn or a setting is changed.

Within one change (a preset chosen, a value set together with the locks it
causes, or Reset to Defaults) each settings file is read once and written once,
at the end of the change, exactly as Windows' own ini functions would write it.
What another program writes to the file meanwhile is kept, except the settings
the change set.

### ModMenuSetOpeningTab

    typedef int (*ModMenuSetOpeningTabFn)(const char* configurationFile,
                                          const char* tabTitle);

Names the tab that the pages with tabs of a settings file open on, and the page
is then built on that tab. `configurationFile` is the page's
`ConfigurationFile` as its menupages write it, and `tabTitle` a `TabTitle`
(each up to 127 characters, compared ignoring case); a page without a tab of
that title opens on its first tab. An empty title clears it. It returns 1 when
the tab was kept, and 0 when it was not; the framework's log then says why. A
button with `FollowTabs: [True]` opens its page on the tab it follows instead.

### ModMenuShowMessageBox

Shows a message box of the mod's own on the menu the player is looking at: a
title, a question and one to four buttons, and tells the mod which button was
pressed. The mod declares the function's type itself:

    typedef void (*ModMenuMessageBoxAnswered)(int answer, void* context);
    typedef int (*ModMenuShowMessageBoxFn)(
        const char* title, const char* question,
        int buttonCount, const char* const* buttonWords, int focusedButton,
        ModMenuMessageBoxAnswered answered, void* context);

    HMODULE framework = GetModuleHandleA("mod_menu_framework.dll");
    ModMenuShowMessageBoxFn showMessageBox = framework
        ? (ModMenuShowMessageBoxFn)GetProcAddress(framework,
                                                  "ModMenuShowMessageBox")
        : nullptr;

The arguments:

- `title`: 1 to 40 characters, one line.
- `question`: 1 to 255 characters. A line feed becomes a line break.
- `buttonCount`: 1 to 4.
- `buttonWords`: that many texts, left to right on screen, each 1 to 16
  characters and one line.
- `focusedButton`: 1 to `buttonCount`, the button highlighted when the box
  opens.
- `answered`: the mod's answer function. It is required.
- `context`: any value of the mod's own, handed back unchanged to `answered`,
  so a mod can tell its boxes apart.

The texts are UTF-8 and must be well formed: no overlong forms, no surrogate
halves, nothing above U+10FFFF. Any letters are allowed, accented ones
included. Refused: control characters (U+0000 to U+001F, U+007F and U+0080 to
U+009F), except a line feed in the question, and the characters `| < > & [ ]`.
Lengths count characters, not bytes. Every text and the list of words are
copied during the call, so the caller may free them afterwards.

What the call returns:

- 1: the box was handed to the game, and `answered` will be called exactly
  once.
- 0: no box. `answered` is never called for this request, and the framework's
  log says why.

The answers given to `answered`:

- 1, 2, 3 or 4: the button pressed, counted in the order of `buttonWords`,
  which is left to right on screen. It comes at the press, inside the game's
  handling of it; the box is removed in the next frame.
- -1: closed without a button: BACK, or the box or its menu removed by the
  game. It comes when the game announces the removal, or from the framework's
  work once a frame for a box that went without the game saying so.
- 0 is never given.

Where a box opens: only on the main menu or on the pause menu. Everything else
counts as play and is refused: play itself, cinematics, the death screen; photo
mode, the cinema camera, eye direction and the colour picker; the backpack, the
workbench, collectible inspect and Part II's guitar and No Return run pages. A
box is also refused on the splash screens and at PRESS ANY BUTTON, while the
game shows a page on its sidebar, header or footer, while any other message box
is open (the game's own, or a page that acts as one), and while a box of this
export, from any mod, is still open.

The calling rules:

- Call only from the game's handling of a menu event (a hook on a page's or a
  button's handler, or on a page's Back), or from inside a button answer.
- Keep the return value, and do not make the call the last statement of a
  function. The framework names the calling DLL from the address the call
  returns to, and a call left as the last statement can be compiled as a jump,
  which names the wrong file.
- From a page's Back: the box is queued before the Back's own removal of the
  page, which then finds the box on top and is dropped by the game. So the page
  stays under the box and the Back is lost. A mod that wants the page kept puts
  a stand-in page in its place; otherwise it should expect the page to stay.
- From a button press whose game handling then opens or closes a page: hold
  the game's handling, or the game's page lands on top of the box, or its
  removal is lost.
- Never call from `Init`, from a thread of the mod's own, from a save worker,
  from the game's `ScriptManager::ListenerUpdate` (its work once a frame), or
  from inside a page's build (a data-source or set-up hook): the game holds
  that page stack's lock while it builds a page, the lock cannot be taken
  twice, and a second opening on that stack would wait for ever.
- Inside an answer, open and close pages only through the game's push and pop,
  never by destroying them: the game delivers the answer while it walks a list
  of up to 64 page addresses.
- A box asked for from inside a -1 answer is refused; one asked for from inside
  a button answer is allowed.
- The answer function must stay loaded until it is called. A plugin started by
  the loader is never unloaded; any other DLL must stay loaded until its
  answer.

## Examples

`Examples` holds the feature examples: four menupages that together show every
feature of the format, each with comments on how it is written, and the two
settings files they edit. Their settings are examples only; no mod reads them.
To try them, put them into a game's `Mods\Mod Menu Framework`:

    Mods\Mod Menu Framework\Mod Menus\    feature_examples.menupage
                                          feature_examples_overlay.menupage
                                          feature_examples_tab_content.menupage
                                          feature_examples_no_sections.menupage
    Mods\Mod Menu Framework\              feature_examples.ini
                                          feature_examples_no_sections.ini

The MOD CONFIGURATION list then shows FEATURE EXAMPLES, OVERLAY EXAMPLE and NO
SECTIONS EXAMPLE; `feature_examples_tab_content.menupage` is drawn only in the
tabs that take its rows. Deleting the six files takes the examples out again.

## Notepad++

`menupage.xml` is a Notepad++ user-defined language, Mod Menu Framework
Menupage, which colours a menupage's keys, values, functions and `//`
comments. To add it, open Language > User Defined Language > Define your
language... in Notepad++, press Import... and choose `menupage.xml`. Files
ending in `.menupage` then open in it.

## Logs

The framework keeps one log, `Mods\Mod Menu Framework\mod_menu_framework.log`,
newest line first, at most 1 MB, and writes only failures and errors.
