# WhatsApp chat analysis

A local Python script for exploring activity in a plain-text WhatsApp export. It reports message totals, frequent senders, common words and keyword mentions. Matplotlib displays a daily activity chart and a word cloud.

## Run a private local analysis

Use a Python virtual environment and install the packages imported by [whatsapp_summary.py](whatsapp_summary.py).

```bash
python -m pip install pandas matplotlib wordcloud
python whatsapp_summary.py
```

The script reads `chat.txt` from the current working directory. For a private export, keep the file outside the repository, change into its directory and run the script using its absolute path. Keep exports and generated charts out of commits.

## Expected input

The parser expects UTF-8 text with day-first dates, a four-digit year and a sender followed by a colon. These fictional lines illustrate the format.

```text
15/09/2025, 09:10 - Alex: The assignment is ready
15/09/2025, 09:12 - Sam: Is the deadline Friday?
16/09/2025, 14:00 - Alex: Let's review the test notes
```

With this sample, the parser should count three messages across two dates. The default keywords are `assignment`, `exam`, `test` and `deadline`. Edit `KEYWORDS` near the top of the script to change them.

## Reading the results

Close each chart window to continue to the next output. The script counts matching messages for each keyword. It does not reconstruct multiline messages or summarize conversation meaning. If the count is unexpectedly low, compare the date and sender separators in the export with the regular expression in `parse_chat`.
