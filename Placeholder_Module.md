# Placeholder Module

## Overview

The Placeholder module is a core feature of the `Creation LIB` app that enables dynamic text replacement and data-driven content generation in Business Central. It provides a flexible system for defining placeholders that automatically resolve to field values, calculated results, or global system values, making documents, reports, and content truly dynamic and context-aware.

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

### 1) Placeholder Definition Management

**Primary Table:** `Table 73106584 "HCRL Placeholder Definition"`

Central repository for defining placeholders that can be used throughout Business Central:
- **Text-based placeholders**: Custom tokens like `%%CustomerName%%` or `%%OrderDate%%`
- **Field mappings**: Link placeholders to specific table and field combinations
- **Table relationships**: Connect data across related tables
- **Calculation methods**: Aggregate data (First, Last, Count, Sum, Average, IsEmpty)
- **Nested placeholders**: Use placeholders within other placeholder definitions
- **Case-insensitive matching**: Automatic uppercase search description generation

Where to access:
- Business Central search: `Placeholders`
- Usage category: `Administration`

Key configuration:
- Unique placeholder text (30 characters)
- Target table and field identification
- Optional table linking for cross-table data
- Calculation method for aggregate operations
- Encoding support (HTML, XML, URL, JSON)

### 2) Placeholder Types

**Enum:** `HCRL Placeholder Def. Type`

Four types of placeholder definitions:

| Type | Purpose | Example Use Case |
|---|---|---|
| Placeholder | Standard text replacement | Replace `%%CustomerName%%` with actual customer name |
| Field | Direct field value retrieval | Get a specific field value from a record |
| Caption | Field caption/label retrieval | Display the translated field caption |
| FlowField | Calculated field retrieval | Access FlowField values (like counts or sums) |

### 3) Calculation Methods

**Enum:** `HCRL Calc. Method`

Support for aggregate operations when a placeholder definition returns multiple records:

| Method | Description | Use Case |
|---|---|---|
| First | Return the first record | Get the oldest entry |
| Last | Return the last record | Get the newest entry |
| Loop | Process all records | Repeat content for each item |
| IsEmpty | Check if records exist | Conditional content display |
| Count | Count matching records | Display total number of items |
| Sum | Sum numeric field values | Calculate totals |
| Average | Calculate average value | Compute mean values |

### 4) Table Link Integration

Placeholders can leverage **Table Link Definitions** for reusable cross-table relationships:
- Define the relationship once in Table Link Definition
- Reference it in multiple placeholder definitions
- Simplifies maintenance and ensures consistency
- Eliminates redundant source/linked table configuration

Table Link Code field provides:
- Quick relationship setup
- Automatic field population
- Centralized relationship management
- Reduced configuration errors

### 5) Global Placeholders

**Default System Placeholders:**

Automatically available without definition:

| Placeholder | Value | Language |
|---|---|---|
| `%%A%%`, `%%W%%` | Work Date | German/International |
| `%%H%%`, `%%T%%` | Today | German/International |
| `%%JETZT%%`, `%%NOW%%` | Current DateTime | German/English |
| `%%Ja%%`, `%%Yes%%`, `%%True%%` | Boolean true | Multi-language |
| `%%Nein%%`, `%%No%%`, `%%False%%` | Boolean false | Multi-language |
| `%%USERID%%` | Current user ID | System |
| `%%UserSalesPers%%` | User's salesperson code | User Setup |

Custom global placeholders can be added programmatically for runtime values.

### 6) Text Parsing and Replacement

**Management Codeunit:** `Codeunit 73106603 "HCRL Placeholder Management"`

Core parsing functions:
- `ParsePlaceholders()`: Replace all placeholders in text
- `ParsePlaceholdersRet()`: Parse and return result
- `ParseTextAsPlaceholder()`: Treat entire text as placeholder
- `AddGlobalPlaceHldr()`: Register runtime placeholders
- `SetValueEncodingType()`: Configure output encoding

Supported encoding formats:
- HTML (escape special characters)
- XML (XML-safe encoding)
- URL (percent encoding)
- x-www-form-urlencoded (form data encoding)
- JSON (JSON string escaping)

### 7) Interactive Editing

**Pages:**
- `Page 73106595 "HCRL Placeholders"`: List view with card drilldown
- `Page 73106596 "HCRL Placeholder Details"`: Detailed configuration
- `Page 73106597 "HCRL Placeholder Edit Text"`: Interactive text editor with placeholder insertion

The Edit Text page provides:
- Preview of available placeholders
- Placeholder type filtering
- Field name display for guidance
- Multi-line text editing
- Placeholder insertion assistance

## How To Use

### Defining a Simple Placeholder

1. Open **Placeholders** from Business Central search
2. Create a new record
3. Enter **Placeholder** text (e.g., `CustomerName`)
4. System automatically sets **Search Description** (uppercase version)
5. Add **Description** for documentation
6. Select **Type** (usually "Placeholder")
7. Set **Source Table No.** (e.g., Customer table)
8. Set **Source Field No.** (e.g., Name field)
9. Set **Linked Table No.** (same as source for simple cases)
10. Set **Field No. Replacement** (field to return)

### Cross-Table Placeholder

For placeholders that span tables (e.g., get customer name from sales order):

