# Flipkart Data Extracter (UiPath Workflow)

This UiPath workflow automates Flipkart search and extracts product listing data for:

`Iphone 15 pro max 256 gb`

The extracted results are saved into `Iphone_Data.xlsx` (sheet: `Iphone`).

## Project Overview

- Project type: UiPath `Process` (Windows profile)
- Entry point: `Main.xaml`
- Target site: `https://www.flipkart.com/`s
- Output file: `Iphone_Data.xlsx`

## What The Workflow Does

1. Opens Flipkart in Chrome.
2. Checks whether the Login popup is visible.
3. If popup appears, it clicks to dismiss/shift focus and continues.
4. Types search text: `Iphone 15 pro max 256 gb` and presses Enter.
5. Uses table/data extraction on the search results (with pagination via Next link).
6. Writes extracted rows into `Iphone_Data.xlsx`, sheet `Iphone`.

## Dependencies

Defined in `project.json`:

- `UiPath.System.Activities` `[26.2.0]`
- `UiPath.UIAutomation.Activities` `[25.10.26]`
- `UiPath.Excel.Activities` `[3.4.1]`

## Prerequisites

- UiPath Studio (Windows project support)
- Google Chrome installed
- UiPath browser extension enabled for Chrome
- Internet connection
- Access to Flipkart from your network/location

## How To Run

1. Open the project folder in UiPath Studio.
2. Restore project dependencies when prompted.
3. Open `Main.xaml`.
4. Run the workflow.
5. Wait for extraction to complete.
6. Check `Iphone_Data.xlsx` -> `Iphone` sheet for results.

## Input And Output

- Input:
  - Hardcoded search keyword in workflow: `Iphone 15 pro max 256 gb`
- Output:
  - Extracted product rows written to `Iphone_Data.xlsx`
  - Data columns are currently generic (`Column0`, `Column1`, ...), based on extracted page structure.

## Notes

- `requiresUserInteraction` is enabled in project runtime options, so unattended/background execution is not intended.
- Selectors are tied to current Flipkart page structure. If Flipkart UI changes, re-indication may be needed.
- Extraction activity uses `ContinueOnError=True`, which can hide extraction issues. Add explicit validation if needed.

## File Structure

- `Main.xaml` - Main automation workflow
- `project.json` - UiPath project metadata and dependencies
- `entry-points.json` - Entry point definition
- `Iphone_Data.xlsx` - Output Excel file

## Future Improvements

- Move search keyword to an input argument or config file.
- Rename extracted columns to meaningful names (Title, Price, URL, Specs, etc.).
- Add retry and exception handling for network/UI delays.
- Add logging for total extracted records and runtime status.
