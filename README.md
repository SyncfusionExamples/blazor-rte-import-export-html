# Blazor Rich Text Editor - Import/Export

This sample demonstrates importing/exporting HTML with the Syncfusion [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) and shows a simple image-upload flow where the client adds authentication data before uploading.

## Overview

- Import and export HTML content with the Rich Text Editor.
- Send images from the editor to a server endpoint and include custom form data (for example an auth token and user id) before upload.

## Features

- **HTML import support** - Demonstrates how to import HTML files and load their content into the Rich Text Editor.
- **HTML export functionality** - Enables users to export Rich Text Editor content as HTML for storage, sharing, or reuse.
- **Rich content preservation** - Maintains text formatting, headings, lists, tables, images, and other HTML elements during import and export operations.
- **File-based content management** - Supports loading existing HTML documents and saving edited content back to HTML format.
- **Seamless editing eExperience** - Allows users to edit imported HTML content using the Rich Text Editor's built-in formatting tools.
- **Content portability** - Facilitates the exchange of content between web applications, content management systems, and external HTML documents.
- **Round-trip HTML processing** - Demonstrates a complete workflow for importing, editing, and exporting HTML content without losing structure.
- **Document ,igration support** - Simplifies the process of moving HTML-based content into modern web authoring applications.
- **Syncfusion Rich Text Editor integration** - Showcases HTML import and export capabilities available in the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`RTE_Import_Export.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`RTE_Import_Export.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage (image upload with auth)

The sample includes an `SfRichTextEditor` configured with `RichTextEditorImageSettings.SaveUrl` and an `OnImageSelected` handler. In `OnImageSelected` the client can add extra form fields before the upload:

- `args.CurrentRequest` is set to a list of objects that become form data for the upload request (e.g. `new { authToken = authToken }, new { userId = "123" }`).
- The server-side upload endpoint can read these form fields and validate the `authToken` before saving the file.

Keep in mind this example uses a static `authToken` string for demonstration — in a real app the token should come from your authentication service.

## Troubleshooting

- If uploads fail, confirm `SaveUrl` points to a reachable server endpoint and CORS is configured if the endpoint is on a different origin.
- Verify the server reads the same field names you send (for example `authToken` / `userId`).
- Check browser console and server logs for error details.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## References

- **Documentation**: https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/import-export

- **Online examples**:
    - https://blazor.syncfusion.com/demos/rich-text-editor/import-word?theme=fluent2
    - https://blazor.syncfusion.com/demos/rich-text-editor/export-word?theme=fluent2

>Looking for the full Blazor Rich Text Editor component overview, features, pricing, and documentation? Visit the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) page.
