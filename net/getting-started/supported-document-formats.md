---
id: supported-document-formats
url: search/net/supported-document-formats
title: Supported Document Formats
weight: 3
description: "GroupDocs.Search for .NET indexes more than 90 document formats: DOC, DOCX, WRI, MCW, XLS, XLSX, PPT, PPTX, OpenDocument, PDF, HTML, EML, MSG, PST, EPUB, ZIP, images and many more."
keywords: DOC, DOCX, DOCM, DOT, DOTM, WBK, WRI, MCW, XLS, XLSX, XLSB, PPT, PPTX, ODT, ODS, ODP, ODG, FODT, PDF, HTML, MHTML, EML, MSG, PST, EPUB, ZIP, JPG, PNG
productName: GroupDocs.Search for .NET
hideChildren: False
---
The following table contains file formats supported by GroupDocs.Search for .NET. You can use the input below to filter supported formats by extension. The list of the supported file types can also be obtained in code; see [Get supported file formats]({{< ref "search/net/developer-guide/basic-usage/get-supported-file-formats.md" >}}).

{{< alert style="info" >}}Since version 26.12, GroupDocs.Search extracts the text, the metadata, the images and the attachments of most formats by its own built-in engines: Word documents from Word for DOS on, Excel workbooks from Excel 2.x on and PowerPoint presentations from PowerPoint 4.0 on, both binary and Open XML, OpenDocument documents, PDF and RTF documents, e-mail messages and Outlook files, web archives, EPUB books, compiled HTML Help files, FictionBook books, XML documents, CSV and TSV tables and ZIP archives. The engines read documents protected with a password (see [Indexing password protected documents]({{< ref "search/net/developer-guide/advanced-usage/indexing/indexing-password-protected-documents.md" >}})) and damaged documents. They index all the parts of a document in their reading order, for example the footnotes, the comments, the text boxes and the headers and footers of a Word document after its main text, each text once, and more metadata fields, such as the number of pages, the language, the links, the authors of the comments and the signers of the digital signatures. The pages of PDF documents, the page and section breaks of text documents, the slides of presentations and the pages of e-books and help files are separated by a form feed (U+000C), which the highlighted HTML shows as a line break. The documents indexed by an earlier version keep their text and fields until they are indexed again.{{< /alert >}}

{{< table-filter placeholder="Start typing to find file format" forumUrl="https://forum.groupdocs.com/c/search/16">}}

