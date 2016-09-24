## TL;DR

`mcpm-package.json` looks like this:

```json5
{
  "name": "example-mod",
  "version": "0.1.0",
  "mc": "1.8",
  "install_file_list": {
    // to (inside .minecraft): from (inside package)
    "mods/1.8/example-mod": "example-mod.litemod",
    "config/example-mod": "config/*.json"
  }
}
```

## About the manifest

To create an mcpm package, create a `mcpm-package.json` file inside any folder. Fill it with a valid manifest, and voila!

The manifest file is considered valid if it contains valid JSON, and all the required manifest fields have valid values.

## Required fields

#### `name`

The name of your package. Can contain `A-Z`, `0-9`, `_`, `-`. Must start and end on a letter. Make sure that it's **unique**. Package names are case-sensitive.

#### `version`

The current version of the package. Should be a valid [semantic version](http://semver.org/).

#### `mc`

The compatible Minecraft versions range. Will be parsed using [node-semver](https://github.com/npm/node-semver#ranges). Examples: `"1.8"`, `"~1.7.2"`, `">= 1.7.3 <= 1.7.5, 1.7.10"`.

#### `install_*`

You should specify at least one of the following fields:

  - **`install_file_list`** - a list of files to copy to the `.minecraft` folder. See the example above. You can use:
    - globs - `"dest": "config/*"` will copy files and folders from `config`. Will be parsed using [node-glob](https://github.com/isaacs/node-glob#glob-primer).
    - dots - `"./dest": "./foo/../foo/file.json"` - will be normalized to `"dest": "foo/file.json"`. It's OK to have a generated manifest with weird paths, we will normalize them for you. No, smarty-pants, you can't use paths _outside_ of your package or outside of `.minecraft`.
    - lists - `"dest": [ "foo.json", "bar.json" ]` - each item will be processed separately, so you can use globs and dots in lists too.

  - **`install_command`** - a command to execute during installation. It will have cwd set to the package folder. It will also be provided with the following environment variables:
    - `MCPM` - will be equal to 1.
    - `PATH_TO_MINECRAFT` - will contain an OS-specific absolute path to the `.minecraft` folder.
    - All standard env variables available in the system (`PATH`, etc.).

You can specify both of these fields. In that case, `install_file_list` will be processed first. After all the files have been successfully copied, the `install_executable` file will be called.

## Optional fields

#### `description`

A short package description. Example: `"description": "Minecraft Package Manager"`.

#### `homepage`

A url of the package homepage. Example: `"homepage": "https://github.com/mcpm/mcpm"`.

##  Custom fields

You can specify any other fields in the manifest for your own purposes. Any fields not described above will be safely ignored.