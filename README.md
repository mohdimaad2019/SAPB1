🚀 SAP B1 to DMS Integration Service
This C# Windows Service automates the process of fetching AR Invoice data from SAP Business One, converting it to JSON format, and posting it to an external DMS (Document Management System). It supports both normal and cancellation invoices, and logs statuses in custom UDFs.

📌 Features
Connects to SAP B1 via DIAPI

Calls custom SPs:

UTL_GET_SalesInvoiceDATA

UTL_GET_SalesInvoice_Cancellation_DATA

UTL_GET_DISPATCH_SUMMARY

Sends formatted JSON data to the configured DMS API

Updates UDFs in OINV after successful or failed transmission

Handles dispatch summary in addition to invoices

Error logging and debug mode supported

🔧 Configuration
Set your database and API credentials in Settings.txt and App.config.

Settings.txt (in executable path)
php-template
Copy
Edit
<DBServer>|<DBName>|<DBUser>|<DBPassword>|<DbType>
Example:

pgsql
Copy
Edit
192.168.0.1|SBODemoIN|sa|password|MSSQL2017
App.config
xml
Copy
Edit
<appSettings>
  <add key="URL" value="https://your-dms-url.com/api/invoices"/>
  <add key="AuthKeySalesInvoice" value="your-auth-key"/>
  <add key="AuthKeyDispatchSummary" value="your-dispatch-auth-key"/>
</appSettings>
📤 JSON Payload Structure (AR Invoice)
json
Copy
Edit
[
  {
    "Customer_Code": "C0001",
    "Customer_Name": "ABC Ltd",
    "Doc_No": "INV-0001",
    "Doc_Date": "2025-08-01",
    "Remarks": "30-day credit",
    "Document_Value": "50000",
    "LineDetails": [
      {
        "Item_No": "I001",
        "Item_Description": "Widget",
        "Quantity": "10",
        "Unit_Price": "5000",
        "Tax_Amount": "500",
        "Total_Value": "55000"
      }
    ]
  }
]
📥 Response Example (from DMS)
json
Copy
Edit
{
  "type": "SUCCESS",
  "data": [
    {
      "doc_number": "DMS-INV-001",
      "status": "SUCCESS"
    }
  ]
}
📄 UDF Fields Updated
Field	Description
U_DMSStatus	"SUCCESS" or "Failed"
U_RESP_DOCNUM	DMS Document Number (if success)
U_FinalInv	"Y" if posted successfully
U_ReqJSON	Stores posted JSON request (optional)
U_DMSStatus_DS	Dispatch Summary post status
U_ReqJSON_DS	Dispatch Summary JSON (optional)

🧪 Debug Mode
To test this service outside of Windows Services:

csharp
Copy
Edit
new Service1().onDebug();
🛠 How It Works
Reads DB connection details from Settings.txt

Queries OINV for invoices needing sync

Calls stored procedure to get invoice data

Builds JSON using SalesInvoiceModel

Posts data to DMS using HttpWebRequest

Handles and logs response

Updates SAP B1 UDFs

📁 Folder Structure
arduino
Copy
Edit
/SERVICE_SAP_TO_DMS
├── Service1.cs
├── Models/
│   ├── SalesInvoiceModel.cs
│   └── DispatchSummaryModel.cs
├── Settings.txt
├── App.config
├── README.md
📋 Notes
Make sure DMS API supports the posted structure

Use HTTPS with certificate validation disabled in dev

Requires SAP DIAPI to be installed on the system

