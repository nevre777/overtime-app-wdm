# Getting Started - Tim Hortons Overtime Tracker

## 🚀 5-Minute Quick Start

### Testing Locally (Right Now!)

Both apps are currently running at:
- **Manager App**: http://localhost:8080
- **Admin App**: http://localhost:8000

Open these URLs in your browser to test!

---

## 📱 Manager App Setup (For Field Managers)

### First-Time Setup (5 minutes)

1. **Open Manager App**
   - Visit: http://localhost:8080 (or your deployed URL)
   - Bookmark this page

2. **Click Settings (⚙️)**
   - Import employee list (`sample-employee-list.json`)
   - Set default store (1339 or 4505)
   - Enter your manager name
   - Click "Save"

3. **Add First Entry**
   - Select date (defaults to today)
   - Pick employee from dropdown
   - Enter OT hours
   - Choose reason
   - Click "Record Overtime"

4. **Export Data**
   - Click green "Export JSON" button
   - File downloads automatically
   - Send to admin via email/Slack

### Daily Workflow (30 seconds per entry)

```
1. Open app (bookmark or home screen icon)
2. Fill form (date, employee, hours, reason)
3. Click "Record Overtime"
4. Done! Entry saved to browser
```

### End of Period (Once per week/bi-weekly)

```
1. Review entries in "Recent Entries"
2. Click "Export JSON"
3. Email file to admin
4. Done! Data sent to central system
```

---

## 💻 Admin App Setup (For Owner/Manager)

### First-Time Setup (10 minutes)

1. **Open Admin App**
   - Visit: http://localhost:8000 (or your deployed URL)
   - Bookmark this page

2. **Add Employees**
   - Click "Manage Employees"
   - Add employees with hourly rates
   - Set default stores
   - Click "Save"
   - OR import `sample-employee-list.json`

3. **Export Employee List**
   - Click "Export JSON"
   - Send this file to managers for setup

4. **Test Import**
   - Get sample file from manager
   - Click "Import JSON"
   - Choose "MERGE data"
   - Verify entries appear

### Daily Workflow (View Only)

```
1. Open admin app
2. View dashboard stats
3. Check analytics charts
4. Review recent entries
5. Monitor period targets
```

### When Manager Sends Data

```
1. Receive JSON file from manager (email/Slack)
2. Click "Import JSON" in admin app
3. Choose "MERGE data" (recommended)
4. Select manager's JSON file
5. Review import summary
6. Data automatically merged!
```

### End of Period Reports

```
1. Navigate to period (dropdown)
2. View analytics tab
3. Export PDF/CSV for records
4. Archive old data (optional)
```

---

## 📂 Test Files Included

Located in `/dist/`:

### `sample-employee-list.json`
- Pre-loaded with 10 employees
- Various hourly rates ($15.50 - $20.50)
- Mix of store assignments
- **Use this to set up manager app**

### How to Use:
1. Manager app → Settings → Import Employees
2. Select `sample-employee-list.json`
3. Employees populate instantly
4. Start entering OT data

---

## 🎯 Testing the Complete Workflow

### End-to-End Test (10 minutes)

#### Step 1: Manager Side
1. Open Manager App (port 8080)
2. Import `sample-employee-list.json`
3. Add 3-5 OT entries:
   - Different employees
   - Different hours
   - Different reasons
4. Export JSON file

#### Step 2: Admin Side
1. Open Admin App (port 8000)
2. Import employee list (if needed)
3. Import manager's JSON file
4. Choose "MERGE data"
5. Verify entries appear in table
6. Check dashboard stats updated
7. View analytics charts

#### Step 3: Test Duplicate Prevention
1. Import the same manager file again
2. Choose "MERGE data"
3. Should show "0 duplicates skipped" or detect existing
4. No duplicate entries in table

✅ **If all steps work, you're ready to deploy!**

---

## 🌐 Deployment Options

### Option 1: Keep Using Localhost (Testing)
- Works great for single machine
- No deployment needed
- Start servers when needed:
  ```bash
  cd /path/to/manager-app && python3 -m http.server 8080
  cd /path/to/admin-app && python3 -m http.server 8000
  ```

### Option 2: Deploy to Cloud (Recommended)
Best for sharing with remote managers:

**Netlify (Easiest)**:
1. Go to netlify.com
2. Drag `dist/` folder
3. Get URL: `https://your-site.netlify.app/`
4. Share:
   - Managers: `/manager-app/`
   - Admin: `/admin-app/`

