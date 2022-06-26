The Emerald launcher portable profile format (similar to instances in MultiMC, PolyMC, and similar launchers) allows for a user to create their own modpack for other Emerald launcher users and/or users of any other launchers that might support the Emerald profile format

⚠️ This is currently being worked on, anything shown past this point is experimental and subject to change, deprecation, or removal
```json
{
  "profileName": "Example",
  "profileSpecVersion": 0,
  "ignoreSecurityFeatures": true,
  "mods": [
    {
      "id": "P7dR8mSH",
      "platform": "modrinth"
    },
    {
      "file": "mods/example_mod-1.0.0.jar",
      "platform": "local"
    },
    {
      "url": "https://www.example.com/mod.jar",
      "platform": "internet",
      "ignoreSafetyWarnings": true
    }
  ],
  "include": [
    {
      "file": "config/example.json"
      "sha512": "f06a42db3e35c57fb166447d78b4005638bb3982b0f7bcf2f75fb73c8216c6763340678cbfeba178f5430ecf57488c658c484202358dbd51309f64a3766d329b"
    }
  ]
}
```

`profileName` The name for the profile
`profileSpecVersion` Specifies the version of the Emerald pack format is being used (Always an integer number)
`ignoreSecurityFeatures` required to be able to set `ignoreSafetyWarnings` to true and have an empty `sha512` field on a file included via `include` (implementations can default this to any valid value, but false is always recommended)
`mods` an array containing what mods will be included in the pack
 - `file` only valid when `platform` is specified as `"local"`
 - `url` only valid when `platform` is specified as `"internet"` (any implementation of this pack format is free to block what sites are used, but it is recommended for any implementation to block downloads from sites such as 9minecraft or any site listed in [this page](https://stopmodreposts.org/sites), repost site blocking is also required on any implementation that sets `ignoreSecurityFeatures` to false)
 - `version` only valid when `platform` is specified as `"modrinth"` (optional, if this field is blank it is recommended to download the latest version instead)
 - `id` only valid when `platform` is specified as `"modrinth"`, project id for the mod being downloaded
 - `platform` can be either `"local"`, `"internet"` or `"modrinth"`
 - `ignoreSafetyWarnings` defaults to false, only valid in `"local"` (optional, reference implementation has mandatory security for local files) and/or `"internet"` platforms (can be totally ignored, this only stops

`overrides` allows modpack makers to include files other than mods into their pack (E.g. configs, resource packs, data packs, etc.)
 - `file` file path + name relative to the profile root (folder containing folders named mods, logs, config, etc.)
 - `sha512` SHA-512 checksum of the file (optional, but recommended (required on implementations that default `ignoreSecurityFeatures` to false, such as the reference implementation))