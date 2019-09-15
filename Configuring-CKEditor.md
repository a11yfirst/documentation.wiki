## Recommended A11yFirst Configuration

Below is a listing of the contents of the `config.js` file that is used in the
[A11yFirst distribution](https://github.com/a11yfirst/distribution) releases.

The listing includes:

* Example configuration of the A11yFirst Heading / Paragraph plugin (`a11yheading`)
* The list of plugins used in the [A11yFirst distribution](https://github.com/a11yfirst/distribution) builds
* Example configuration of the Language plugin
* Recommended A11yFirst toolbar configuration
* Example configuration of the A11yFirst Character Style plugin (`a11ystylescombo`)

### About the recommended toolbar configuration

The A11yFirst suite of plugins are designed to work together to support
accessible authoring, and we encourage people to use them in the same toolbar.
A demonstation of the recommended toolbar configuration that is specified below
is available on the [A11yFirst Demo](https://go.illinois.edu/a11yfirst) page.

The `config.js` file below adds all five of the A11yFirst plugins to the toolbar
in the recommended A11yFirst layout. The button names for each of the plugins
are:

| Plugin Name                   | Button Name     |
|-------------------------------|-----------------|
| A11yFirst Character Style     | `InlineStyle`   |
| A11yFirst Heading / Paragraph | `Heading`       |
| A11yFirst Image               | `Image`         |
| A11yFirst Link                | `Link`          |
| A11yFirst Help                | `A11yFirstHelp` |

<!---
**Important Note:** As explained in
[Installing A11yFirst Plugins](https://github.com/a11yfirst/documentation/wiki/Installing-A11yFirst-Plugins),
it is important that the standard plugins that are replaced by the A11yFirst
plugins, namely `format`, `image`, `image2`, `easyimage`, `link` and `stylescombo`,
are removed from the configuration to avoid potential configuration conflicts.
--->

### Listing of `config.js`

The [`config.js`](https://github.com/a11yfirst/distribution/blob/master/custom/config.js)
file can also be found in the `custom` folder of the A11yFirst
[distribution](https://github.com/a11yfirst/distribution) repository.

```
CKEDITOR.editorConfig = function ( config ) {
  config.height = 480;
  config.skin = 'moono-lisa';
  config.startupFocus = true;

  // a11yheading configuration
  config.allow_only_one_h1 = true;
  config.format_tags = 'h1;h2;h3;h4;p;pre;address';

  config.plugins =
    'a11ychecker,' +
    'a11yfirsthelp,' +
    'a11yheading,' +
    'a11yhelp,' +
    'a11yimage,' +
    'a11ylink,' +
    'a11ystylescombo,' +
    'about,' +
    'balloonpanel,' +
    'basicstyles,' +
    'blockquote,' +
    'clipboard,' +
    'codesnippet,' +
    'contextmenu,' +
    'elementspath,' +
    'enterkey,' +
    'entities,' +
    'find,' +
    'htmlwriter,' +
    'indentlist,' +
    'justify,' +
    'language,' +
    'list,' +
    'liststyle,' +
    'magicline,' +
    'pastefromword,' +
    'pastetext,' +
    'removeformat,' +
    'resize,' +
    'showblocks,' +
    'showborders,' +
    'sourcearea,' +
    'specialchar,' +
    'tab,' +
    'table,' +
    'tableselection,' +
    'tabletools,' +
    'toolbar,' +
    'undo,' +
    'wysiwygarea';

  config.language_list = [
    'ar:Arabic:rtl',
    'zh:Chinese',
    'cs:Czech',
    'da:Danish',
    'nl:Dutch',
    'fi:Finnish',
    'fr:French',
    'gd:Gaelic',
    'de:German',
    'el:Greek',
    'he:Hebrew:rtl',
    'hi:Hindi',
    'hu:Hungarian',
    'id:Indonesian',
    'it:Italian',
    'ja:Japanese',
    'ko:Korean',
    'la:Latin',
    'no:Norwegian',
    'fa:Persian:rtl',
    'pl:Polish',
    'pt:Portuguese',
    'ru:Russian',
    'es:Spanish',
    'sv:Swedish',
    'th:Thai',
    'tr:Turkish',
    'vi:Vietnamese',
    'yi:Yiddish'
  ];

  // a11yfirst toolbar configuration
  config.toolbar = [
    { name: 'paragraph',      items: [ 'Heading' ] },
    { name: 'list',           items: [ 'NumberedList', 'BulletedList', 'Indent', 'Outdent' ] },
    { name: 'otherblocks',    items: [ 'Blockquote', 'CodeSnippet' ] },
    { name: 'justify',        items: [ 'JustifyLeft', 'JustifyCenter', 'JustifyRight' ] },
    { name: 'misc1',          items: [ 'Image', 'Table' ] },
    { name: 'showblocks',     items: [ 'ShowBlocks' ] },
    { name: 'help',           items: [ 'A11yFirstHelp' ] },
    '/',
    { name: 'undoredo',       items: [ 'Undo', 'Redo' ] },
    { name: 'clipboard',      items: [ 'Cut', 'Copy', 'Paste', 'PasteFromWord' ] },
    { name: 'search',         items: [ 'Find', 'Replace' ] },
    { name: 'basicstyles',    items: [ 'Bold', 'Italic' ] },
    { name: 'inlinestyle',    items: [ 'InlineStyle' ] },
    { name: 'removeformat',   items: [ 'RemoveFormat' ] },
    { name: 'link',           items: [ 'Link', 'Unlink', 'Anchor' ] },
    { name: 'misc2',          items: [ 'Language', 'SpecialChar' ] },
    { name: 'a11ychecker',    items: [ 'A11ychecker' ] }
  ];

};

// a11ystylescombo configuration
CKEDITOR.stylesSet.add ( 'default', [
  { name: 'Strong',           element: 'strong', overrides: 'b' },
  { name: 'Emphasis',         element: 'em' , overrides: 'i' },
  { name: 'Marker',           element: 'span', attributes: { 'class': 'marker' } },
  { name: 'Inline quotation', element: 'q' },
  { name: 'Cited work',       element: 'cite' },
  { name: 'Computer code',    element: 'code' },
  { name: 'Subscript',        element: 'sub' },
  { name: 'Superscript',      element: 'sup' },
  { name: 'Deleted Text',     element: 'del' },
  { name: 'Inserted Text',    element: 'ins' }
] );
```