1. Define placeholder: `OrderCustomerName`
2. Set **Source Table No.** to Sales Header
3. Set **Source Field No.** to Sell-to Customer No.
4. Set **Linked Table No.** to Customer table
5. Set **Linked Field No.** to No. (the link field)
6. Set **Field No. Replacement** to Name (the value to return)

**Or use Table Link Code** for reusable relationships:
1. Create Table Link Definition once
2. Reference it in **Table Link Code** field
3. System auto-populates related fields

### Using Calculation Methods

For aggregate placeholders (e.g., count order lines):

1. Define placeholder: `OrderLineCount`
2. Configure source and linked tables
3. Set **Calc. Methode** to "Count"
4. Placeholder returns number of related records

For nested calculations:
1. Set **Calc. Methode** to "First" or "Last"
2. Enter **Calc. PlaceHldr** with another placeholder name
3. System chains the lookups

### Source Placeholder

Instead of table/field, use another placeholder as source:

1. Enter **Source PlaceHldr** with placeholder text
2. Leave **Source Table No.** empty
3. System resolves source placeholder first, then uses result

### Using Placeholders in Content

In any text field or content that supports parsing:
1. Insert placeholder text with delimiters: `%%PlaceholderName%%`
2. Call `ParsePlaceholders()` with source record
3. System replaces all placeholders with actual values
4. Values are cached for performance

Common usage locations:
- Document text fields
- Report content
- Email templates
- Content module text
- Comment fields

## Data Structure

### Primary Table (73106584)

Key fields:
- **Placeholder** (Text[30]): The placeholder token
- **Search Description** (Code[30]): Uppercase version for case-insensitive matching
- **Type**: Placeholder, Field, Caption, or FlowField
- **Description** (Text[100]): Documentation
- **Table Link Code** (Code[20]): Reference to reusable table relationship
- **Source Table No.**: Origin table
- **Source Field No.**: Origin field
- **Source PlaceHldr** (Text[250]): Alternative placeholder-based source
- **Linked Table No.**: Target table for relationship
- **Linked Field No.**: Field to match on
- **Field No. Replacement**: Field value to return
- **Calc. Methode**: Aggregation method
- **Calc. PlaceHldr** (Text[30]): Nested placeholder for chaining

### FlowFields

Calculated display fields:
- **Source Table Name**
- **Source Field Name**
- **Linked Table Name**
- **Linked Field Name**
- **Fieldname Replacement**
- **Table Link Description**

## Notes and Limitations

- Placeholder names limited to 30 characters
- Search description automatically uppercased for case-insensitive matching
- Source Placeholder and Source Table No. are mutually exclusive
- Table Link Code auto-fills source/linked fields
- Calc. Placeholder requires Calc. Methode "First" or "Last"
- Global placeholders cached for performance
- Encoding type set globally affects all parsed values
- Multiple keys support various lookup scenarios
- Demo data available for testing (prefix: DD_)

## Permissions

The Placeholder module integrates with Creation LIB permissions.

Users need appropriate table permissions:
- Read permission on `HCRL Placeholder Definition` to use placeholders
- Insert/Modify permission to create and edit definitions
- Read permission on source and linked tables for placeholder resolution

## Technical Integration

### For Developers

Management codeunit:
- `Codeunit 73106603 "HCRL Placeholder Management"`: Core parsing and resolution logic

Key integration points:

**Parse text with placeholders:**
```al
var
    PlaceholderMgt: Codeunit "HCRL Placeholder Management";
    MyText: Text;
    Customer: Record Customer;
begin
    MyText := 'Hello %%CustomerName%%, your balance is %%Balance%%';
    PlaceholderMgt.ParsePlaceholders(Customer, '', MyText);
    // MyText now contains resolved values
end;
```

**Add runtime global placeholder:**
```al
PlaceholderMgt.AddGlobalPlaceHldr(MyValue, 'MyPlaceholder');
```

**Set encoding for safe output:**
```al
PlaceholderMgt.SetValueEncodingType('html'); // or 'xml', 'url', 'json'
```

**Use specific placeholder as value:**
```al
var
    Result: Text;
begin
    Result := PlaceholderMgt.ParseTextAsPlaceholder(SourceRecord, 'MyPlaceholderName');
end;
```

### Extensibility Points

Publisher events:
- `OnBeforeInsertDefPlaceHldr()`: Modify default placeholder behavior
- `OnAfterInsertDefPlaceHldr()`: Extend global placeholder set

Custom placeholders:
- Add new Placeholder Def. Type values via enum extension
- Subscribe to parsing events for custom resolution logic
- Extend Calc. Method enum for custom aggregations

### Integration with Other Modules

The Placeholder module integrates with:
- **Content Module**: Dynamic content generation
- **Table Link Module**: Cross-table relationships
- **Translation Module**: Multi-language support
- **Report Module**: Dynamic report content

## Demo and Testing

**Test Data Codeunit:** `Codeunit 73106596 "HCRL Placeholder TestDemoData"`

Features:
- Generates demo placeholder definitions (prefix: `DD_`)
- Creates test scenarios for common patterns
- Validates placeholder resolution
- Confirms on recreation to preserve manual changes

Use for:
- Learning placeholder patterns
- Testing new configurations
- Training and demonstrations
- Development reference

## Support

For support requests and questions:
- Issues (contact form): https://github.com/Hochstetter-biz/Creation-Support/issues
- Discussions (community/forum): https://github.com/Hochstetter-biz/Creation-Support/discussions
