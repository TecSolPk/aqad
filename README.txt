AQAD SOFTWARE — HOW TO USE
==========================

No installation. Double-click "Aqad_PDF_to_Excel.html" — it opens in
Chrome or Microsoft Edge. No internet needed. Files never leave the computer.

MODE 1 — PDF -> EXCEL LIST
--------------------------
1. Drag Aqad PDF files into the green box (or click and select, or whole folder).
2. The list is made automatically: S.No, sponsor ID, visa, passport,
   profession, sponsor name, worker name.
3. Every cell is editable. Green = edited by you, yellow = missing,
   brown = duplicate.
4. "Add to existing Excel list" loads an old list and continues serials
   (old list ends at 15, new rows start at 16).
5. Click "Download Excel list".

MODE 2 — EXCEL LIST -> AQAD PDFs  (brown fields auto-replace)
-------------------------------------------------------------
1. Click tab "2) Excel list -> Aqad PDFs".
2. FIRST choose the PDF pattern (1 to 5).
3. Then "Upload Excel list on this pattern" and choose Aqad_List.xlsx.
   (Or "Use rows from Mode 1".)
4. Type the manual things once: date (green, editable), membership and
   reference numbers (yellow — reference moves +1 for every next PDF),
   salary, contract years.
5. Optional: tick "Show brown highlight" to check which fields were
   replaced automatically from Excel.
6. "Preview first PDF" to see one, then "Generate Aqad PDFs (ZIP)".
   You get one PDF per Excel row, named like 1_WORKER_NAME.pdf.

Brown fields replaced automatically from Excel:
sponsor name, sponsor ID, worker name, passport number, visa number,
profession. Everything else in the pattern stays the same.

Note: generated PDFs are clean draft contracts for chamber attestation.
The chamber QR is not copied onto changed data, so verification remains
genuine. Membership/reference are whatever you type manually.
