**Summary**: This module covers the UIs under development with Express.js, focusing on user-friendly validation tools for financial data extraction.

**Details**: The IDP-FinDocs UI is designed to empower users with intuitive tools to review and validate extracted data. Key features include:
- **File Upload**: A drag-and-drop interface for uploading PDFs, initiating the processing workflow.
- **Tabular Data Display**: Extracted tokens (e.g., debits, credits) are presented in a table, with highlights on detected values for easy identification.
- **Validation Tools**:
  - **Highlighted Tokens**: Extracted financial entities are automatically highlighted, allowing users to quickly spot and verify data.
  - **Delete on Double Click**: Users can double-click a table cell to remove incorrect tokens, ensuring clean data with minimal effort.
  - **Progress Bar**: A visual progress bar tracks the system’s processing stages (e.g., extraction, retrieval, validation), providing real-time feedback.
  - **"Valider la Balance" Button**: A dedicated button to confirm balance calculations, locking validated data for storage.
- The UI is still in progress—feedback on usability and design is highly encouraged!


**UI Screenshot**:  
![UI Screenshot](../images/UI.png)


**Code Snippets**:  
```html
<div id="upload-area" ondrop="handleDrop(event)">Drop PDF here</div>
<table id="data-table">
  <tr><td ondblclick="deleteToken(this)">Debit: 30418.51</td></td>
</table>
<div id="progress-bar"></div>
<button onclick="validateBalance()">Valider la Balance</button>
<script>
  function deleteToken(cell) { cell.remove(); }
  function validateBalance() { alert("Balance validated!"); }
</script>
```

**Gotchas**: Ensure browser compatibility for drag-and-drop and double-click events; test progress bar updates on slower connections.


**Next Steps**: See [future_plans](future_plans.md).

