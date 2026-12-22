# Asset and Inventory Management App

A Microsoft 365–based **Asset and Inventory Management App** built with **Power Apps**, **SharePoint**, and **Power Automate**. It provides Single Sign-On (SSO) access, centralized hardware tracking, CRUD operations, search/filter controls, a visual dashboard, and automated assignment notifications via **Microsoft Teams (Flow bot)**.

---

## Project Overview & Scope

This solution tracks **12 asset categories**:
- Laptops
- Desktops
- Company-owned mobiles
- Monitors
- Keyboards
- Mice
- Headsets
- Laptop bags
- Docking stations
- Webcams
- Routers
- Chairs

### Key Features
- **Single Sign-On (SSO):** Automatic authentication via Microsoft 365 organizational accounts.
- **Full CRUD Functionality:** Add, view, update/reassign, and delete asset records with confirmation prompts.
- **Search & Filter:** Look up assets by `AssetTag`, `SerialNumber`, or `MakeAndModel`, and filter by `AssetType`, `Location`, or `Status`.
- **Dashboard Visualization:** Summary view with a pie chart breaking down assets by type.
- **Automated Assignment Alerts:** Real-time notifications triggered whenever an asset's `AssignedTo` field changes.

---

## Architecture & Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | Microsoft Power Apps (Canvas App) | Data entry forms, asset gallery, search/filter, and dashboard chart |
| **Authentication** | Microsoft 365 SSO | Seamless sign-in using signed-in M365 credentials |
| **Data Storage** | SharePoint List (`Assets`) | Centralized inventory database with validation, versioning, and permissions |
| **Automation** | Power Automate (`Notify Asset Assignment`) | Detects changes to `AssignedTo` and dispatches notifications |
| **Notifications** | Microsoft Teams (Flow bot) | Sends real-time assignment alerts directly to the assigned user |

---

## Repository Structure

```text
asset-inventory-management-powerapps/
├── exports/
│   ├── Assets.msapp                       # Exported Power Apps Canvas App
│   └── Notify-Asset-Assignment-Flow.zip   # Exported Power Automate flow package
├── sharepoint/
│   └── Assets.csv                         # SharePoint list schema / sample data (anonymized)
├── screenshots/
│   ├── 01-flow-design-success.png         # Power Automate flow structure
│   ├── 02-app-asset-list-detail.png       # Main asset list & detail view
│   ├── 03-app-add-edit-form.png           # Add / Edit asset form
│   ├── 04-app-asset-view.png              # Asset record view
│   ├── 05-app-delete-confirmation.png     # Delete confirmation dialog
│   ├── 06-app-dashboard-chart.png         # Dashboard pie chart
│   ├── 07-sharepoint-assets-list-1.png    # SharePoint Assets list view
│   ├── 08-sharepoint-assets-list-2.png    # SharePoint Assets list columns
│   └── 09-flow-run-history.png            # Flow run history (Succeeded)
└── README.md                              # Project documentation
```

---

## SharePoint Data Schema (`Assets` List)

| Column Name | Type | Required / Validation | Description |
| :--- | :--- | :--- | :--- |
| `AssetTag` | Single line of text | Required, Unique | Internal asset tracking ID (e.g., `AST-LAP-001`) |
| `AssetType` | Choice | Required | One of the 12 asset categories listed above |
| `SerialNumber` | Single line of text | Required, Unique | Manufacturer serial number |
| `MakeAndModel` | Single line of text | Required | Brand and model name of the hardware |
| `PurchaseDate` | Date | Required | Date the asset was procured |
| `AssignmentDate` | Date | Optional | Date the asset was most recently assigned |
| `WarrantyDate` | Date | Optional | Warranty expiration date |
| `Location` | Single line of text / Choice | Required | Office, floor, or desk location |
| `AssignedTo` | Person or Group | Optional | M365 user account currently assigned the asset |
| `Status` | Choice | Required | Current state (*Available*, *Assigned*, *Needs Repair*, *Retired*) |

### Data Integrity & Security
- **Unique Constraints:** Enforced on `AssetTag` and `SerialNumber` to prevent duplicate entries.
- **Versioning:** SharePoint item versioning is enabled (`List settings > Versioning settings`) to maintain an edit audit trail and support rollbacks.
- **Permissions:** Managed via Microsoft 365 / SharePoint groups. End users authenticate via SSO; full Edit/Delete permissions are restricted to authorized IT/Admin users.

---

## App Usage Guide

1. **Sign In (SSO):** Open the app via Power Apps or Microsoft Teams. No separate login is required.
2. **Dashboard:** Click **Dashboard** in the top navigation bar to view asset distribution charts.
3. **Search & Filter:** Use the search box on the main screen to locate items by tag, serial number, or model.
4. **Add Asset:** Click **+ New**, complete the required fields, and save.
5. **Update / Reassign Asset:** Select an asset from the list, click the **Edit** icon, update fields (such as `AssignedTo` and `AssignmentDate`), and save. Reassigning the asset triggers the notification flow automatically.
6. **Delete Asset:** Select an asset, click the **Delete** icon, and confirm removal in the prompt.

---

## Power Automate Flow (`Notify Asset Assignment`)

1. **Trigger — `When an item or a file is modified` (SharePoint):** Monitors the `Assets` list.
2. **Action — `Get changes for an item or a file (properties only)` (SharePoint):** Compares current and previous item versions.
3. **Control — `Condition`:** Checks whether the `AssignedTo` column was modified.
   - **True:** Posts a formatted message with asset details (`AssetTag`, `AssetType`, `MakeAndModel`, `SerialNumber`, `Location`, `AssignmentDate`).
   - **False:** Takes no action (prevents unnecessary alerts on unrelated edits).
4. **Action — `Post message in a chat or channel` (Microsoft Teams):**
   - **Post as:** `Flow bot`
   - **Post in:** `Chat with Flow bot`
   - **Recipient:** `AssignedTo/Email` (dynamic content)

### Important Note: Email-to-Teams Workaround
In the Microsoft 365 demo tenant used for development, both the **Office 365 Outlook (`Send an email V2`)** and **Mail (`Send an email notification V3`)** connectors returned authorization errors due to Exchange Online mailbox licensing and connector restrictions.

To ensure reliable, real-time notifications, the flow uses **Microsoft Teams (`Post message in a chat or channel`)** as a live workaround.

**Re-enabling Email Alerts in Production:**
1. Open `Notify Asset Assignment` in Power Automate on a licensed production tenant with Exchange Online enabled.
2. Inside the **True** branch of the `Condition`, replace **Post message in a chat or channel** with **Office 365 Outlook > Send an email (V2)**.
3. Map the same dynamic SharePoint fields (`AssignedTo Email`, `AssetTag`, `AssetType`, `MakeAndModel`, `SerialNumber`, `Location`, `AssignmentDate`) and save.

---

## Maintenance & Troubleshooting

- **Adding New Asset Categories:** Go to SharePoint **`Assets` list > Settings > List settings > `AssetType`**, add the new choice value, and refresh the data source in Power Apps.
- **Checking Flow Failures:** Open **Power Automate > My flows > Notify Asset Assignment > 28-day run history** to inspect any failed runs.
- **`Invalid JSON at path 'recipient'` Error:** Verify the Teams `Recipient` field contains only the clean `AssignedTo/Email` dynamic value with no trailing spaces or punctuation.