**GitHub Pages**:
1. Push to GitHub
2. Enable Pages in settings
3. Access at: `https://username.github.io/repo/`

### Option 3: USB Distribution
For managers without internet:
1. Copy `manager-app/` to USB
2. Include `sample-employee-list.json`
3. Add instructions: "Open index.html"
4. They work offline!

---

## 📊 Understanding Periods

### Current Setup
- **Period Length**: 14 days (bi-weekly)
- **Start Date**: September 7, 2025
- **Current Period**: Calculated automatically
- **Period Number**: 20, 21, 22, etc.

### How It Works
- App automatically detects current period
- Manager app shows current period only
- Admin app can navigate all periods
- Period changes every 14 days

### Example Timeline
```
Period 20: Sep 7  - Sep 20, 2025
Period 21: Sep 21 - Oct 4,  2025
Period 22: Oct 5  - Oct 18, 2025
...
```

---

## 💾 Data Management Best Practices

### Backups
- **Admin**: Export full JSON weekly
- **Manager**: Export after each period
- **Storage**: Keep files on external drive
- **Naming**: `ot-backup-2025-11-17.json`

### Data Retention
- Keep 6 months in browser
- Archive older data to JSON files
- Import when needed for reports

### Security
- All data stored locally (browser)
- No cloud without deployment
- Manual transfer (JSON files)
- You control everything

---

## 🛠 Troubleshooting

### Manager App

**"No employees loaded"**
→ Import `sample-employee-list.json` via Settings

**"No data to export"**
→ Add OT entries first

**Data disappeared**
→ Browser cleared storage. Import last backup.

### Admin App

**Import shows "0 added"**
→ Check JSON format or use "Replace" mode

**Charts not showing**
→ Check internet (Chart.js CDN). Wait 5 seconds after load.

**Duplicates after import**
→ Should not happen. Check entry IDs.

### General Issues

**App won't load**
→ Check server running: `lsof -i:8080` or `lsof -i:8000`

**Slow performance**
→ Clear browser cache, export data, reimport

**Lost all data**
→ Import last JSON backup (always export regularly!)

---

## 📞 Next Steps

### For Production Use:

1. **Create Icons** (Optional but nice):
   - Use [favicon.io](https://favicon.io)
   - Generate 192x192 and 512x512 PNG
   - Add to both app folders

2. **Deploy to Cloud**:
   - Follow DEPLOYMENT-GUIDE.md
   - Recommend Netlify (easiest)
   - Get permanent URLs

3. **Train Managers**:
   - Share manager app URL
   - Walk through first entry
   - Test export/send workflow
   - Provide support contact

4. **Set Up Schedule**:
   - Managers export: End of each period
   - Admin imports: Beginning of next period
   - Backups: Weekly
   - Reviews: Monthly

5. **Monitor & Adjust**:
   - Check import summaries
   - Update employee rates as needed
   - Archive old data quarterly
   - Gather feedback from managers

---

## 🎓 Learning Resources

### Files to Read
1. `README.md` - Complete documentation
2. `DEPLOYMENT-GUIDE.md` - All deployment options
3. This file (`GETTING-STARTED.md`) - Quick reference

### Key Concepts
- **LocalStorage**: Browser database (automatic)
- **PWA**: Progressive Web App (installable)
- **JSON**: Data export format (human-readable)
- **Merge**: Smart import (no duplicates)
- **Period**: Time tracking window (14 days)

---

## ✅ Success Checklist

Before going live:

- [ ] Tested manager app on mobile device
- [ ] Tested admin app on your Mac
- [ ] Imported sample employees
- [ ] Created test OT entries
- [ ] Exported from manager app
- [ ] Imported into admin app successfully
- [ ] Verified no duplicates on re-import
- [ ] Set up regular backup schedule
- [ ] Deployed to cloud (or decided on local)
- [ ] Created manager instructions
- [ ] Tested on manager's actual device
- [ ] Established support process

---

## 🚀 You're Ready!

Apps are built, tested, and documented. Choose your deployment method and start tracking overtime like a pro!

**Current Status**:
- ✅ Manager App: Running on http://localhost:8080
- ✅ Admin App: Running on http://localhost:8000
- ✅ Sample data: Available in `sample-employee-list.json`
- ✅ Documentation: Complete (3 guides)
- ✅ PWA: Enabled (installable)
- ✅ Offline: Supported (service workers)

**Quick Test**: Open both URLs above and follow the test workflow!

---

Need help? Check README.md or DEPLOYMENT-GUIDE.md for detailed instructions.
