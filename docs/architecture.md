**Summary**: This module outlines the workflow of the IDP-FinDocs system, detailing how financial documents are processed with precision and efficiency.

**Details**: The system follows a streamlined workflow to handle financial document processing, leveraging AI and modular design. Below are the key stages, illustrated with diagrams for clarity.

#### Workflow Overview
The process begins with document upload and splits into tailored paths for new and repeat documents, ensuring optimal handling.

- **Document Upload**: Users upload financial PDFs, initiating the workflow.  

- **Content Extraction & Similar Docs Retrieval (New Documents)**: For first-time documents, content is extracted, and similar documents are retrieved to enhance context.  

- **Prior Data Retrieval (Repeat Documents)**: For previously seen documents, the system leverages stored data for faster processing.  

- **Tokens Classification & Result Display**: Extracted data is classified into financial entities (e.g., debit, credit) and displayed for comparison.  

- **Validation and Correction**: Users review and correct the extracted data, ensuring accuracy.  

- **Storage for Traceability**: Processed data is stored in a database for audit and compliance purposes.  
  ![workflow](../images/workflow.png)

**Next Steps**: See [interfaces](ui_details.md).