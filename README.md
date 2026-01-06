# Markdown to Google Doc Converter

A Python script running in Google Colab that converts markdown meeting notes into a well-formatted Google Doc with proper styling, headings, checkboxes, and mention highlighting.

## Features

- ✅ Converts markdown to Google Docs format
- ✅ Proper heading hierarchy (H1, H2, H3)
- ✅ Bullet points with proper indentation
- ✅ Checkbox conversion (`- [ ]` → Google Docs checkboxes)
- ✅ @mention highlighting (bold + blue color)
- ✅ Footer styling (italic + gray)
- ✅ Error handling and batch processing
- ✅ Works seamlessly in Google Colab

## Requirements

### Dependencies

- `google-api-python-client` - Google Docs API client
- `google-auth-httplib2` - HTTP transport for authentication
- `google-auth-oauthlib` - OAuth 2.0 authentication

### Google Cloud Setup

1. **Create a Google Cloud Project**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select an existing one

2. **Enable APIs**
   - Enable **Google Docs API**
   - Enable **Google Drive API**

3. **Create OAuth 2.0 Credentials**
   - Go to "APIs & Services" → "Credentials"
   - Click "Create Credentials" → "OAuth client ID"
   - Choose "Desktop app" as the application type
   - Download the credentials JSON file
   - Rename it to `credentials.json`

## Setup Instructions

### For Google Colab

1. **Open the Notebook**
   - Upload `markdown_to_gdoc.ipynb` to Google Colab
   - Or open it directly from GitHub

2. **Upload Credentials**
   - Upload your `credentials.json` file to Colab
   - Place it in the same directory as the notebook

3. **Upload Meeting Notes (Optional)**
   - If you have a markdown file, upload `meeting_notes.md`
   - Or use the markdown string variable in the notebook

4. **Run the Notebook**
   - Execute cells sequentially from top to bottom
   - Follow the authentication prompts when they appear
   - The notebook will create a new Google Doc with your formatted content

## How to Run

### Step-by-Step

1. **Install Dependencies** (Cell 1)
   ```python
   %pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
   ```

2. **Import Libraries** (Cell 2)
   - All necessary imports are included

3. **Configure OAuth Scopes** (Cell 3)
   - Sets up required API permissions

4. **Authenticate** (Cell 4)
   - First run: Upload `credentials.json` and authorize
   - Subsequent runs: Uses saved token

5. **Load Markdown** (Cell 5)
   - Reads from `meeting_notes.md` if available
   - Falls back to string variable if file not found

6. **Parse and Convert** (Cell 6)
   - Converts markdown to Google Docs API requests

7. **Create Document** (Cell 7)
   - Creates the Google Doc with all formatting applied
   - Displays a clickable link to the document

## Markdown Format Support

The converter supports the following markdown elements:

- **Headings**
  - `# Title` → Heading 1
  - `## Section` → Heading 2
  - `### Subsection` → Heading 3

- **Bullet Points**
  - `- Item` or `* Item` → Bullet point
  - Supports nested bullets with proper indentation (2 spaces per level)

- **Checkboxes**
  - `- [ ] Task` or `* [ ] Task` → Unchecked checkbox
  - `- [x] Task` or `* [x] Task` → Checked checkbox

- **Mentions**
  - `@username` → Bold + blue color

- **Footer**
  - Content after `---` → Italic + gray color

## Example Markdown

```markdown
# Product Team Sync - May 15, 2023

## Attendees
- Sarah Chen (Product Lead)
- Mike Johnson (Engineering)

## Agenda

### 1. Sprint Review
* Completed Features
  * User authentication flow
  * Dashboard redesign

## Action Items
- [ ] @sarah: Finalize Q3 roadmap by Friday

---

Meeting recorded by: Sarah Chen
Duration: 45 minutes
```

## Output

The script creates a Google Doc with:
- Main title as Heading 1
- Section headers as Heading 2
- Sub-sections as Heading 3
- Properly formatted bullet points
- Interactive checkboxes
- Highlighted @mentions
- Styled footer information

## Error Handling

The script includes comprehensive error handling for:
- Missing credentials file
- Authentication failures
- API rate limits (batches requests)
- Invalid markdown format
- Network errors

## Troubleshooting

### Authentication Issues

- **"credentials.json not found"**
  - Make sure you've uploaded the file to Colab
  - Check the file name is exactly `credentials.json`

- **"Access denied"**
  - Make sure you've enabled Google Docs API and Google Drive API
  - Verify your OAuth credentials are correct

### API Errors

- **"Quota exceeded"**
  - Wait a few minutes and try again
  - Check your Google Cloud project quotas

- **"Invalid request"**
  - Check your markdown format
  - Ensure all required fields are present

## File Structure

```
.
├── markdown_to_gdoc.ipynb    # Main Colab notebook
├── meeting_notes.md          # Sample markdown file (optional)
├── README.md                 # This file
└── credentials.json          # OAuth credentials (not in repo)
```

## Notes

- The first authentication requires browser interaction
- Credentials are saved in `token.pickle` for future use
- Documents are created in your Google Drive
- The script processes requests in batches of 100 (Google API limit)

## License

This project is provided as-is for educational and practical use.

## Contributing

Feel free to submit issues or pull requests for improvements!

