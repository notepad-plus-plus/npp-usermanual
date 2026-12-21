---
title: Syntax Highlighting - User Defined Languages
weight: 100
---

## What are User Defined Languages

Notepad++ comes prepackaged with many Language lexers, which apply syntax highlighting to source code or textual data.  However, not every possible language or formatting style is available.  Enter the **U**ser **D**efined **L**anguages (or "UDL" for short): the UDL interface allows the user to define rules for formatting normal text, keywords, comments, numbers; to define delimiters (like quotes around strings or parentheses around lists) which will cause text between those delimiters to be formatted; and to define symbols or keywords that can be used to allow folding (on-demand hiding and unhiding of blocks of code or text).

## UDL Dialog Box or Window

The **Languages** menu on the menu-bar includes the list of built-in languages, and below those are a separator followed by **Define Your Language...** and a list of any UDL that have been already defined.

Using **Languages > Define Your Language...** will bring up a dialog box (which can be docked as a pane in the Notepad++ Window, or can be a floating dialog box).

The main pulldowns and buttons are available, whichever configuration tab is active:
* ![](../images/udl-main.png)
* **User Language** pulldown lists all the existing UDL will allow you to select the UDL you would like to edit or examine.  There is a special entry for the default UDL, called **User Defined Language** here (though it shows up in the Notepad++ **Languages** menu as **User-Defined**), which can be used as a template for other UDL.
* **Create new...** will copy the default **User Defined Language** stylings and rules to a new name.
* **Save as...** will copy the currently-selected UDL, with all its stylings and rules, to a new name.
    - Please note: [Naming your UDL is required](#naming-and-saving), either using **Create new...** or **Save as...**.  Any changes made to the default **User Language: `User Defined Language`** entry will be lost when you exit Notepad++.
* **Import...** will [import](#import-a-udl) a UDL XML file into your current instance ([see below](#import-a-udl)).
* **Export...** will save a UDL XML file to a location of your choosing; you can then share this with others, so that they can [import](#import-a-udl) your UDL for their own use.
* **Dock** or **Undock** will toggle whether the UDL dialog is a standalone dialog, or docked in the Notepad++ window.
* **☐ Ignore Case** will make the various keywords ignore case while matching.
* **☐ Transparency** (when not docked) will make the dialog box semi-transparent; the slider bar changes from virtually invisible (all the way to the left) to mostly opaque (all the way to the right); if you want it completely opaque (no transparency), uncheck the box.

When a UDL other than the default **User Defined Language** is selected in the pulldown, the following will also be available:

* ![](../images/udl-named.png)
* **Rename** will rename the currently-selected UDL.
* **Remove** will delete the currently-selected UDL.
* **Ext.: ____** will accept a list of zero or more extensions (without the period).  Files that match these extensions will be interpreted as belonging to the currently-selected UDL, and will be styled appropriately.  These extensions override the default extensions for pre-defined **Languages**, so if your UDL's extension conflicts with another language's extension, the UDL will take priority.  For example **Ext.: `md mkdn`** will associate `file.mkdn` or `something.md` with your selected UDL.

_Note:_ Starting in v8.9.9, new UDLs (definitions started from the **Create new...** button, or when the default **User Defined Language** is selected and **Save As** button is used) will default to use the active [Theme](../themes/)'s foreground, transparent background, and no bold/italic/underline to start with.  (In v8.9.8.1 and earlier, regardless of theme or [Dark Mode](../preferences/#dark-mode), the UDL stylers would default to black text on white background, with bold/italic/underline all enabled.)

### UDL Configuration Tabs

The "Details" links throughout this section will give additional information on how each of the fields in the UDL dialog will affect the syntax highlighting.  You should start with the [Details: Parsing](../udl/introduction/) to find out more on the order that UDL parsing occurs

* The **Folder & Default** tab allows setting the default style, setting up keywords (or characters) that will allow code folding, and setting up styles for those keywords.  The **Open**, **Middle**, and **Close** boxes under each folding-type define the triggers for the start, middle, and end of folding.  For example, with `if`, `else`, and `endif`, it will define fold regions so that you can fold from `if` to `else`, from `else` to `endif`, and (assuming there is no `else` clause) from `if` to `endif`.  **Folding in comment** allows comments to include folding; **Folding in code 1 style** allows the triggers to be touching something else (so with a trigger of `{`, it will match `if{` or `if {`), whereas **Folding in code 2 style** requires there be whitespace around the trigger (so `if{` would _not_ match an **Open**-trigger of `{`).
    - [⇒ Details: Default Style](../udl/default/)
    - [⇒ Details: Folding in Code](../udl/folding-in-code/)
    - [⇒ Details: Folding in Comment](../udl/folding-in-comment/)

* The **Keywords List** tab allows defining eight (8) different groups of keywords, so you can style different groups of words differently (like built-in functions vs. flow control keywords).  Separate each keyword by a space (and that means that spaces are not allowed in keywords unless you put quotes around the phrase).  If **☐ Prefix Mode** is checked for a given group, that means that it will match anything that _starts_ with your string (so a keyword of `for` would match `for`, `forth`, and `format` if that option is checked).

    As a point of interest, you shouldn't have a given keyword in more than one keyword-group _or_ folder-group.  If you want `if`/`else`/`endif` to cause block-folding, do not also put them in one of your keyword-groups.

    - [⇒ Details: Keywords](../udl/keywords/)


* The **Comment & Number** tab allows setting styles for comments and for numbers.
    * **Line Comment Position** allows you to decide whether "line comments" can start anywhere on the line, must start at the beginning, or can start anywhere on the line as long as it's only whitespace before the comment.
    * **☐ Allow folding of comments** will allow comments to be foldable.
    * **Comment line style** defines the style  for "line comments" -- comments that proceed from the opening-trigger to the end of the line.
    * **Comment style** defines the style for multiline-comments.
        - [⇒ Details: Comments](../udl/comments/)
    * **Number style** defines the style for numbers.  The various **Prefix**es, **Suffix**es, and **Extra**s allow you to define extra numeric representations (useful for hexadecimal, binary, octal and similar representations, as well as for defining currency as a number).  The **Range** allows you to define a syntax for ranges, so that two numbers with a listed symbol in between will still be treated as a number.  (However, there may be conflicts if the **Range** setting matches one from **Operators & Delimiters**)
        - [⇒ Details: Numbers](../udl/numbers/)

* The **Operators & Delimiters** tab allows setting styles for operators and for delimiter pairs
    * **Operators 1** and **Operators 2** define two groups of operators (usually math and math-like operators).  The first defines operators that will be matched even if they are touching other characters (allowing `1+2`), whereas the second defines operators that must contain spaces to be recognized (like `1 + 2`).
        - [⇒ Details: Operators](../udl/operators/)
    * The various **Delimiter** styles are pairs of **Open** and **Close** characters, where those characters and whatever comes between them will be styled per the rules defined for that entry.  This is useful for styling strings, parenthesized parameter lists, bracketed expressions, and anything else where it can have a .  The **Escape** entry allows defining a way of "escaping" the character so that the delimiter pair is not prematurely closed (such as `"` / `\` / `"` allowing `"this \" is an embedded quote character inside a string, escaped by the backslash"`).
        - [⇒ Details: Delimiters](../udl/delimiters/)

#### Unicode Support

The UDL interface and underlying lexer was designed in the early days of Notepad++, before good Unicode support was implemented, so the User Defined Language system does not fully support Unicode characters beyond what's available in the current ANSI codepage (255 characters).  Unicode can be used in some locations, like the keywords and the Numbers-style Extras 1; but many other places, like Operators & Delimiters, or Comments, or Folding, do not work with characters beyond codepoint 255.  If Unicode characters in your operators or delimiters is a requirement for you, you should consider using an existing plugin (such as a scripting plugin or [EnhanceAnyLexer](https://github.com/Ekopalypse/EnhanceAnyLexer/)) to add _additional_ text highlighting based on the active language, or write your own plugin to add highlighting in any way you choose.  (Also, if you have the coding skills necessary to update Notepad++'s codebase to allow UDL to use Unicode, without causing any regressions, you might consider submitting a PR, as it could close [multiple](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/6014 "#6014") [open](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/8562 "#8562") [issues](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/12161 "#12161").)

### UDL Styler

Each of the categories of keywords, folding, operators, comments, and the like have a **Styler** button, which pops up the **Styler Dialog** for editing the font, color, and nesting properties of that category.

- Font Options: this section sets the font and colors
    - `Name`: Sets a particular font for this style.  If left blank, this style will inherit from the UDL's **Folder & Default > Default Style**.  If **Folder & Default > Default Style** is not set, the UDL will inherit from your active theme's **Global Style > Default Style**.
    - `Size`: Sets the font size for this style.  If left blank, this style will inherit from the UDL's **Folder & Default > Default Style**.  If **Folder & Default > Default Style** is not set, the UDL will inherit from the active theme's **Global Style > Default Style**.
    - `☐ Bold`, `☐ Italic`, `☐ Underline`: Sets the extra decoration for this style.  The checkmark indicates that the decoration will be active.
    - `Foreground color`, `Background color`: Sets the foreground and background color for text that uses this style.
       - Left click on the color to bring up the standard color guide, and clicking **More Colours** from there will bring up the full Windows Color Picker dialog
       - If you right click on the color, it will toggle diagonal stripes through the color box.  If those stripes are there, this still will not set its own color, and instead inherit from the UDL's **Folder & Default > Default Style**.  (The UDL's Default Style will inherit from the active theme's **Global Style > Default Style** if it has the stripes.)
       - `☐ Transparent`: If you toggle this checkmark under each of the colors, it will mark the diagonal stripes just like a right click for that color (and a right click on the color box will toggle this checkmark), and carries the same meaning, where this color will inherit from the UDL's Default Style, or the UDL Default Style will inherit from the theme's Default Style.
- Nesting Options: For the comment styles and delimiter styles, you can control "nesting".
    - Nesting indicates what can be "contained within" the active style.  Since delimiters and comments define a range of text that's inside, normally _everything_ inside that will be colored according to the delimiter's style.  However, if you checkmark Nesting for a given category of delimiters, keywords, comments, or numbers, it means that the category selected will get the color defined by that category's style, rather than being colored like the rest of the category it's contained within.
    - That may be confusing.  Here is an example: Your UDL sets numbers to have a red foreground, and sets the Delimiter 1 = Open:`(` / Close:`)` to have a green foreground.  Normally, this would mean that numbers between parentheses, like `(5)` would be green, because they are inside the Delimiter 1 pair.  But if Delimiter 1's style has a checkmark for `☑ Numbers`, then any numbers between the parentheses will be red, while the parentheses themselves (and other text between the parentheses) will be green.
    - You can have as many or as few of the categories set for nesting in each of the delimiter and comment styles.
    - You cannot enable nesting "inside" keywords, operators, or folding categories, because you cannot have another piece of text "inside" of a keyword or operator or folding word or symbol.
       - One might argue that the folding categories do have an "inside", between the folding words or symbols.  However, only the folding words or symbols themselves get the style applied; the text between folding words or symbols takes on the UDL's default or whatever other style category applies.  Thinking of it another way, folding categories essentially always have nesting enabled for all the categories, because any of the categories will be styled when found inside a folding range.

## Naming and Saving

If you use the GUI to create a new User Defined Language using **Language > User Defined Languages > Define My Language...**, you _must_ use the **Create new...** or **Save as...** button to give it a name. If you leave it with the default `User Defined Language` from the original **User language:** pulldown menu, when you exit Notepad++, Notepad++ will forget all your changes and that language will no longer exist.

If you select an existing UDL from the **User language:** pulldown (or after you have used **Save as...** to give your new UDL a name), any changes you make to that UDL after that point will apply _immediately_ to that language, so you can watch the formatting or keywords change as you make the changes.  Then, when you exit Notepad++, those changes will _automatically_ be saved permanently to the UDL definition file; there is no **Save** button for UDL, because the saves happen automatically.  Once you have a name for a UDL, you no longer need to use the **Save as...** button (and in fact, using that button again will create a duplicate UDL with a new name).

When you use **Create new...** or **Save as...**, it will save it in the `userDefineLang.xml`, as described in more detail in [UDL File Locations](#udl-file-locations).  If you want it to reside in a separate file instead of the default file, follow the instructions in [Keeping UDL Files Separate](#keeping-udl-files-separate).

Summary:

| Screenshot | Description |
|---|---|
| ![](../images/udl-main.png) | Changes made to this UDL will _not_ be present the next time you run Notepad++, because it's the default `User Defined Language` UDL, which is never saved. |
| ![](../images/udl-named.png) | Changes made to this UDL _will_ be present the next time you run Notepad++, because it's been named `MyLanguageName`. |


Changes made will be saved to the UDL definition on disk as soon as the dialog or docked panel is closed.  (New to v8.9.9.2. In earlier versions, changes to UDL would be saved when Notepad++ exited.)

If you call a UDL the exact same name as the menu entry for a built-in language, then that UDL will take precedence over the built-in language with the same name, when loaded as part of a session (including the default session).  (New to v8.9.9.2.  In earlier versions, the built-in language took priority.)  This is similar to the behavior that if you define an extension for a UDL, that extension mapping will take priority over the same extension being mapped to a built-in language.

## UDL File Locations

If you created or imported a UDL using the **User Defined Languages** dialog inside Notepad++, they will be in the `userDefineLang.xml` file.  This single file often holds multiple UDL definitions.

1. `%AppData%\Notepad++\userDefineLang.xml`: This is the default location for most Notepad++ installations.
2. `<notepad++_directory>\userDefineLang.xml`: This is the location for portable versions, or if you turned on "local configuration mode" (or unchecked `Use %AppData%`) during the installation.  `<notepad++_directory>` refers to whatever folder the `notepad++.exe` application executable is located.
3. `<alternate_directory>\userDefineLang.xml`: This is the location when using Cloud Configuration or `-settingsDir` option, as described in the [Config Files Location](../config-files/#configuration-files-location).  `<alternate_directory>` refers to whatever directory you set the alternate configuration to use.

Individual UDL files can also be stored in one of the `userDefineLangs\` subfolders (listed below).  Each XML file in the `userDefineLangs\` folder is used to define one or more UDL.  (The default UDL definitions that ship with Notepad++ for Markdown highlighting are stored in that directory.)

1. `%AppData%\Notepad++\userDefineLangs\`: This is the default location for most Notepad++ installations.
2. `<notepad++_directory>\userDefineLangs\`: This is the location for portable versions, or if you turned on "local configuration mode" (or unchecked `Use %AppData%`) during the installation.  `<notepad++_directory>` refers to whatever folder the `notepad++.exe` application executable is located.
3. `<alternate_directory>\userDefineLangs\`: This is the location when using Cloud Configuration or `-settingsDir` option, as described in the [Config Files Location](../config-files/#configuration-files-location).  `<alternate_directory>` refers to whatever directory you set the alternate configuration to use.

### Keeping UDL Files Separate

As mentioned, Notepad++ will default to using the `userDefineLang.xml` file to hold all created or imported UDL.  If you prefer to make use of the `userDefineLangs\` subfolder instead, you can use the following sequence from the UDL dialog:

1. Use **Create New** (or **Save As**), and give it a name (`MyName` in this example).
    - If you want to move an existing UDL from `userDefineLang.xml` to a separate file, instead of creating a new one, pick that existing UDL from the pulldown instead of using **Create New** or **SaveAs**.
2. Use **Export**, and save to `...\userDefineLangs\MyName.xml` (where `...` is based on your active [UDL File Location](#udl-file-locations)).
3. Use **Remove** to delete the current copy of `MyName` from the UDL dialog.
    - If you skip this step, you will have two copies of the same UDL name in step 5, which would be problematic.
4. Exit Notepad++ and restart.
5. **Language > MyName** will exist.
6. To continue to define your language, go to **Language > User Defined Language > Define Your Language** and pick `MyName` from the pulldown, then edit the UDL settings to match your desired behavior.

## UDL and Themes

The User Defined Languages are (mostly) _not_ affected by your [active theme](../preferences/#style-configurator).  This means that if you change theme (including going to [Dark Mode](../preferences/#dark-mode) which changes the theme to `DarkModeDefault` -- but see [UDL and Dark Mode (below)](#udl-and-dark-mode)), you might have to edit your UDL colors to be readable.  The UDL doesn't override most of the settings in the [Style Configurator's "Global Styles"](../preferences/#global-styles) settings for the active theme, so some of the settings might make your UDL colors hard to read:

* the UDL overrides the foreground color for text, and the background color for text (if transparency is not activated); however, the UDL does _not_ override the background color for spaces or the blank space that fills the unused portions of the editor view, so if your UDL default background does not match the theme's default background, the UDL-based document may look strange
* the UDL does not override the **Selected text colour** or **current line background**, so if your UDL's colors do not provide good contrast with these settings from the theme, selected text will be hard to read

Since you can set the colors of a UDL to whatever you want, you can manually make it match your theme.  In all, it is best to set the UDL's **Folder & Default > Default Style** to match the foreground and background colors of your active theme, which should balance well with the other of the theme's Global Styles settings.  Further, setting keywords groups and numbers and comments and operators to match the settings for the keywords, numbers, and comments of the other languages that you use in your active theme will help make UDL files fit the active theme better.

If you don't want to override the foreground and/or background text color for some parts of your UDL, activate transparency for those styles. This allows you to create an UDL that works for multiple themes. For example, activate transparency for background and foreground color of your UDL default style,  then activate transparency for background color of your keywords too, and select a foreground color for your keywords that works for multiple themes.

If you want to define multiple UDL using the same basic color scheme as your active theme, you can start by setting the colors of the default **User Defined Language**, then **Create New** for each UDL that you want to match that scheme, customizing the rules for each new UDL.  (As soon as you exit Notepad++, the changes to the default UDL will be lost, but all the themes that you created from that will keep the colors they inherited.)

## UDL and Dark Mode

Notepad++ has had the ability to have two copies of the same UDL, one for Dark and one for Light.  Notepad++ even distributes an example of that, with the Markdown UDL files.  If Notepad++ is in Dark Mode when you load a markdown file, it will use `Markdown (preinstalled dark mode)`; if Notepad++ is in Light Mode when you load a markdown file, it will use `Markdown (preinstalled)` (the light-mode UDL).  This is done by having the light mode definition use:
```
<UserLang name="Markdown (preinstalled)" ext="md markdown" udlVersion="2.1">
```
and the dark mode definition use
```
<UserLang name="Markdown (preinstalled dark mode)" ext="md markdown" darkModeTheme="yes" udlVersion="2.1">
```
So if you create two copies of your UDL, with a different name field, but same extension list, then add the `darkModeTheme="yes"` to the XML definition for the dark mode variant, but don't have that attribute for the light-mode variant of the definition, Notepad++ correctly picks the right UDL variant for your mode.  (There is no way to set `darkModeTheme="yes"` from the **Define Your Language dialog**, so it has to be done by editing the XML directly.)

When you switch back and forth between Light and Dark mode, if you have both UDL versions defined, Notepad++ will automatically switch you to the right light/dark version of the UDL.  (New to v8.9.9.2.  In previous versions, if you change back and forth between Light and Dark modes, an already-opened UDL-based file will not change to the other color scheme; though if you close and re-open the file, it will honor whichever mode Notepad++ is currently in).

## Import a UDL

The internet has plenty of Notepad++ UDL xml files.  Once you have the XML, you can then import it into your Notepad++, so that you can use that UDL yourself.  There are two main ways to do this:

1. Copy the XML into the [appropriate `userDefineLangs` subfolder](#udl-file-locations). Exit all instances of Notepad++ and reload, then the new UDL will be available.

2. Use the **Import...** button, navigate to the source XML, and the UDL will be immediately available.

The differences between those two methods are when the UDL will be available to Notepad++, and which config file will hold that UDL, per [UDL File Locations](#udl-file-locations).

### User Defined Languages Collection

Throughout the history of Notepad++, many UDL files have been created by Notepad++ users and made publicly available.  There is once again a centralized [User Defined Languages Collection](https://github.com/notepad-plus-plus/userDefinedLanguages).

https://github.com/notepad-plus-plus/userDefinedLanguages

This central Collection is a convenient location for UDL-users to find new UDL files, and for UDL-authors to share their UDL files with the whole Notepad++ community.  The Collection includes instructions for how to use the files, as well as how to submit new UDL to the Collection -- but essentially, if you download them into the `userDefineLangs\` subfolder, as described in [Import a UDL](#import-a-udl), and restart Notepad++, you will have access to that UDL.

## UDL Configuration File Contents

It is intended that UDL are edited using the GUI dialog boxes.  However, if you are the type of user who likes to configure Notepad++ through the configuration files, it is possible.  Please see the [Configuration Files Details](https://npp-user-manual.org/docs/config-files/#editing-configuration-files) for a description of the sequence for properly editing any of the config files, including the UDL definition files.

UDL definition XML files need to be encoded as UTF-8 with no BOM (see [Config File Encoding](../config-files/#configuration-file-encoding)).

Most of the settings in the UDL definition files correspond directly to the names seen in the **User Defined Languages** dialog box, or the **Styler** sub-dialog.  The `<KeywordLists>` section defines the keywords or symbols for each highlighting category.  The `<Styles>` section defines the text styling (color, font, weight, and decoration) for each highlighting category.  The `<WordsStyle>` `fontStyle` attribute encodes the setting of the **Bold**, **Italic**, and **Underline** checkboxes from the **Styler** dialog, using the sum of **Bold**=1, **Italic**=2, and **Underline**=4 (so something with all three checkboxes set would have `fontStyle="7"`).  The `nesting` attribute similarly encodes the various nesting checkboxes from the **Styler** dialog with a sum of the values below, and indicate which styles will nest properly inside the active style:

| Checkbox    | Value |   | Checkbox  | Value  |   | Checkbox     | Value    |
|-------------|------:|---|-----------|-------:|---|--------------|---------:|
| Delimiter 1 | 1     |   | Keyword 1 | 1024   |   | Comment      | 256      |
| Delimiter 2 | 2     |   | Keyword 2 | 2048   |   | Comment Line | 512      |
| Delimiter 3 | 4     |   | Keyword 3 | 4096   |   | Operators 1  | 16777216 |
| Delimiter 4 | 8     |   | Keyword 4 | 8192   |   | Operators 2  | 33554432 |
| Delimiter 5 | 16    |   | Keyword 5 | 16384  |   | Numbers      | 67108864 |
| Delimiter 6 | 32    |   | Keyword 6 | 32768  |   |              |          |
| Delimiter 7 | 64    |   | Keyword 7 | 65536  |   |              |          |
| Delimiter 8 | 128   |   | Keyword 8 | 131072 |   |              |          |

The `<WordsStyle>` `colorStyle` attribute decides whether to use the defined colors from `fgColor` and `bgColor` attributes, or to use the default color setting (from **Settings > Style Configurator > Global Styles > Default Style**, _not_ from the UDL's default style).  The attribute should be set to one of the following:

* No `colorStyle` attribute: this style will use both the `fgColor` and `bgColor` attributes from this `<WordsStyle>` item (standard behavior)
* Set `colorStyle="2"`: this style will inherit the foreground color from the Default style, and use the `bgColor` value as the background color (equivalent to right-clicking the foreground color in the UDL styler dialog box)
* Set `colorStyle="1"`: this style will inherit the background color from the Default style, and use the `fgColor` value as the foreground color (equivalent to right-clicking the background color in the UDL styler dialog box)
* Set `colorStyle="0"`: this style will inherit both the foreground and background colors from the Default style (equivalent to right-clicking both the foreground and background colors in the UDL styler dialog box)

### Validating User Defined Language defintion files

If you are developing a User Defined Definition by editing the raw XML file (instead of just using the UDL GUI interface) and would like to be able to validate that you have correct XML syntax while you are doing so, you can see the instructions in the [Notepad++ Community "Validating Config-File XML" FAQ](https://community.notepad-plus-plus.org/topic/24136/faq-desk-validating-config-file-xml "Community Forum FAQ: Validating Config-File XML").
