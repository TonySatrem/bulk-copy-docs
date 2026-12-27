# Bulk Copy for Jira

Copy selected Jira Cloud issues into a status update, release notes or a spreadsheet.

1. Open **All work** in Jira and select the rows you want.
2. Choose **Apps → Bulk Copy** above the results. Check the selected issues in the dialog.
3. Choose **Plain text**, **Markdown** or **CSV**. Include the key, summary, URL or a combination. For clickable Markdown references, include the key and URL.
4. Check the preview and select **Copy to clipboard**. Paste into your destination. An application that does not render Markdown may display the raw link syntax.

You can also open **Apps → Bulk Copy for Jira**. The initial list shows issues updated within 30 days. Search by summary or issue key, or switch to JQL for a custom query. Select rows and load more results as needed.

## Troubleshooting

- **Missing issues** — Check your Jira permissions and filters. The app can only retrieve issues you can browse.
- **Clipboard blocked** — Select the text in the preview and use your browser's copy command.
- **Subscription message** — Ask your Jira administrator to check the Marketplace trial or subscription.
- **CSV import** — Use a comma delimiter and UTF-8. A leading apostrophe protects spreadsheet cells that could be interpreted as formulas.

## Support

Email [Bulk Copy support](mailto:tonysatrem@gmail.com) with the browser name, format, steps to reproduce and expected result. Use fictional examples. Do not send real issue content, credentials or access tokens. Report security concerns privately by email with “Security” in the subject.

[Privacy policy](PRIVACY.md) · [End User Terms](TERMS.md)
