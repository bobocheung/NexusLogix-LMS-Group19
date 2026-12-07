# NexusLogix LMS — Group 19

**Logistics Management System · Software Engineering Group Project**

This is a working prototype built from the Group 19 presentation. It turns the three functional pillars, four primary actors, layered architecture, non-functional requirements, and test strategy into an app you can operate directly in a browser.

- **Order Management** — place orders, track shipments, scan barcodes / QR codes, send automatic notifications, and capture POD and receipts
- **Inventory & Warehouse** — automatic warehouse allocation based on distance, stock, and capacity
- **Transportation** — GPS routes, smart dispatch, a driver app, and cost management
- **RBAC** — five roles: Operations Admin, Dispatcher, Warehouse Manager, Driver, and Customer
- **Architecture page** — the presentation’s layered architecture, integrations, NFRs, and validation matrix, shown in the app

> This is a **front-end prototype**. Orders, inventory, GPS, SMS / email, payments, and camera scanning are all simulated. No backend, database, or third-party account is required. All data lives in the browser `localStorage` and can be restored with **Reset demo data** in the sidebar.

Each of the presentation’s three objectives has a matching interactive path:

1. **Automate order tracking** → status timeline + automatic SMS/email records + customer self-service.
2. **Optimize allocation and transport** → stock/capacity-aware hub selection + smart dispatch + 2-opt route optimisation.
3. **Deliver real-time visibility** → customer portal, driver app, dispatcher board, and GPS map.

![Operations overview](screenshots/dashboard.png)

---

## 1. Quick start

1. Unzip `NexusLogix-LMS-Group19.zip`.
2. Double-click **`logistics-lms-app/index.html`** (latest Chrome or Edge recommended).
3. Use the sidebar to navigate. No packages to install and no server to start.

Tips:

- **Switch roles**: use **View as** in the top bar to switch instantly between Operations Admin, Dispatcher, Warehouse Manager, Driver, and Customer. The sidebar hides workspaces the current role cannot access.
- **Camera scan**: **Scan parcel** tries to use the device camera. If there is no camera, permission is denied, or `file://` is restricted, the app falls back to a demo scan (type or pick a sample tracking number).
- **Persistence**: a refresh does not clear data. **Reset demo data** restores the original 15 orders and 65 hub SKU stock positions.
- **Real camera**: open the app over localhost or HTTPS if you want the device camera. Demo mode works in any environment.

---

## 2. Five roles and RBAC

**View as** in the top bar switches all of the following at once:

- the home workspace
- the modules shown in the sidebar
- action buttons and role-aware exception / audit access

| Role | Demo persona | Default workspace | Visible modules |
|---|---|---|---|
| **Operations Admin** | Alex Wong | Overview | All (including System architecture) |
| **Dispatcher** | Karen Lee | Dispatch board | Overview, Orders, Dispatch, Exceptions, Audit |
| **Warehouse Manager** | Ming Kwok | Warehouse | Orders, Warehouse, Exceptions, Documents, Audit |
| **Driver** | Yip Long | Driver app | Driver app, Exceptions |
| **Customer** | Chan Ka-yan | Customer portal | Customer portal |

![Customer portal](screenshots/portal.png)

RBAC is more than a visual filter:

- `navigate()` blocks a role from opening a view it is not allowed to use.
- When a customer clicks **Book a delivery** in the portal, the app creates a customer booking, not a supplier order.
- The **Role-based access matrix** on the System architecture page maps each use case to an actor. Only Admin can open that page.

> Maps to the presentation: the Customer / Warehouse Manager / Dispatcher / Driver use-case diagram, and the non-functional requirement “Role-based access control”.

---

## 3. Presentation requirements → app implementation

| Presentation item | Where in the app | Implementation |
|---|---|---|
| Place and track orders in real time | Orders / Supplier portal / Customer portal | Create orders, status timeline, ETA, map, notification log |
| Automatic warehouse allocation based on **distance, stock and capacity** | Warehouse / allocation engine | score = distance + capacity penalty + stock check; allocation only when stock is sufficient, with an immediate stock deduction |
| Barcode / QR scanning for check-in and delivery | Orders / Driver app → Scan | Camera preview (when available) + demo scan; warehouse check-in / handover |
| Dynamic route planning and driver assignment | Dispatch board | Smart dispatch, nearest-neighbour + 2-opt, route plan, start route |
| Automated SMS / Email notifications | Customer portal / Alerts panel / Audit | Every status change writes SMS + email records; per-order toggle |
| Exception handling for failed delivery / damaged items | Exceptions | Reported → Triage → Resolution → Closed; redeliver / replacement / return |
| Electronic POD and receipt management | Documents / Driver app / Order drawer | Canvas signature POD, automatic receipt, image / PDF upload, download |
| Customer / Supplier / Driver portals | Customer portal / Supplier portal / Driver app | Three actor-facing surfaces |
| Layered architecture & integrations | System architecture | Presentation / Application services / Data & audit; GPS, Notification, Payment, Route optimizer, Maps |
| Non-functional requirements | System architecture | Query latency, availability, RBAC, encryption, data consistency, audit completeness |
| Validation strategy | System architecture | Test scope and coverage for Tracking, Capacity, Routing, Exceptions, Audit |
| Incremental Scrum | README / demo narrative | Shown as a working increment; features grouped by module |

