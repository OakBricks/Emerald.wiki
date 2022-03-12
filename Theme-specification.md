# Theme Zip File
Themes are saved in a ZIP file with the following structure

```
├── icons
│   ├── minus.png
│   ├── no.png
│   ├── ok.png
│   └── plus.png
└── theme.json
```

# `theme.json` file
The `theme.json` file stores information about the theme
##### Format
```
{
  "version": 1,
  "themeName": "Example Theme",
  "filesHash": [
    {
      "minus.png": "706c86f0b0ac3ba8c9476ee0e1050937",
      "no.png": "4b57d074db4315f47180620829042a67",
      "ok.png": "ed7e4508fec2658b082249be91c5a7da",
      "plus.png": "d7e6bc1974f09d4e18c031552dcec125"
    }
  ]
}
```
`version` is an integer used to tell json versions between one another, changed when theme specs change.

`themeName` contains the name of a theme as a string.

`filesHash` is an array of classes that contain hashes of icons included in the theme in MD5 format.