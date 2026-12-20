KINGSMAN — SINGLE SHEET FRONTEND PACKAGE

This package changes the local application data model to ONE order = ONE row.
It does not include or modify Cloudflare Worker code.

FILES
- index.html: application screens and order form
- style.css: layout and styling
- app.js: form logic, local-first saving, pending/ready/delivered, payments, summary, API calls
- database/db.js: IndexedDB database and the exact 26-column row structure
- database/headers.json: exact Google Sheet header order
- js/login.js: shared PIN login (existing API actions retained)
- js/service-worker-register.js, service-worker.js, manifest.json: PWA/offline shell

SINGLE SHEET HEADERS (A:Z)
A ID
B Timestamp
C Date
D Customer Name
E Contact No
F Address
G Lambai
H Bazu
I Teera
J Gala
K Shirt
L Chati
M Qamar
N Shalwar
O Paincha
P Tafseel
Q Front Jaib
R Shalwar Jaib
S Side Jaib
T Order Receiving Date
U Expected Delivery Date
V Ready
W Delivered
X Total Amount
Y Received
Z Arrears

LOCAL BEHAVIOUR
- New orders are stored as one record in IndexedDB.
- ID is generated automatically; Timestamp is set automatically for new orders.
- Editing an order updates the same ID, not a new row.
- Arrears is calculated as Total Amount minus Received.
- Ready and Delivered are separate Yes/No fields.
- Queue stores changes when the API cannot accept them, for later sync.

CLOUDFLARE / GITHUB INTEGRATION — NOT INCLUDED YET
The existing API URL remains in app.js. The Worker must later be updated to support this single-row API contract:
- getOfflineData -> return { rows: [ { ...26-column row fields... } ] }
- saveOrder -> receive data.row and upsert by row.ID (never append duplicate when ID exists)
- changeOrderStatus -> receive data.id and data.row (update same ID)
- addPayment -> receive data.id and data.row (update Received and Arrears on same ID)

The PIN endpoints used by js/login.js are retained from the previous application:
pinStatus, createPin, loginPin, changePin.

IMPORTANT
Do not delete your old deployment or old browser data while testing. Test this package on a separate deployment first. The new IndexedDB store is named "orders" and uses database version 3; old data in other stores is not deleted, but this package does not automatically convert old multi-table records into the new single-row format.
