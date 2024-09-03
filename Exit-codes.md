> ℹ️ The exit code only points to the most recent major error which occurred during the execution of bigbyte
>
> ℹ️ changes of the global error level can be found in logfile.txt when searching for the keyword `GlobalErrorLevel_setTo:` like show here with `grep`

```bash
grep "GlobalErrorLevel_setTo:" logfile.txt
```

# general error codes
- `0` no major errors occurred
- `1` an unspecified error occurred
> ℹ️ view logfile.txt for more information
# `001xxxxxx` IO-operation
## `001001xxx` file operation
- `001001001` an error occurred when trying to read the contents of a .txt file
- `001001002` an error occurred when trying to read the contents of a .json file
- `001001003` an error occurred when trying to read the contents of INDEX_remote.json
- `001001004` an error occurred when trying to read the contents of INDEX_local.json

## `001002xxx` encoding/decoding
- `001002001` something went wrong when deserializing IndexFile_remote

# `002xxxxxx` something with detection
## `002001xxx` software
- `002001001` an error when detecting the operating system and its version

# `003xxxxxx` something the user has done
## `003001xxx` something wrong with the user input
- `003001000` some bad input from the user
- `003001001` too few arguments: missing package name

# `004xxxxxx` lookup things
## `004001xxx` index search
### `004001001` no package found (no index entry found) when performing package search

# `005xxxxxx` internal errors
## `005001xxx` unset parameters
- `005001001` missing parameters (either destinationPath, targetURL or fileName are not properly set) in DownloadAgent_singleFile
- `005001002` missing parameters in DownloadAgent_multiFile --> one or more parameter lists don't contain enough entries

# `006xxxxxx` networking
## `006001xxx` download
- `006001001` a file-download failed

# `007xxxxxx` Package management
## `007001xxx` Installation
- `007001001` missing target URL (internal)