---

## 4. Suggested demo flow (about 8–10 minutes)

### Step 1 — Admin: control tower

Start as **Operations Admin** (the default).

- Review 5 hubs, 6 vehicles, and 9 active shipments.
- KPIs: active shipments, on-time delivery, automated alerts, cost saved.
- Automatic notification feed at the bottom right. **System architecture** in the sidebar can be shown later.

### Step 2 — Switch to Warehouse Manager: stock + capacity allocation

Top bar → **View as → Warehouse Manager**.

- Open **Stock & capacity-aware allocation**. The allocation queue shows the SKU, best hub, stock, and slots for `SL-24091`.
- The **Inventory watchlist** below lists 5 low-stock SKUs. **Reorder** restocks a SKU and writes an audit event.
- **Network capacity** includes a Stock watch column. Kowloon Bay’s DOC-8001 is set to 0 on purpose to show a stock-out.
- **Allocate** / **Allocate automatically** only selects hubs with enough stock, then deducts stock immediately.

### Step 3 — Customer: self-service booking + tracking

Top bar → **View as → Customer**.

- The customer portal shows only the customer workspace (RBAC).
- In the hero, click **Book a delivery**: enter product / SKU, quantity, and district. The supplier field is hidden; the allocation engine chooses fulfilment.
- After submit: automatic allocation, stock deduction, the shipment appears in the portal, and SMS / email records are created.
- Switch shipments, review the timeline, map, POD / receipt, toggle notifications, or **Report an issue**.

### Step 4 — Driver: next stop + POD

Top bar → **View as → Driver**.

![Driver app](screenshots/driver.png)

- The driver app shows the route for **V-04 / Yip Long**, the next stop, stop manifest, live map, and shift summary.
- Click **Confirm delivery** → sign → **Save proof of delivery**:
  - the order becomes Delivered;
  - a POD and a shipping receipt are generated;
  - the customer is notified;
  - the driver manifest and progress update immediately.
- **Navigate**, **Issue**, and **Call dispatch** are all interactive.

### Step 5 — Dispatcher: smart dispatch + route optimisation

Top bar → **View as → Dispatcher**.

- **Smart dispatch** assigns unassigned shipments to suitable vehicles.
- **Optimise routes** improves routes with 2-opt; a toast shows km / HK$ saved.
- The route plan on the right switches between `V-01`–`V-06` and shows per-stop ETA, fuel, driver time, tolls, and cost per stop.

### Step 6 — Exception workflow

Switch back to Admin, Warehouse, or Dispatcher:

- **Exceptions → EX-1043**: Start triage → Set resolution (redeliver / replacement / return) → Close case.
- The customer is notified; order ETA / status / vehicle update automatically; Audit records the full flow.
- `EX-1042` is the damaged-item example; `EX-1041` is a closed address-issue example.

### Step 7 — System architecture / validation

As **Admin → System architecture**:

![System architecture](screenshots/system.png)

- Three layers plus five external services.
- NFR cards: query < 2s, availability, RBAC, AES-256, data consistency, audit completeness.
- Role access matrix mapped to use cases / actors.
- Validation coverage: Tracking, Capacity, Routing, Exceptions, Audit.
- NFR figures are demo telemetry, not production measurements.

### Step 8 — Audit trail / documents

- **Audit trail**: search `allocation`, `notification`, or `exception`; export CSV.
- **Documents**: preview POD / receipt, upload a new document, download.
- **Orders**: status, route, ETA, POD / alerts for every shipment; click a row to open the drawer.

---

## 5. Core logic

### 5.1 Stock + capacity + proximity allocation

Each unallocated order is scored against every hub:

```text
score = distance(km)
      + capacity_penalty (utilisation > 85% ? 4 : utilisation * 2)
      + stock_penalty (stock < qty ? BLOCKED : stock < qty * 3 ? 2.5 : 0)

eligible = free_slots > 0
        && utilisation < 95%
        && stock >= order.qty
```

- The eligible hub with the lowest score is selected.
- On success, `stock -= qty`, so the same SKU cannot be double-sold.
- If no hub has enough stock or capacity, the order stays `Pending`.
- A return resolution adds stock back to the original hub.
- Reorder increases stock and writes an audit event.

### 5.2 Route optimisation