## Word Processing

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [DOC](https://docs.fileformat.com/word-processing/doc/) | Microsoft Word Document | Content and metadata | Word for DOS; Word for Windows 1.x and 2.0; Word 6.0 and 95; Word 97-2003 and later versions (the Word 97-2003 format) | Encrypted with a password (XOR, RC4, RC4 CryptoAPI) |
| [DOT](https://docs.fileformat.com/word-processing/dot/) | Microsoft Word Document Template | Content and metadata | Word for Windows 1.x and 2.0; Word 6.0 and 95; Word 97-2003 and later versions (the Word 97-2003 format) | Encrypted with a password (XOR, RC4, RC4 CryptoAPI) |
| [WBK](https://docs.fileformat.com/word-processing/wbk/) | Microsoft Word Backup Document | Content and metadata |   | Backup copies that Word saves in the Word binary format or in the Word Open XML format; since version 26.12 |
| WRI | Microsoft Write Document | Content and metadata | Windows Write 3.0 and 3.1 | Text, pictures and OLE objects; since version 26.12 |
| MCW | Microsoft Word for Macintosh Document | Content and metadata | Word for the Macintosh 1.x to 5.x | Text only for versions 1.x and 3.0; since version 26.12 |
| [DOCX](https://docs.fileformat.com/word-processing/docx/) | Office Open XML Document | Content and metadata | Word 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [DOCM](https://docs.fileformat.com/word-processing/docm/) | Office Open XML Document \[Macro-enabled\] | Content and metadata | Word 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [DOTX](https://docs.fileformat.com/word-processing/dotx/) | Office Open XML Document Template | Content and metadata | Word 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [DOTM](https://docs.fileformat.com/word-processing/dotm/) | Office Open XML Document Template \[Macro-enabled\] | Content and metadata | Word 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [TXT](https://docs.fileformat.com/word-processing/txt/) | Plain text | Content and metadata |   |   |
| LOG | Log File (plain text) | Content and metadata |   |   |
| [ODT](https://docs.fileformat.com/word-processing/odt/) | Open Document Text | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password |
| [OTT](https://docs.fileformat.com/word-processing/ott/) | Open Document Text Template | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password |
| [FODT](https://docs.fileformat.com/word-processing/fodt/) | OpenDocument Flat XML Text | Content and metadata | ODF 1.0 - 1.4 | Since version 26.12 |
| [RTF](https://docs.fileformat.com/word-processing/rtf/) | Rich Text Format | Content and metadata | 1.0 - 1.9.1 |   |
| [MD](https://docs.fileformat.com/word-processing/md/) | Markdown | Content and metadata |   |   |

## PDF

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [PDF](https://docs.fileformat.com/pdf/) | Portable Document Format File | Content and metadata | 1.0 - 2.0 | Encrypted with a password (RC4, AES-128, AES-256, AES-256-GCM); portfolios and attached files |

## Markup

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [HTML](https://docs.fileformat.com/web/html/) | Hypertext Markup Language File | Content and metadata |   |   |
| [HTM](https://docs.fileformat.com/web/html/) | Hypertext Markup Language File | Content and metadata |   |   |
| [XHTML](https://docs.fileformat.com/web/xhtml/) | Extensible Hypertext Markup Language File | Content and metadata |   |   |
| [MHTML](https://docs.fileformat.com/web/mhtml/) | MIME HTML File | Content and metadata |   | Supported on Linux since version 26.12 |
| [MHT](https://docs.fileformat.com/web/mhtml/) | MIME HTML File | Content and metadata |   | Supported on Linux since version 26.12 |
| [XML](https://docs.fileformat.com/web/xml/) | XML File | Content and metadata |   | Word 2003 XML, Excel 2003 XML, Flat OPC and flat OpenDocument documents are read as documents |

{{< alert style="info" >}}Since version 26.11, the links and the images of HTML, HTM and XHTML documents are indexed without their addresses and labels: a link gives its text as the page shows it, an image gives its alternative text and its title, an SVG image its title and its alternative text, and a video or an audio element its title, its label and its description, without the names of the attributes. Such a document is read in the encoding of its byte order mark; otherwise, in the encoding that [IndexingOptions.Encoding](https://reference.groupdocs.com/search/net/groupdocs.search.options/baseoptions/encoding/) or the [FileIndexing](https://reference.groupdocs.com/search/net/groupdocs.search.events/eventhub/fileindexing/) event sets for it; otherwise, in the charset that it declares in a meta tag; otherwise, in UTF-8. The HTML items of archives and emails are extracted as before, and the HTML documents indexed by an earlier version keep their text until they are indexed again.{{< /alert >}}

{{< alert style="info" >}}Since version 26.12, the text of an SVG image written inside an HTML page (an svg element) is indexed: its text elements, the titles and the descriptions of its shapes and the HTML of its foreign objects, besides its title and its alternative text. A title inside an SVG image no longer becomes the title of a page without a title of its own.{{< /alert >}}

## Ebooks

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [CHM](https://docs.fileformat.com/web/chm/) | Compiled HTML Help File | Content and metadata | 1.4 |   |
| [EPUB](https://docs.fileformat.com/ebook/epub/) | Open eBook File | Content and metadata | 2.0, 3.0 - 3.3 |   |
| [FB2](https://docs.fileformat.com/ebook/fb2/) | FictionBook 2.0 File | Content and metadata | 2.0 |   |

## Spreadsheet

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [XLS](https://docs.fileformat.com/spreadsheet/xls/) | Microsoft Excel Spreadsheet | Content and metadata | Excel 2.x - 2003 (BIFF2 - BIFF8) | Encrypted with a password (XOR, RC4, RC4 CryptoAPI) |
| [XLT](https://docs.fileformat.com/spreadsheet/xlt/) | Microsoft Excel Spreadsheet Template | Content and metadata | Excel 2.x - 2003 (BIFF2 - BIFF8) | Encrypted with a password (XOR, RC4, RC4 CryptoAPI) |
| [XLSX](https://docs.fileformat.com/spreadsheet/xlsx/) | Office Open XML Spreadsheet | Content and metadata | Excel 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [XLSM](https://docs.fileformat.com/spreadsheet/xlsm/) | Office Open XML Spreadsheet \[Macro-enabled\] | Content and metadata | Excel 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [XLSB](https://docs.fileformat.com/spreadsheet/xlsb/) | Office Open XML Spreadsheet \[Binary\] | Content and metadata | Excel 2007 and later versions | Encrypted with a password (agile and standard encryption) |
| [XLTX](https://docs.fileformat.com/spreadsheet/xltx/) | Office Open XML Spreadsheet Template | Content and metadata | Excel 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [XLTM](https://docs.fileformat.com/spreadsheet/xltm/) | Office Open XML Spreadsheet Template \[Macro-enabled\] | Content and metadata | Excel 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [XLA](https://docs.fileformat.com/spreadsheet/xla/) | Microsoft Excel 97-2003 Add-In | Content and metadata |   | Encrypted with a password (XOR, RC4, RC4 CryptoAPI) |
| [XLAM](https://docs.fileformat.com/spreadsheet/xlam/) | Microsoft Excel Open XML Add-In | Content and metadata | Excel 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [ODS](https://docs.fileformat.com/spreadsheet/ods/) | Open Document Spreadsheet | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password |
| [OTS](https://docs.fileformat.com/spreadsheet/ots/) | Open Document Spreadsheet Template | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password |
| [FODS](https://docs.fileformat.com/spreadsheet/fods/) | OpenDocument Flat XML Spreadsheet | Content and metadata | ODF 1.0 - 1.4 | Since version 26.12 |
| [CSV](https://docs.fileformat.com/spreadsheet/csv/) | Comma Separated Values | Content and metadata |   | The separator (a comma, a semicolon, a tab or a vertical bar) and the encoding are detected |
| [TSV](https://docs.fileformat.com/spreadsheet/tsv/) | Tab Separated Values | Content and metadata |   | The encoding is detected |
| XML | SpreadsheetML | Content and metadata |   | Excel 2003 XML |

## Presentations

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [PPT](https://docs.fileformat.com/presentation/ppt/) | PowerPoint Presentation | Content and metadata | PowerPoint 4.0 and 95; PowerPoint 97-2003 and later versions (the PowerPoint 97-2003 format) | Encrypted with a password (RC4 CryptoAPI) |
| [PPS](https://docs.fileformat.com/presentation/pps/) | PowerPoint Slideshow | Content and metadata | PowerPoint 4.0 and 95; PowerPoint 97-2003 and later versions (the PowerPoint 97-2003 format) | Encrypted with a password (RC4 CryptoAPI) |
| [POT](https://docs.fileformat.com/presentation/pot/) | PowerPoint Template | Content and metadata | PowerPoint 4.0 and 95; PowerPoint 97-2003 and later versions (the PowerPoint 97-2003 format) | Encrypted with a password (RC4 CryptoAPI) |
| [PPTX](https://docs.fileformat.com/presentation/pptx/) | Office Open XML Presentation | Content and metadata | PowerPoint 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [PPTM](https://docs.fileformat.com/presentation/pptm/) | Office Open XML Presentation \[Macro-enabled\] | Content and metadata | PowerPoint 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [POTX](https://docs.fileformat.com/presentation/potx/) | Office Open XML Presentation Template | Content and metadata | PowerPoint 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [POTM](https://docs.fileformat.com/presentation/potm/) | Office Open XML Presentation Template \[Macro-enabled\] | Content and metadata | PowerPoint 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [PPSX](https://docs.fileformat.com/presentation/ppsx/) | Office Open XML Presentation Slideshow | Content and metadata | PowerPoint 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [PPSM](https://docs.fileformat.com/presentation/ppsm/) | Office Open XML Presentation Slideshow \[Macro-enabled\] | Content and metadata | PowerPoint 2007 and later versions | Transitional and strict conformance; encrypted with a password (agile and standard encryption) |
| [ODP](https://docs.fileformat.com/presentation/odp/) | Open Document Presentation | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password |
| [OTP](https://docs.fileformat.com/presentation/otp/) | OpenDocument Presentation Template | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password; since version 26.12 |
| FODP | OpenDocument Flat XML Presentation | Content and metadata | ODF 1.0 - 1.4 | Since version 26.12 |

## Drawings

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [ODG](https://docs.fileformat.com/image/odg/) | OpenDocument Drawing | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password; since version 26.12 |
| [OTG](https://docs.fileformat.com/image/otg/) | OpenDocument Drawing Template | Content and metadata | ODF 1.0 - 1.4 | Encrypted with a password; since version 26.12 |
| FODG | OpenDocument Flat XML Drawing | Content and metadata | ODF 1.0 - 1.4 | Since version 26.12 |

## Emails

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [PST](https://docs.fileformat.com/email/pst/) | Outlook Personal Information Store File | Content and metadata | Outlook 97-2002 (ANSI); Outlook 2003 and later versions (Unicode) | A file protected with a password is read without the password |
| [OST](https://docs.fileformat.com/email/ost/) | Outlook Offline Data File | Content and metadata | Outlook 2003 and later versions, including the files of Outlook 2013 and later versions with pages of 4 KB |   |
| [EML](https://docs.fileformat.com/email/eml/) | E-Mail Message | Content and metadata |   | TNEF (winmail.dat), messages signed with S/MIME, attachments encoded with uuencode and BinHex 4.0 |
| [EMLX](https://docs.fileformat.com/email/emlx/) | Apple Mail Message | Content and metadata |   |   |
| [MSG](https://docs.fileformat.com/email/msg/) | Outlook Mail Message | Content and metadata |   | Messages, appointments, contacts, tasks and other items of Outlook |

## Notes

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [OneNote](https://docs.fileformat.com/note-taking/one/) | OneNote Document | Content and metadata | Local files of Microsoft OneNote 2010-2016 | Not supported on Linux |

## Archives

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [ZIP](https://docs.fileformat.com/compression/zip/) | Zipped File | Content and metadata |   | ZIP64; the compression methods of ZIP readers, Deflate64, BZip2, LZMA, XZ, Zstandard and PPMd included; ZipCrypto and WinZip AES encryption; self-extracting, split and damaged archives |

{{< alert style="info" >}}Since version 26.11, an item of an archive or an email, for example a file of a ZIP archive or an attachment of an email, that cannot be read is skipped with an error that the [ErrorOccurred](https://reference.groupdocs.com/search/net/groupdocs.search.events/eventhub/erroroccurred/) event reports and that names the item, and the next items of the container are indexed. The items of containers nested more than 32 levels deep are not indexed.{{< /alert >}}

{{< alert style="info" >}}Since version 26.12, the file name field of every item of a container, such as a file of an archive or an attachment of an email, is the path of the item in the container. Before, the images, the media and the items of unknown formats had the full path with the path of the container, so a search by the name of an archive or of an email found them too; the container is found by its own name. An item whose content does not match its name, for example a text or an HTML page named as a PDF document, an archive or an image, is read by its content, and an item with empty or unknown data is indexed by its name without an error. The attachments encoded with uuencode and BinHex 4.0 are decoded. The documents indexed by an earlier version keep their fields until they are indexed again.{{< /alert >}}

## Audio

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [MP3](https://docs.fileformat.com/audio/mp3/) | MPEG-2 Audio Layer III | Metadata only |   |   |
| [WAV](https://docs.fileformat.com/audio/wav/) | Waveform Audio File Format | Metadata only |   |   |

## Image

The text content of images is indexed only if optical character recognition (OCR) is enabled and an OCR engine is connected through the [IOcrConnector](https://reference.groupdocs.com/search/net/groupdocs.search.options/iocrconnector/) interface; see [OCR support]({{< ref "search/net/developer-guide/advanced-usage/indexing/ocr-support.md" >}}). Otherwise, only the metadata of images are indexed. Images can also be found by [reverse image search]({{< ref "search/net/developer-guide/advanced-usage/searching/reverse-image-search.md" >}}). The images embedded in documents whose width or height is less than [MinEmbeddedImageSize](https://reference.groupdocs.com/search/net/groupdocs.search.options/baseoptions/minembeddedimagesize/), 16 pixels by default, are neither recognized nor indexed for the reverse image search; see [Indexing options]({{< ref "search/net/developer-guide/advanced-usage/indexing/indexing-options.md#minembeddedimagesize-property" >}}).

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [BMP](https://docs.fileformat.com/image/bmp/) | Bitmap Picture | Content and metadata |   |   |
| [GIF](https://docs.fileformat.com/image/gif/) | Graphical Interchange Format File | Content and metadata |   |   |
| [JP2](https://docs.fileformat.com/image/jp2/) | JPEG 2000 Core Image File | Content and metadata |   |   |
| [PNG](https://docs.fileformat.com/image/png/) | Portable Network Graphics | Content and metadata |   |   |
| [WEBP](https://docs.fileformat.com/image/webp/) | WebP Image Format File | Content and metadata |   |   |
| [TIFF](https://docs.fileformat.com/image/tiff/) | Tagged Image File Format | Content and metadata |   |   |
| [TIF](https://docs.fileformat.com/image/tiff/) | Tagged Image File Format | Content and metadata |   |   |
| [EMF](https://docs.fileformat.com/image/emf/) | Enhanced Windows Metafile | Content and metadata |   |   |
| [WMF](https://docs.fileformat.com/image/wmf/) | Windows Metafile | Content and metadata |   |   |
| [JPG](https://docs.fileformat.com/image/jpeg/) | JPEG Image | Content and metadata |   |   |
| [JPEG](https://docs.fileformat.com/image/jpeg/) | JPEG Image | Content and metadata |   |   |
| [JPE](https://docs.fileformat.com/image/jpeg/) | JPEG Image | Content and metadata |   |   |
| [PSD](https://docs.fileformat.com/image/psd/) | Adobe Photoshop Document | Content and metadata |   |   |
| [DJVU](https://docs.fileformat.com/image/djvu/) | DjVu Image | Content and metadata |   |   |
| [DJV](https://docs.fileformat.com/image/djvu/) | DjVu Image | Content and metadata |   |   |

## Project Management

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [MPP](https://docs.fileformat.com/project-management/mpp/) | Microsoft Project File | Metadata only |   |   |

## Torrent

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [TORRENT](https://docs.fileformat.com/misc/torrent/) | BitTorrent File | Metadata only |   |   |

## Diagram

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [VSD](https://docs.fileformat.com/image/vsd/) | Visio Drawing File | Metadata only |   |   |
| [VSS](https://docs.fileformat.com/image/vss/) | Visio Stencil File | Metadata only |   |   |

## Medicine

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [DCM](https://docs.fileformat.com/image/dcm/) | DICOM Image | Metadata only |   |   |
| [DICOM](https://docs.fileformat.com/image/dcm/) | DICOM Image | Metadata only |   |   |
| [DIC](https://docs.fileformat.com/image/dcm/) | DICOM Image | Metadata only |   |   |
| DC3 | DICOM Image | Metadata only |   |   |

## Video

| Document Type | Document Type Description | Searchable Data | Supported Versions | Notes |
| --- | --- | --- | --- | --- |
| [AVI](https://docs.fileformat.com/video/avi/) | Audio Video Interleave File | Metadata only |   |   |
| [MOV](https://docs.fileformat.com/video/mov/) | Apple QuickTime Movie | Metadata only |   |   |
| [QT](https://docs.fileformat.com/video/qt/) | Apple QuickTime Movie | Metadata only |   |   |
| [FLV](https://docs.fileformat.com/video/flv/) | Animate Video File | Metadata only |   |   |
| [ASF](https://docs.fileformat.com/video/wmv/) | Advanced Systems Format File | Metadata only |   |   |

## Files without an extension

Since version 26.12, a file without an extension is indexed in the format that its content tells, for example a PDF document, a Word document or an e-mail message saved without an extension, and a text in the encoding that its bytes tell, unless the indexing options or the [FileIndexing](https://reference.groupdocs.com/search/net/groupdocs.search.events/eventhub/fileindexing/) event set an encoding. Before, such a file was not indexed. The file type of such a document is [FileType.Unknown](https://reference.groupdocs.com/search/net/groupdocs.search.results/filetype/unknown/), as its name has no extension. As before, a file with the extension of a format that is not supported is not indexed and is reported by the [ErrorOccurred](https://reference.groupdocs.com/search/net/groupdocs.search.events/eventhub/erroroccurred/) event, and a document created from a stream needs an extension.

## Content of another format

A document whose content is not of the format of its extension is read by its content in the following cases:

*   A file with the extension of a Word binary document (.doc, .dot, .wbk, .wri, .mcw) that is a Word Open XML document, an RTF document, a PDF document, a web archive, an HTML page or a plain text, as Word opens such files.
*   A file with the extension of an Excel binary workbook (.xls, .xlt, .xla) that is an Excel Open XML workbook, and a file with the extension of a PowerPoint binary presentation (.ppt, .pps, .pot) that is a PowerPoint Open XML presentation.
*   An item of a container whose content does not match its name; see the [Archives](#archives) section.
