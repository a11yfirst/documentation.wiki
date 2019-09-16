## Installation Methods

There are two main methods for installing the A11yFirst plugins:

1. Using the Builder tool

1. Manual installation

## Using the Builder tool

The recommended method for adding the A11yFirst plugins to CKEditor involves using the
[CKEditor Builder](https://ckeditor.com/cke4/builder)
tool to create a customized build. 

Please see the
[Using CKEditor Builder](https://github.com/a11yfirst/documentation/wiki/Using-CKEditor-Builder)
page in this wiki for more information.

## Manual installation

If you need to add the A11yFirst plugins to a development build of CKEditor, you may need
to choose the manual installation method.

### Plugins, code names and avoiding conflicts

It is important to note that four of the five A11yFirst plugins are replacements for
standard plugins.

For each A11yFirst plugin that you install, it is important that you remove the
corresponding standard plugin from your installation, as outlined in the following
table.

| Plugin Name                   | Code Name         | Replaces Standard Plugin       |
|-------------------------------|-------------------|--------------------------------|
| A11yFirst Character Style     | `a11ystylescombo` | `stylescombo`                  |
| A11yFirst Heading / Paragraph | `a11yheading`     | `format`                       |
| A11yFirst Image               | `a11yimage`       | `image`, `image2`, `easyimage` |
| A11yFirst Link                | `a11ylink`        | `link`                         |
| A11yFirst Help                | `a11yfirsthelp`   | none                           |

Failure to observe these replacement requirements will result in conflicts and
unexpected behaviors in editor functionality.

### Step 1.
Download the zip file and extract it to your `plugins` directory.

### Step 2.
Add the code name of the plugin to `config.extraPlugins` in your `config.js` file:

```
config.extraPlugins =
    ...
    'a11yfirsthelp,' +
    'a11yheading,' +
    'a11yimage,' +
    'a11ylink,' +
    'a11ystylescombo,' +
    ...
```

### Step 3.
Remove any of the following standard plugins, as needed, to avoid conflicts:

```
    format             // conflicts with a11yheading
    link               // conflicts with a11ylink
    stylescombo        // conflicts with a11ystylescombo
    image              // conflicts with a11yimage
    image2             // conflicts with a11yimage
    easyimage          // conflicts with a11yimage
```

If any of the standard plugins listed above are already part of your CKEditor
build, you can use the `config.removePlugins` property. For example:

```
config.removePlugins = 'format';
```

Multiple plugins can be removed as follows:

```
config.removePlugins = 'format,image,link,stylescombo';
```

### Step 4.
Please note that each of the A11yFirst plugins requires that one or more standard
plugins also be installed. The following table summarizes these dependencies.

| Plugin Name                   | Code Name         | Requires                  |
|-------------------------------|-------------------|---------------------------|
| A11yFirst Character Style     | `a11ystylescombo` | `removeformat, richcombo` |
| A11yFirst Heading / Paragraph | `a11yheading`     | `menubutton`              |
| A11yFirst Image               | `a11yimage`       | `dialog,widget`           |
| A11yFirst Link                | `a11ylink`        | `dialog, fakeobjects`     |
| A11yFirst Help                | `a11yfirsthelp`   | `richcombo`               |

If any of these required plugins are not included in your build, you will need to add
them as well, using the techniques illustrated above.

For more information on configuring the A11yFirst plugins, including a full example of
a `config.js` file, please see the
[Configuring CKEditor](https://github.com/a11yfirst/documentation/wiki/Configuring-CKEditor)
page.
