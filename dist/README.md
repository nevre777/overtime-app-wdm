# Tim Hortons Overtime Tracker - Dual App System

A standalone HTML distribution system for tracking overtime across two Tim Hortons stores, optimized for managers in the field and centralized admin control.

## 📦 What's Included

This distribution contains two separate applications:

### 1. **Manager App** (`manager-app/`)
- **Purpose**: Lightweight data entry for field managers
- **Platform**: Mobile/tablet/Windows (touch-optimized)
- **Features**:
  - Quick OT entry form
  - Current period entries view
  - Export to JSON
  - Offline-capable PWA
  - Employee autocomplete
  - Real-time cost calculation

### 2. **Admin App** (`admin-app/`)
- **Purpose**: Central dashboard for admin/owner
- **Platform**: Desktop (Mac/Windows)
- **Features**:
  - Import JSON with merge capability
  - Full analytics & charts
  - Historical data navigation
  - Employee management with wage rates
  - Schedule tracking
  - Export to JSON/CSV/PDF
  - All CRUD operations

---

## 🚀 Quick Start

### For Managers (Field Data Entry)

1. **Open the app**:
   ```bash
   cd manager-app
   # Then either:
   # Option A: Double-click index.html (works in most browsers)
   # Option B: Serve via HTTP (recommended for PWA):
   python3 -m http.server 8080
   # Visit: http://localhost:8080
   ```

2. **First-time setup**:
   - Click the ⚙️ Settings button
   - Import employee list (get JSON file from admin)
   - Set your default store (1339 or 4505)
   - Enter your manager name
   - Save settings

3. **Daily usage**:
   - Enter OT data as it occurs
   - App saves to browser LocalStorage
   - Works offline after first load

4. **End of period** (weekly/bi-weekly):
   - Click "Export JSON"
   - File downloads as: `ot-manager-1339-period20-2025-11-17.json`
   - Send file to admin (email, Slack, AirDrop, etc.)

### For Admin (Central Control)

1. **Open the app**:
   ```bash
   cd admin-app
   # Serve via HTTP:
   python3 -m http.server 8000
   # Visit: http://localhost:8000
   ```

2. **Set up employees**:
   - Click "Manage Employees"
   - Add employees with hourly rates and default stores
   - Or import employee template JSON
   - Export employee list and share with managers

3. **Import manager data**:
   - Click "Import JSON"
   - Select "MERGE data" (recommended)
   - Choose the manager's exported JSON file
   - Review import summary
   - Data is automatically merged (duplicates skipped)

4. **View & analyze**:
   - Dashboard shows period stats
   - Navigate historical periods
   - View charts and trends
   - Manage employee rates
   - Export reports (JSON/CSV/PDF)

---

## 📊 Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                     Workflow Diagram                        │
└─────────────────────────────────────────────────────────────┘

Step 1: Admin sets up employee list
  Admin App → Export employee JSON → Share with managers

Step 2: Managers enter field data
  Manager App → Import employees → Enter OT daily → Store in LocalStorage

Step 3: End of period
  Manager App → Export JSON (period data)

Step 4: Consolidation
  Manager sends JSON to Admin (email/Slack/AirDrop)

Step 5: Admin imports
  Admin App → Import JSON → Merge data → Auto-deduplicate

Step 6: Analysis & Reporting
  Admin App → View analytics → Export reports → Make decisions
