# ds_Dhana_Sekhar

Assignment: Trader Behavior Insights (Hyperliquid historical trades vs Bitcoin Fear/Greed)

## Structure
- notebook_1.ipynb : main Colab notebook (this file)
- csv_files/ : processed csv outputs (daily_aggregates_with_sentiment.csv, trades_with_sentiment.csv, summary.txt)
- outputs/ : charts (png)
- ds_report.pdf : final summary / insights (create/attach)
- README.md : this file

## How to run
1. Upload the original CSVs to your Google Drive.
2. Open `notebook_1.ipynb` in Google Colab and run all cells top-to-bottom.
3. Outputs saved under `/content/drive/MyDrive/ds_Dhana_Sekhar/` (csv_files & outputs).
4. Zip was produced at `/content/ds_Dhana_Sekhar.zip`.

## Notes
- Timestamp parsing is robust: supports human-readable strings and epoch in ms/seconds.
- If your file paths are different, update HIST_PATH and FG_PATH variables in the notebook.
