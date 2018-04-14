FileUpload...

## Configuration
Section Upload:

- `MaxLength` - Maximum size of upload file in bytes.
- `SupportedExtensions` - Array of supported file extension (including '.').
- `StoragePath` - Server path where upload files should be stored.
- `IsOverrideEnabled` - Boolean switch if overriding existing files is enabled.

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