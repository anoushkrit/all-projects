# TableOCR

_Oct - Dec 2019, xtLytics_

OCR for loosely tabular documents such as menus, bills and invoices, which carry tabular information but no grid lines.

## Approach

- Text recognition with Tesseract and the Google Cloud Vision API.
- Neighbouring bounding boxes are matched with geometric heuristics.
- The output is JSON with each box's coordinates, its text and its spatial relationship to other boxes, which is used to link boxes into rows and export them to a spreadsheet.

## Limitations

Correlating data across several columns into a single spreadsheet row was not always reliable.

**Stack:** Python, Tesseract, Google Cloud Vision API, OpenCV
