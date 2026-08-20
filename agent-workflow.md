# CampusFind AI – Agent Workflow

## 1. High-Level Workflow

```text
                    Student
                       |
                       v
               +----------------+
               | CampusFind AI   |
               +----------------+
                       |
              Understand Request
                       |
          +------------+------------+
          |                         |
          v                         v
     Search Item              Report Item
          |                         |
          v                         v
 Lookup Spreadsheet         Collect Details
 Rows (Advanced)                  |
          |                       v
          |                Create Spreadsheet Row
          |                       |
          +-----------+-----------+
                      |
                      v
               Return Response
```

## 2. Search Workflow

```text
Student asks:
"Did anyone find my red Sony headphones?"

                |
                v
        CampusFind AI
                |
                v
       Extract search details
       - Item: headphones
       - Brand: Sony
       - Color: red
                |
                v
Lookup Spreadsheet Rows
(Advanced)
                |
          +-----+------+
          |            |
        Match       No Match
          |            |
          v            v
   Show relevant     Inform user
     records        no match found
```

## 3. Report Workflow

```text
Student reports an item
          |
          v
CampusFind AI identifies
Lost / Found status
          |
          v
Collect required details
          |
          v
Create Spreadsheet Row
          |
          v
Confirm successful submission
```

## 4. Google Sheets Integration

The current agent configuration shown in the project uses Google Sheets actions:

### Create Spreadsheet Row

Used when a student needs to add a new Lost or Found record.

### Lookup Spreadsheet Rows (Advanced)

Used when a student asks CampusFind AI to search existing records.

## 5. Example

### User

> I lost my black wallet near the cafeteria yesterday.

### Agent

The agent should identify this as a lost-item report and collect any missing required details.

### Action

Create a new spreadsheet row containing the configured fields.

### Result

The agent confirms that the report has been recorded.

## 6. Search Example

### User

> I lost my red Sony headphones near the cafeteria yesterday afternoon.

### Agent

The agent searches the Lost and Found spreadsheet using the relevant information.

### Possible Result

If a relevant record exists:

> I found a possible match for your red Sony headphones. Please verify the location and other details before claiming the item.

If no record exists:

> I couldn't find a matching record in the current Lost and Found database.

## 7. Important Note

This document describes the intended logical workflow. The exact fields and conditions should match the actions configured inside the published Zapier Agent.
