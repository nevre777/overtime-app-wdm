# Deployment Guide

## Quick Deployment for Non-Technical Users

### For Managers (Mobile/Tablet/Windows)

#### Option 1: Email Distribution (Easiest)
1. Zip the `manager-app/` folder
2. Email it to your managers
3. Manager unzips on their device
4. Manager double-clicks `index.html`
5. Bookmark the page or add to home screen

#### Option 2: USB Drive
1. Copy `manager-app/` folder to USB drive
2. Give USB to manager
3. Manager copies folder to their device
4. Open `index.html` in browser

#### Option 3: Shared Network Drive
1. Copy `manager-app/` to shared drive (Dropbox, Google Drive, OneDrive)
2. Share link with managers
3. Managers download and extract
4. Open `index.html`

---

## Running as a Local Web Server

### Why Use a Web Server?
- PWA install works properly
- Faster performance
- Better offline support
- Professional feel

### Mac (Your Admin Machine)

#### Method 1: Python (Built-in)
```bash
cd /path/to/overtime-app-wdm/dist/admin-app
python3 -m http.server 8000
```
Open: `http://localhost:8000`

#### Method 2: Create a Launch Script
Create file: `start-admin.command`
```bash
#!/bin/bash
cd "$(dirname "$0")/admin-app"
python3 -m http.server 8000
open http://localhost:8000
```

Make executable:
```bash
chmod +x start-admin.command
```

Double-click `start-admin.command` to start server.

---

### Windows (Manager Machines)

#### Method 1: Python
1. Install Python from python.org
2. Open Command Prompt
3. Navigate to folder:
   ```cmd
   cd C:\path\to\manager-app
   python -m http.server 8080
   ```
4. Open: `http://localhost:8080`

#### Method 2: Create Batch File
Create file: `start-manager.bat`
```batch
@echo off
cd /d "%~dp0"
python -m http.server 8080
start http://localhost:8080
pause
```

Double-click `start-manager.bat` to run.

#### Method 3: Node.js http-server
```cmd
npm install -g http-server
cd manager-app
http-server -p 8080 -o
```

---

## Cloud Deployment (Free Options)

### GitHub Pages (Best for Static Sites)

1. **Create GitHub repo**:
   ```bash
   cd overtime-app-wdm
   git init
   git add .
   git commit -m "Initial deployment"
   ```

2. **Push to GitHub**:
   ```bash
   git remote add origin https://github.com/YOUR-USERNAME/overtime-tracker.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to repo Settings → Pages
   - Source: Deploy from branch
   - Branch: `main`, Folder: `/dist`
   - Save

4. **Access apps**:
   - Manager: `https://YOUR-USERNAME.github.io/overtime-tracker/manager-app/`
   - Admin: `https://YOUR-USERNAME.github.io/overtime-tracker/admin-app/`

5. **Share with managers**:
   - Send them the manager app URL
   - They bookmark it
   - Install as PWA

---

### Netlify (Easiest Drag & Drop)

