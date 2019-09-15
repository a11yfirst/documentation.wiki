## Plugins, code names and avoiding conflicts

It is important to note that four of the five A11yFirst plugins are replacements for
standard plugins.

For each A11yFirst plugin that you install, it is important that you remove the
corresponding standard plugin from your installation or build configuration, as
outlined in the following table.

| Plugin Name                   | Code Name         | Replaces Standard Plugin       |
|-------------------------------|-------------------|--------------------------------|
| A11yFirst Character Style     | `a11ystylescombo` | `stylescombo`                  |
| A11yFirst Heading / Paragraph | `a11yheading`     | `format`                       |
| A11yFirst Image               | `a11yimage`       | `image`, `image2`, `easyimage` |
| A11yFirst Link                | `a11ylink`        | `link`                         |
| A11yFirst Help                | `a11yfirsthelp`   | none                           |

Failure to observe these replacement requirements will result in conflicts and
unexpected behaviors in editor functionality.

## Installation Methods

There are two main methods for installing the A11yFirst plugins:

1. Manual installation

2. Using CKBuilder

## Manual installation

### Step 1.
Download the zip file and extract it to your `plugins` directory.

### Step 2.
Add the code name of the plugin to `config.plugins` in your `config.js` file:

```
config.plugins =
    ...
    'a11yfirsthelp,' +
    'a11yheading,' +
    'a11yimage,' +
    'a11ylink,' +
    'a11ystylescombo,' +
    ...
```

Remove any of the following standard plugins, as needed, to avoid conflicts,
either by removing them from `config.plugins` or using `config.removePlugins`:

```
config.removePlugins = 'format';         // conflicts with a11yheading
config.removePlugins = 'link';           // conflicts with a11ylink
config.removePlugins = 'stylescombo';    // conflicts with a11ystylescombo
config.removePlugins = 'image';          // conflicts with a11yimage
config.removePlugins = 'image2';         // conflicts with a11yimage
config.removePlugins = 'easyimage';      // conflicts with a11yimage
```

Example of removing multiple standard plugins that conflict with A11yFirst plugins:

```
config.removePlugins = 'format,image,link,stylescombo';
```

For more information on configuring the A11yFirst plugins, including a full example of
a `config.js` file, please see the
[Configuring CKEditor](https://github.com/a11yfirst/documentation/wiki/Configuring-CKEditor)
page.

## Using CKBuilder

Alternatively, you can use the
[CKEditor Builder](https://ckeditor.com/cke4/builder)
tool to create a customized build that includes the Heading / Paragraph
plugin along with the entire suite of A11yFirst plugins.

Please see the
[Using CKEditor Builder](https://github.com/a11yfirst/documentation/wiki/Using-CKEditor-Builder)
page for more information.
