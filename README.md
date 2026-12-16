# Cosmic Cell Solutions funding package

A single-page site for lenders: company details, owner contact information, and download links for the last four months of business bank statements.

- `index.html` is the whole site (no build step).
- The statement PDFs are hosted in Google Drive; each download button links to a Drive file shared as "anyone with the link".
- To update monthly, replace the oldest entry in the `months` list at the bottom of `index.html` with the new month's name and Drive file ID.
