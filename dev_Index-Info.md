# Overview
> ℹ️ The index-file contains the data about the packages bigbyte can install. Most of its content is kinda self-explanatory and if something is not, please  let me know in an issue with the tag `dev_index`. However, some explanation can be found below.

This is what the `INDEX_main.json` looks like:
```json
{
  "repository": "bigbyte_indexData",
  "version": "1.0.0.0",
  "packages": [
    {
      "name": "example-package",
      "version": "1.2.3.4",
      "description": "this is an example package",
      "author": "here goes the copyright holder",
      "copyright": "Copyright (C) <year of copyright> <copyright holder>",
      "license": "MIT",
      "dependencies": ["dependency-package_1", "dependency-package_2", "dependency-package_3"],
      "download_url": {
        "windows": "https://example.com/repos/author/example-package/releases/tag/windows",
        "linux": "https://example.com/repos/author/example-package/releases/tag/linux"
      },
      "checksum": {
        "sha256": "abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890"
      },
      "size_download_MB": 10,
      "size_file_MB": 20,
      "install_instructions": ["unzip=example-package.zip"],
      "executable": {
        "windows": "example.exe",
        "linux": "example.bin"
      }
    }
  ]
}
```

## explanation
### `install_instructions`
> ℹ️ the information, which lets bigbyte know what to do after downloading the release or source code to install it properly and make it executable
>
> ℹ️ all commands here will be executed sequencial (one by one)
>
> ℹ️ the instructions can be implemented by using the following syntax

```bigbyte_index_install_instructions
"install_instructions": ["instruction=value", "special_instruction='value another value'"]
```


**instructions are**
- `unzip` ▶️ unzip a given `.zip` file