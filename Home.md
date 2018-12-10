A simple file upload web app with cool features like drag and drop. Also with steps to host as a linux service.
Features:

- Multi file upload.
- Async upload using AJAX.
- Upload progress.
- Drag & drop support.
- Paste from clipboard support (not working when pasting from `Windows File Explorer`, not sure why).

## Configuration
Section Upload:

- `Default` - A default profile. Can be null, only named profiles are then used.
- `Profiles` - As an extension to default profile, you can define any number of additional files. These are defined as key-value pairs where key is used as an URL slug; and value is "profile" configuration.

Section Profile:

- `MaxLength` - Maximum size of upload file in bytes.
- `SupportedExtensions` - Array of supported file extension (including '.').
- `StoragePath` - Server path where upload files should be stored.
- `MaxStorageLength` - Max storage folder size.
- `IsOverrideEnabled` - Boolean switch if overriding existing files is enabled.
- `IsDownloadEnabled` - Boolean switch if download of existing files is enabled.
- `IsBrowserEnabled` - Boolean switch if file listing is enabled.
- `IsDeleteEnabled` - Boolean switch if deleting existing file is enabled.

Example:

```javascript
{
    //...

    "Upload": {
        "Default": {
            "MaxLength": 500000, // 500KB
            "SupportedExtensions": [ ".png", ".zip", ".doc" ],
            "StoragePath": "C:/Temp/Upload",
            "IsOverrideEnabled":  true
        },
        "Profiles": {
            "images": {
                "MaxLength": 200000, // 200KB
                "SupportedExtensions": [ ".png", ".jpg", ".gif" ],
                "StoragePath": "C:/Temp/Upload/Images",
                "MaxStorageLength": 2000000 // 2MB
            },
            "sources": {
                "MaxLength": 100000, // 100KB
                "SupportedExtensions": [ ".cs", ".aspx", ".ascx" ],
                "StoragePath": "C:/Temp/Upload/Sources",
                "IsBrowserEnabled": true
            }
        }
    }

    //...
}
```

URLs:

- `~/` - Default profile.
- `~/images` - 'Images' profile;
- `~/sources` - 'Sources' profile;