[Doc To Markdown](https://apify.com/abotapi/doc-to-markdown?fpr=data)

# Document to Markdown Converter

An Apify Actor that converts documents to clean Markdown.

## Features

- **File Upload**: Upload documents directly via Apify Console
- **URL Support**: Convert documents from any URL
- **Batch Processing**: Process multiple files at once
- **15+ Formats**: PDF, Word, PowerPoint, Excel, HTML, images, and more
- **Metadata Extraction**: Preserve file information
- **Customizable Output**: Table of contents, heading styles
- **Flexible Output**: Save to Dataset, Key-Value Store, or both

## Supported Formats

| Category | Formats |
| --- | --- |
| Documents | PDF, Word (.docx), PowerPoint (.pptx), Excel (.xlsx, .xls) |
| Web | HTML, XML |
| Images | JPEG, PNG, GIF, BMP |
| Audio | WAV, MP3 (with transcription) |
| Data | CSV, JSON, YAML |
| Archives | ZIP |

## Input

| Field | Type | Description |
| --- | --- | --- |
| `files` | array | Upload files directly (uses fileupload widget) |
| `urls` | array | List of document URLs to convert |
| `includeMetadata` | boolean | Include file metadata in output (default: true) |
| `includeToc` | boolean | Generate table of contents (default: false) |
| `headingStyle` | string | "atx" (# Heading) or "setext" (underlined) |
| `outputFormat` | string | "dataset", "keyValueStore", or "both" |