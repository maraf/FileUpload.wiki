A simple file upload web app with cool features like drag and drop. Also with steps to host as a linux service.
Features:

- Multi file upload.
- Async upload using AJAX.
- Upload progress.
- Drag & drop support.
- Paste from clipboard support (not working when pasting from `Windows File Explorer`, not sure why).

## Configuration
Section Upload:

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
        "MaxLength": 500000,
        "SupportedExtensions": [ ".png", ".jpg", ".gif" ],
        "StoragePath": "C:/Temp/Upload",
        "IsOverrideEnabled":  true
    }

    //...
}
```