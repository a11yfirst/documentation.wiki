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

1. Format                 (`format`)
1. Image                  (`image`)
1. Link                   (`link`)
1. Styles Combo           (`stylescombo`)

#### Step 3. Optionally remove the following 7 plugins:

1. File Browser           (`filebrowser`)
1. Floating Space         (`floatingspace`)
1. Horizontal Rule        (`horizontalrule`)
1. Maximize               (`maximize`)
1. SpellCheckAsYouType    (`scayt`)
1. Upload Image           (`uploadimage`)
1. WebSpellChecker        (`wsc`)

#### Step 4. Add the following 5 plugins:

1. A11yFirst Character Style      (a11ystylescombo)
1. A11yFirst Heading / Paragraph  (a11yheading)
1. A11yFirst Help                 (a11yfirsthelp)
1. A11yFirst Image                (a11yimage)
1. A11yFirst Link                 (a11ylink)

#### Step 5. Optionally add the following 7 plugins:

1. Accessibility Checker          (a11ychecker)
1. Code Snippet                   (codesnippet)
1. Find / Replace                 (find)
1. Justify                        (justify)
1. Language                       (language)
1. List Style                     (liststyle)
1. Show Blocks                    (showblocks)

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