- **Smart dispatch**: assigns shipments by home hub, free stops, weight capacity, and load ratio.
- **Route plan**: builds an initial route with nearest-neighbour, then improves it with 2-opt.
- **Costs**: fuel / energy = distance × vehicle fuel cost; driver time = (distance / 32 km/h + stops × 6 min) × labour rate; plus tolls.
- **Savings**: the distance difference before and after optimisation × (fuelCost + labourRate / 32) is added to `costSaved` and written to the audit log.

### 5.3 Event-driven notifications + audit

```text
Status change
  → timeline event
  → SMS alert (if enabled)
  → email alert (if enabled)
  → audit event (Auto-notification)
  → same event reflected in Customer portal / Driver app
```

Audit also records: order created, auto-allocation (hub / distance / utilisation / stock / score), barcode scan, document upload, exception report / triage / resolution / close, reorder, route optimisation, and role-visible user actions.

### 5.4 Exception workflow

```text
Reported → Triage → Resolution → Closed
```

Resolution options: redeliver next business day, dispatch a replacement, or return to warehouse. Closing a case updates shipment status / ETA, reassigns a vehicle when applicable, notifies the customer, and writes an audit event.

---

## 6. Architecture and non-functional requirements

The System page follows presentation slides 14–18:

```text
Presentation       Customer Portal · Dispatcher Dashboard · Driver App
Application        Order · Inventory · Warehouse · Transport
Data & audit       Operational DB · Event Log · Audit Trail
External           GPS Service · Notification Service · Payment Gateway
                   Route Optimizer · Maps Tiles
```

- **Production target**: React.js, React Native, Node.js / Express, PostgreSQL, MongoDB, Google Maps, Twilio / SendGrid, Stripe.
- **Prototype**: a single-page HTML/CSS/JavaScript app. Local services stand in for the API, database, notifications, GPS, and payment capture, so the demo runs offline with no setup.
- NFR cards and validation coverage are illustrative demo figures. Production needs real monitoring and test evidence.

---

## 7. Seed data

| Data | Count |
|---|---|
| Hubs | 5 (Kwai Chung, Sha Tin, Kowloon Bay, Fanling, Aberdeen) |
| Vehicles | 6 (truck, EV van, cargo bike) |
| Products / SKUs | 13 |
| Inventory positions | 65 (5 hubs × 13 SKUs) |
| Orders | 15 seeded + more can be created in the demo |
| Low-stock SKUs | 5 (including 1 stock-out) |
| Open exceptions | 2 (failed delivery, damaged item) |
| Closed exception | 1 (address issue) |
| Documents | 3 PODs + 3 receipts |

Tracking numbers that are useful in a demo:

- `SL-24091` — pending; good for allocation / warehouse check-in
- `SL-24081` — out for delivery; good for handover + signature + POD
- `SL-24094` — failed delivery exception
- `SL-24084` — damaged item exception
- `SL-24083` / `SL-24089` / `SL-24095` — delivered, with POD / receipt already on file

---

## 8. File structure

```text
logistics-lms-app/
├── index.html               # App shell + inline SVG icon sprite
├── styles.css               # Design system, layouts, driver/system pages, responsive
├── app.js                   # Seed data, services, role model, views, modals, events
├── README.md
└── screenshots/
    ├── dashboard.png
    ├── warehouse.png
    ├── driver.png
    ├── system.png
    ├── portal.png
    └── dispatch.png
```

Main data structures:

- `DB.orders` — order, shipment status, SKU / qty, payment, timeline, POD
- `DB.inventory` — hub × SKU quantity / reorder point
- `DB.warehouses` — capacity / utilisation
- `DB.vehicles` / `DB.drivers` (the driver lives on the vehicle record)
- `DB.exceptions`
- `DB.alerts`
- `DB.audit`
- `DB.documents`

---

## 9. Known limitations (demo scope)

- There is no real backend, login, database, GPS device, or payment gateway.
- SMS / email entries are on-screen notification records. Nothing is actually sent.
- Camera scanning shows a camera preview and the scan flow. Real barcode / QR decoding needs a library such as `BarcodeDetector` or ZXing.
- NFR figures and validation coverage are demo data, not a formal test report.
- Isolation between customer, supplier, and driver data is demo-level. Production needs server-side authorization and tenant isolation.
- All data is stored in `localStorage` for this browser only. **Reset demo data** restores the seed set.
- The prototype is a single-page vanilla JS app so it can be shown offline. A production build can be split along the presentation stack: React / Node / PostgreSQL / MongoDB.

---

## 10. Notes

The app exists so the abstract content of the Group 19 presentation can be clicked and observed:

- which role performs each **use case**;
- **stock + capacity-aware allocation** in action;
- the event flow between **dispatch / driver / customer**;
- **exception recovery** and **audit completeness**;
- how **layered architecture / NFR / validation** map onto the demo.

Start as **Operations Admin** on the overview, then follow section 4 and switch roles as you go.
