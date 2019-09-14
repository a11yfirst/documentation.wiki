# CKBuilder and A11yFirst

## Instructions for adding the A11yfirst plugins to CKEditor

### Recommended preset configuration

The following steps outline how to use CKBuilder to produce a recommended
plugins configuration based on the A11yFirst distribution builds.

There are other mixes of plugins that you may prefer. However, the configuration
outlined below is a middle ground config that starts with the Standard preset,
and then adds the five A11yFirst plugins along with some additional standard
plugins that we have found to be a good fit.

#### Step 1. Choose the Standard preset

#### Step 2. Remove the following 4 plugins (Important!)

| Plugin Name         | Code Name        |
|---------------------|------------------|
| Format              | `format`         |
| Image               | `image`          |
| Link                | `link`           |
| Styles Combo        | `stylescombo`    |

#### Step 3. Optionally remove the following 7 plugins:

| Plugin Name         | Code Name        |
|---------------------|------------------|
| File Browser        | `filebrowser`    |
| Floating Space      | `floatingspace`  |
| Horizontal Rule     | `horizontalrule` |
| Maximize            | `maximize`       |
| SpellCheckAsYouType | `scayt`          |
| Upload Image        | `uploadimage`    |
| WebSpellChecker     | `wsc`            |

#### Step 4. Add the following 5 plugins:

| Plugin Name                   | Code Name         |
|-------------------------------|-------------------|
| A11yFirst Character Style     | `a11ystylescombo` |
| A11yFirst Heading / Paragraph | `a11yheading`     |
| A11yFirst Help                | `a11yfirsthelp`   |
| A11yFirst Image               | `a11yimage`       |
| A11yFirst Link                | `a11ylink`        |

#### Step 5. Optionally add the following 7 plugins:

| Plugin Name           | Code Name         |
|-----------------------|-------------------|
| Accessibility Checker | `a11ychecker`     |
| Code Snippet          | `codesnippet`     |
| Find / Replace        | `find`            |
| Justify               | `justify`         |
| Language              | `language`        |
| List Style            | `liststyle`       |
| Show Blocks           | `showblocks`      |

**Important Note:** Regardless of what mix of plugins you choose, please keep
in mind that four of the five A11yFirst plugins are replacements for standard
plugins. It is important that those standard plugins are removed from the build,
as outlined in the following table.

| A11yFirst Plugin  | Replaces Standard Plugin |
|-------------------|--------------------------|
| `a11yheading`     | `format`                 |
| `a11ystylescombo` | `stylescombo`            |
| `a11ylink`        | `link`                   |
| `a11yimage`       | `image2` or `image`      |
| `a11yfirsthelp`   | none                     |