```

---

## 💾 Data Formats

### Manager Export Format
```json
{
  "version": "3.0-manager",
  "exportDate": "2025-11-17T14:30:00Z",
  "exportedBy": "John Manager",
  "store": "1339",
  "period": 20,
  "periodStart": "2025-11-10",
  "periodEnd": "2025-11-23",
  "employees": [
    {
      "id": 123456789,
      "name": "Dev S",
      "hourlyRate": 17.50,
      "defaultStore": "1339"
    }
  ],
  "otEntries": [
    {
      "id": 987654321,
      "date": "2025-11-17",
      "employee": "Dev S",
      "employeeId": 123456789,
      "hourlyRate": 17.50,
      "store": "1339",
      "hours": 5.5,
      "cost": 144.38,
      "reason": "Call-in",
      "isStatutory": false,
      "addedBy": "John Manager",
      "timestamp": "2025-11-17T08:30:00Z"
    }
  ]
}
```

### Admin Export Format
```json
{
  "version": "3.0",
  "exportDate": "2025-11-17T14:30:00Z",
  "employees": [...],
  "schedules": [...],
  "otEntries": [...]
}
```

---

## 🔧 Technical Details

### Storage
- **Manager App**: Uses `localStorage` with keys:
  - `manager_employees` - Employee list
  - `manager_otEntries` - OT entries
  - `manager_settings` - App settings

- **Admin App**: Uses `localStorage` with keys:
  - `employees` - Employee master list
  - `schedules` - Weekly schedules
  - `otEntries` - All OT entries

### PWA Capabilities
Both apps are Progressive Web Apps:
- **Installable**: Add to home screen on mobile/desktop
- **Offline**: Works without internet (after first load)
- **Cached**: TailwindCSS and Chart.js cached locally

### Browser Compatibility
- Chrome/Edge: Full support (recommended)
- Safari: Full support
- Firefox: Full support
- Mobile browsers: Full support (iOS Safari, Chrome Mobile)

### Period Calculation
- Bi-weekly periods (14 days)
- Starting: September 7, 2025 (Period 20)
- Auto-calculates current period
- Periods: 20, 21, 22, etc.

---

## 📱 PWA Installation

### Mobile (iOS/Android)
1. Open app in Safari/Chrome
2. Tap Share button
3. Select "Add to Home Screen"
4. App installs like native app
5. Launch from home screen icon

### Desktop (Mac/Windows)
1. Open app in Chrome/Edge
2. Look for install icon in address bar
3. Click "Install"
4. App opens in standalone window

---

## 🔄 Import Merge Logic

The Admin App intelligently merges data:

### Employees
- **New employee**: Added to list
- **Existing employee**: Hourly rate updated if different
- **Result**: No duplicate names

### OT Entries
- **Duplicate check**: By ID or (employee + date + hours + timestamp)
- **New entry**: Added with `importedFrom` and `importedAt` metadata
- **Duplicate**: Skipped, counted in summary
- **Result**: No duplicate entries

### Schedules
- **Duplicate check**: By ID or (employee + weekStart + store)
- **New schedule**: Added to list
- **Duplicate**: Skipped
- **Result**: No duplicate schedules

---

## 📂 File Structure

```
dist/
├── manager-app/
│   ├── index.html              # Main app (single file)
│   ├── manifest.json           # PWA configuration
│   ├── service-worker.js       # Offline cache
│   ├── icon-192.png            # App icon (192x192) - TODO
│   └── icon-512.png            # App icon (512x512) - TODO
│
├── admin-app/
│   ├── index.html              # Main app (enhanced v3.0)
│   ├── manifest.json           # PWA configuration
│   ├── service-worker.js       # Offline cache
│   ├── icon-192.png            # App icon (192x192) - TODO
│   └── icon-512.png            # App icon (512x512) - TODO
│
└── README.md                   # This file
```

---

## 🎯 Deployment Options

### Option 1: Local Files (Zero Setup)
- Unzip and double-click `index.html`
- Works immediately
- No server needed
- PWA features limited

### Option 2: GitHub Pages (Free Hosting)
```bash
git init
git add .
git commit -m "Deploy apps"
git push origin main
# Enable GitHub Pages in repo settings
# Apps available at: https://username.github.io/repo/manager-app/
```

### Option 3: Simple HTTP Server
```bash
# Python (built-in)
cd manager-app && python3 -m http.server 8080

# Node.js (if installed)
cd manager-app && npx http-server -p 8080

# PHP (built-in on macOS)
cd manager-app && php -S localhost:8080
```

### Option 4: Cloud Hosting
- **Netlify**: Drag & drop folders → instant deploy
- **Vercel**: Connect Git repo → auto deploy
- **Firebase Hosting**: `firebase deploy`
- **Cloudflare Pages**: Git integration

---

## 🐛 Troubleshooting

### Manager App Issues

**Q: Employee list is empty**
- A: Import employee JSON from admin via Settings

**Q: Export button shows "No data to export"**
- A: Add OT entries first, or check date range matches current period

**Q: Can't install as PWA**
- A: Must serve via HTTPS or localhost. Use Python HTTP server.

**Q: Data disappeared after browser update**
- A: Export JSON regularly as backup. LocalStorage can be cleared by browser.

### Admin App Issues

**Q: Import shows "0 entries added"**
- A: Check JSON format or try "Replace" mode instead of "Merge"

**Q: Charts not showing**
- A: Check internet connection (Chart.js CDN). Refresh page after first load.

**Q: Duplicate entries after import**
- A: This shouldn't happen. Contact support with JSON file.

---

## 🔐 Security & Privacy

- **Local Data**: All data stored in browser (no server)
- **No Cloud**: Zero data leaves your device (except manual JSON export)
- **Offline**: Works without internet
- **Backups**: Manual JSON export/import
- **Sharing**: Controlled (you email JSON files)

---

## 🚧 TODO / Future Enhancements

### Icons
- [ ] Create 192x192 and 512x512 PNG icons
- [ ] Add to both app folders
- [ ] Update manifest.json paths

### Nice-to-Have Features
- [ ] CSV import for bulk employee upload
- [ ] Printable OT summary reports
- [ ] Email integration for auto-send exports
- [ ] Cloud sync option (Firebase/Supabase)
- [ ] Multi-manager support with role permissions
- [ ] Push notifications for period-end reminders

---

## 📞 Support

### Quick Fixes
1. **Clear cache**: Settings → Clear browsing data → Cached files
2. **Reinstall PWA**: Remove app, clear cache, reinstall
3. **Export data**: Always export before troubleshooting
4. **Use latest browser**: Chrome/Edge 90+, Safari 14+, Firefox 88+

### Common Questions

**Can multiple managers use the same app?**
- Yes, but each will have separate data. They export individual JSON files.

**How do I handle multiple periods?**
- Manager app auto-filters to current period. Export at end of each period.

**What if two managers enter the same OT entry?**
- Admin app merge will detect duplicates and skip them.

**Can I use this for other businesses?**
- Yes! Edit HTML to change store names, periods, and branding.

---

## 📝 Version History

### v1.0 (2025-11-17)
- Initial dual-app distribution
- Manager app with export
- Admin app with merge import
- PWA support for both
- Offline capability
- Bi-weekly period tracking
- Individual wage management

---

## 📄 License

This is a custom application for Tim Hortons overtime tracking. All rights reserved.

---

## 🤝 Credits

Built with:
- [TailwindCSS](https://tailwindcss.com/) - Styling
- [Chart.js](https://www.chartjs.org/) - Analytics charts
- Vanilla JavaScript - No frameworks needed!
