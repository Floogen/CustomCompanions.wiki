The framework supports i18n translations added via the content pack.

It is recommended to read the [Stardew Valley's Wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Translation) page on adding translations to content packs before proceeding.

## Adding i18n
To add add i18n support to your Custom Companions content pack, you will need create a folder labelled `i18n` underneath your content pack's parent folder.

Example:
```
[CC] Basic Template Pack
├── manifest.json
│
├── Companions
│   ├── ExampleCompanionUsingCustomAsset
│   │   ├── companion.json
│   │   └── companion.png
│   │
│   └── ExampleCompanionUsingGameAsset
│       └── companion.json
│
└── i18n
    └── default.json
```

Under the `i18n` folder, you will need to create the `default.json` file, which will hold the default keys and values of the translatable text.

An example of a `default.json`:
```jsonc
{
  "example.translation.string": "Hello there!"
}
```

The `"example.translation.string"` value is the key, which will be shared across the different translation files (such as `ko.json`).

For more details on configuring the i18n files or adding translation, see the [Stardew Valley's Wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Translation).

## Using i18n
To use the translatable text, simply add the key's value to the supported properties values.

For example, with the `InspectionDialogue` property within `companion.json`:
```jsonc
{
  "InspectionDialogue": "example.translation.string"
}
```

## Currently Supported Properties
These are the properties that are currently supported for i18n translations.
* `InspectionDialogue`
* `OverheadTexts`