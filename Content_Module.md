# Content Module

## Overview

The Content module is a core feature of the `Creation LIB` app that provides rich content management capabilities for Business Central. It enables storage and assignment of text, images, and files to master data records and documents, supporting multilingual translations, document printing customization, and content archiving.

## App Information

| Property | Value |
|---|---|
| App name | Creation LIB |
| Publisher | Benjamin Hochstetter |
| Version | 27.0.0.0 |
| Target | Cloud |
| Runtime | 15.0 |
| Application | 26.0.0.0 |
| ID Range | 73106575 - 73106674 |

## Core Functionality

### 1) Content Management

**Primary Table:** `Table 73106590 "HCRL Content"`

Central repository for storing rich content items:
- **Text content**: Multi-line descriptions, terms, conditions
- **Binary content**: Images, logos, PDFs, documents
- **MIME type support**: Automatic content type detection
- **Print properties**: Layout and formatting controls for report output

Where to access:
- Business Central search: `Content List`
- Usage category: `Lists`

Key features:
- Import content from files
- Export content to files
- Text editor integration
- BLOB storage for binary content
- Print line type configuration
- Page break control

### 2) Master Data Content Assignment

**Primary Table:** `Table 73106585 "HCRL Cont. Mstr Dt Assig."`

Assign content to master data records (customers, items, vendors, etc.):
- Link content to any table record via flexible source identification
- Support for header and line-level assignments
- Field-specific content targeting
- Multi-level key support (Source Type, No., Sub No., Sub Sub No.)

Content assignment types:
- **Translation**: Localized descriptions and text replacements
- **Content**: Rich content (images, formatted text, documents)
- **Group**: Logical grouping of related content items

### 3) Document Content Assignment

**Primary Tables:**
- Posted documents: `Table 73106593 "HCRL Cont. PostedDoc.Assig"`
- Archive: `Table 73106594 "HCRL Cont. Doc.Assig. Archive"`

Dynamic content on business documents:
- Attach content to sales and purchase documents
- Header and line-level document content
- Content validity by date range (Starting Date, Ending Date)
- Priority-based content selection
- Copy management for duplicate/original/etc.
- Automatic archiving of document content

### 4) Content Targets

Content can be assigned to different document areas:

| Target | Description | Use Case |
|---|---|---|
| Begin Doc. Content | Document header text | Terms, greetings, intro text |
| End Doc. Content | Document footer text | Payment terms, closing remarks |
| Begin Pos. Content | Before line items | Section headers, grouping text |
| End Pos. Content | After line items | Additional line notes |
| Footer (Document) | Report footer area | Company info, legal notices |
| Sender Address (Document) | Sender address block | Custom return address |
| Logo (Document) | Document logo | Company or partner logos |
| Hint Content | Informational notes | Tips, warnings |
| Advert. Content | Marketing content | Promotional messages |
| Attachment | File attachments | Supporting documents |

### 5) Print Copy Templates

**Primary Table:** `Table 73106591 "HCRL Cont. Print Copy Templ."`

Control which content appears on which document types:
- Sales Quote
- Order Confirmation
- Sales Invoice
- Sales Credit Memo
- Sales Shipment
- Blanket Sales Order
- Return Order Confirmation
- Return Receipt
- Purchase documents

Enables different content for original vs. copy prints.

### 6) Report Integration

**Primary Table:** `Table 73106579 "HCRL Rep. Content"` (Temporary)

Runtime content assembly for report output:
- Groups content by target and priority
- Supports nested grouping (Group 1, 2, 3)
- Print properties for formatting
- Debug information for troubleshooting

## How To Use

### Managing Content Items

1. Open **Content List** from Business Central search
2. Create new content record with unique **ID**
3. Enter **Description** for identification
4. Add content:
   - For text: Use multi-line text field
   - For files/images: Use **Import File** action
5. System automatically sets **MIME Type**

### Assigning Content to Master Data

1. Navigate to the master data record (customer, item, etc.)
2. Use the content assignment function (implementation-specific)
3. Select **Content Type**:
   - Translation for localized text
   - Content for rich media
   - Group for logical grouping
4. Select content **ID** from Content table
5. Configure optional source field and line numbers

### Document Content Configuration

1. Define content items in Content table
2. Create master data assignments for customer/vendor-specific content
3. Configure **Print Copy Templates** to control document type visibility
4. Set **Content Target** to position content on document
5. Use **Starting Date** and **Ending Date** for time-based content
6. Set **Priority** for selection when multiple items match

### Archive and History

Document content is automatically:
- Copied to Posted Document assignments when documents are posted
- Archived when documents are archived
- Preserved with version numbers and occurrence tracking

## Data Structure

### Content Types

- `Spec. Description / Translation`: Text translations and replacements
- `Content`: Rich content items
- `Group`: Content grouping

### Key Relationships

```
HCRL Content (Master Content Store)
    ↓
HCRL Cont. Mstr Dt Assig. (Master Data Links)
    ↓
Document Content (Runtime)
    ↓
HCRL Cont. PostedDoc.Assig (Posted Documents)
    ↓
HCRL Cont. Doc.Assig. Archive (History)
```

## Notes and Limitations

- Content IDs are limited to 50 characters
- MIME type detection depends on file extension or content analysis
- Archive records use TransferFields from assignment tables
- Field numbers must not overlap between template and assignment tables
- Content can be filtered by usage before deletion
- Some content targets may be report-specific
- Print properties are stored as BLOB for extensibility

## Permissions

The Content module integrates with Creation LIB permissions.

Users need appropriate table permissions:
- Read permission on `HCRL Content` to view content
- Insert/Modify permission to create and edit content
- Read permission on assignment tables to view relationships
- Insert/Modify permission on assignment tables to configure content

## Technical Integration

### For Developers

Management codeunits:
- `Codeunit 73106612 "HCRL Content MasterData Mgt"`: Master data content operations
- `Codeunit 73106611 "HCRL Content Modul Mediator"`: Document content coordination
- `Codeunit 73106613 "HCRL Cont Post and Copy Mgt."`: Posting and archiving logic
- `Codeunit 73106615 "HCRL Content VarData Mgt"`: Variable data handling
- `Codeunit 73106614 "HCRL Content Info Pane Mgt."`: UI helpers
- `Codeunit 73106616 "HCRL Content Editor Mgt."`: Editor integration
- `Codeunit 73106590 "HCRL Report Event Mdtr."`: Report event subscribers

Key extensibility points:
- Add new Content Targets via enum extension
- Subscribe to content validation events
- Implement custom content filters
- Extend print copy templates

## Support

For support requests and questions:
- Issues (contact form): https://github.com/Hochstetter-biz/Creation-Support/issues
- Discussions (community/forum): https://github.com/Hochstetter-biz/Creation-Support/discussions