1. Go to [netlify.com](https://netlify.com)
2. Sign up (free)
3. Drag `dist/` folder to deploy zone
4. Done! Get URL like: `https://overtime-tracker-abc123.netlify.app/`
5. Share URLs:
   - Manager: `/manager-app/`
   - Admin: `/admin-app/`

**Bonus**: Auto-deploy from GitHub
- Connect repo
- Auto-builds on every push

---

### Vercel (Free, Fast CDN)

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy:
   ```bash
   cd overtime-app-wdm/dist
   vercel
   ```

3. Follow prompts
4. Get production URL
5. Share with team

---

### Firebase Hosting (Google Cloud)

1. Install Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```

2. Initialize:
   ```bash
   cd overtime-app-wdm
   firebase init hosting
   ```

3. Configure:
   - Public directory: `dist`
   - Single-page app: No
   - Overwrite index.html: No

4. Deploy:
   ```bash
   firebase deploy
   ```

5. Get URL: `https://YOUR-PROJECT.web.app/`

---

## Network Deployment (Within Company)

### Your Mac as Server (Local Network)

#### Set up Admin App as always-on server:

1. **Find your Mac's IP**:
   ```bash
   ifconfig | grep "inet "
   # Look for something like: 192.168.1.100
   ```

2. **Start server**:
   ```bash
   cd /path/to/admin-app
   python3 -m http.server 8000
   ```

3. **Access from other devices** (same WiFi):
   - Manager device opens: `http://192.168.1.100:8000`
   - Bookmark it
   - Install as PWA

4. **Keep server running** (optional):
   - Use Terminal → Keep window open
   - Or use `screen`/`tmux`
   - Or create Launch Agent (macOS)

#### Create macOS Launch Agent (Auto-start on boot):

Create file: `~/Library/LaunchAgents/com.timhortons.otadmin.plist`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.timhortons.otadmin</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>-m</string>
        <string>http.server</string>
        <string>8000</string>
    </array>
    <key>WorkingDirectory</key>
    <string>/Users/YOUR-USERNAME/overtime-app-wdm/dist/admin-app</string>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

Load it:
```bash
launchctl load ~/Library/LaunchAgents/com.timhortons.otadmin.plist
```

---

## Icon Setup (Make Apps Look Professional)

### Create Icons (Simple Method)

1. **Use online tool**:
   - Go to [favicon.io](https://favicon.io/favicon-generator/)
   - Generate icon with "TH OT" text
   - Download package

2. **Rename files**:
   - `android-chrome-192x192.png` → `icon-192.png`
   - `android-chrome-512x512.png` → `icon-512.png`

3. **Copy to app folders**:
   ```bash
   cp icon-192.png manager-app/
   cp icon-512.png manager-app/
   cp icon-192.png admin-app/
   cp icon-512.png admin-app/
   ```

4. **Done!** Icons will show when installing PWA

### Alternative: Use Logo Image

If you have a Tim Hortons logo:
1. Resize to 192x192 and 512x512
2. Use free tool: [squoosh.app](https://squoosh.app)
3. Export as PNG
4. Copy to app folders

---

## Security Considerations

### Local Network Deployment
- ✅ Secure: Only accessible on company WiFi
- ✅ No internet exposure
- ✅ Fast (LAN speed)
- ⚠️ Requires your Mac to stay on

### Cloud Deployment
- ✅ Accessible anywhere
- ✅ Always online
- ✅ Fast CDN delivery
- ⚠️ Data in browser only (still secure)
- ⚠️ Use HTTPS (automatic on Netlify/Vercel/GitHub Pages)

### Recommended Setup
1. **Admin App**: Run locally on your Mac (most secure)
2. **Manager App**: Deploy to cloud (easy access for managers)
3. **Backup**: Export JSON to external drive weekly

---

## Distribution Checklist

### Before Sending to Managers:

- [ ] Test manager app on your phone/tablet
- [ ] Create employee list and export JSON
- [ ] Test import in manager app
- [ ] Create step-by-step guide (screenshots)
- [ ] Test export from manager app
- [ ] Test import into admin app
- [ ] Create video tutorial (optional, 2 mins)

### Manager Setup Package:

Include in zip/email:
1. `manager-app/` folder
2. `employee-list.json` (pre-loaded)
3. `MANAGER-INSTRUCTIONS.txt`:
   ```
   TIM HORTONS OT TRACKER - MANAGER SETUP

   1. Unzip this folder
   2. Open "index.html" in Chrome or Safari
   3. Click Settings (⚙️)
   4. Click "Import Employees JSON"
   5. Select "employee-list.json"
   6. Set your store number (1339 or 4505)
   7. Enter your name
   8. Click Save

   DAILY USE:
   - Fill out the form when someone works OT
   - Click "Record Overtime"

   END OF PERIOD:
   - Click "Export JSON"
   - Email the downloaded file to [YOUR EMAIL]

   Questions? Call/text [YOUR NUMBER]
   ```

---

## Maintenance

### Weekly Tasks
- Import manager JSON files
- Backup admin data (export JSON)
- Review analytics

### Monthly Tasks
- Update employee hourly rates if needed
- Export full data backup to external drive
- Clear old entries if needed (keep 6 months)

### When Something Breaks
1. Export current data from admin
2. Clear browser cache
3. Reload app
4. Import data back
5. If still broken, redeploy from source

---

## Advanced: Custom Domain

### Use Your Own Domain

1. **Buy domain** (e.g., `timhortons-ot.com`)
2. **Deploy to Netlify/Vercel**
3. **Add custom domain** in dashboard
4. **Update DNS** (automatic on Netlify)
5. **Share branded URLs**:
   - `timhortons-ot.com/manager/`
   - `timhortons-ot.com/admin/`

---

## Performance Tips

### Speed Up Loading
- Use HTTP server (not file://)
- Enable service worker (automatic with PWA)
- Pre-load employee list in manager app
- Clear old data periodically

### Reduce Data Size
- Archive entries older than 6 months
- Export old data before clearing
- Keep employee list under 100 people

---

## Questions?

### Contact Info
- Email: [YOUR EMAIL]
- Phone: [YOUR PHONE]
- Hours: [SUPPORT HOURS]

### Self-Help Resources
- Check `README.md` for detailed info
- Test on your own device first
- Export data before making changes
- Keep backups!
