## Instructions for adding A11yFirst plugins to CKEditor

The following steps outline how to use the
[CKEditor Builder](https://ckeditor.com/cke4/builder) tool to produce a build that
includes the A11yFirst plugins. The mix of plugins that are added and removed
is based on the A11yFirst distribution builds.

There are other mixes of plugins that you may prefer. However, the configuration
outlined below represents a middle ground that starts with the Standard preset,
and then adds the five A11yFirst plugins along with some additional standard
plugins that we have found to be a good fit.

<!---
**Important Note:** Regardless of what mix of plugins you choose, please keep
in mind that four of the five A11yFirst plugins are replacements for standard
plugins. It is important that you remove those plugins from the build
configuration, as outlined in the following table.

| A11yFirst Plugin  | Replaces Standard Plugin       |
|-------------------|--------------------------------|
| `a11ystylescombo` | `stylescombo`                  |
| `a11yheading`     | `format`                       |
| `a11yfirsthelp`   | none                           |
| `a11yimage`       | `image`, `image2`, `easyimage` |
| `a11ylink`        | `link`                         |
--->

## CKEditor Builder step-by-step instructions

### Step 1. Choose the Standard preset

### Step 2. Add the following 5 plugins

| Plugin Name                   | Code Name         |
|-------------------------------|-------------------|
| A11yFirst Character Style     | `a11ystylescombo` |
| A11yFirst Heading / Paragraph | `a11yheading`     |
| A11yFirst Help                | `a11yfirsthelp`   |
| A11yFirst Image               | `a11yimage`       |
| A11yFirst Link                | `a11ylink`        |

### Step 3. Remove the following 4 plugins

**Note:** This step is important for avoiding conflicts between
plugins with similar functionality.

| Plugin Name         | Code Name        |
|---------------------|------------------|
| Format              | `format`         |
| Image               | `image`          |
| Link                | `link`           |
| Styles Combo        | `stylescombo`    |

### Step 4. Optionally add the following 7 plugins

| Plugin Name           | Code Name         |
|-----------------------|-------------------|
| Accessibility Checker | `a11ychecker`     |
| Code Snippet          | `codesnippet`     |
| Find / Replace        | `find`            |
| Justify               | `justify`         |
| Language              | `language`        |
| List Style            | `liststyle`       |
| Show Blocks           | `showblocks`      |

### Step 5. Optionally remove the following 7 plugins

| Plugin Name         | Code Name        |
|---------------------|------------------|
| File Browser        | `filebrowser`    |
| Floating Space      | `floatingspace`  |
| Horizontal Rule     | `horizontalrule` |
| Maximize            | `maximize`       |
| SpellCheckAsYouType | `scayt`          |
| Upload Image        | `uploadimage`    |
| WebSpellChecker     | `wsc`            |

### Step 6. Finalize by choosing skin and language

* We recommend using the default skin: `moono-lisa`
* Currently, `English` is the only language available for the A11yFirst plugins

### Step 7. Download the build

### Step 8. Configure the editor

The [Configuring CKEditor](https://github.com/a11yfirst/documentation/wiki/Configuring-CKEditor)
page provides a sample `config.js` file for CKEditor that is used in A11yFirst distributions.
