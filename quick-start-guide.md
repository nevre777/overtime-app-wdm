# TIM HORTONS OT TRACKER V3 - QUICK START GUIDE

## 🚀 WHAT'S NEW IN V3

### ✅ **Individual Wage Management**
- Each employee has their own hourly rate
- Automatic cost calculation based on individual wages
- Real-time cost projections as you schedule

### ✅ **JSON Import/Export**
- Export all data to JSON for backups
- Import employee lists with wage rates
- Share data between stores/managers

### ✅ **Smart Cost Tracking**
- Shows cost per OT entry
- Weighted average wage calculations
- Period cost totals with individual rates

---

## 📊 GETTING STARTED (5 MINUTES)

### Step 1: Import Sample Employees
1. Open `ot-tracker-v3.html` in your browser
2. Click **"Import JSON"** button (top right)
3. Select `sample-employee-data.json`
4. You'll now have 10 employees with different wage rates

### Step 2: Add Your Real Employees
1. Click **"Manage Employees"** button
2. For each employee, enter:
   - Name
   - Hourly rate (their actual wage)
   - Default store (1339, 4505, or Both)
3. Click "Add Employee"

### Step 3: Input This Week's Schedule
1. Select an employee from dropdown
2. Their wage auto-populates
3. Enter hours for each day
4. Check STAT box for any statutory holidays
5. Watch the cost calculation in real-time!

### Step 4: Record Actual OT
1. When OT happens, record it immediately
2. The system calculates cost based on that employee's wage
3. STAT holidays = 2.5x their rate
4. Regular OT = 1.5x their rate

---

## 💰 HOW THE COST CALCULATION WORKS

### Example: Sarah at $23.91/hr
- **Regular hours (≤40):** $23.91 × hours
- **Overtime (>40):** $23.91 × 1.5 × hours = $35.87/hr
- **Statutory holiday:** $23.91 × 2.5 × hours = $59.78/hr

### Example: Tyler at $15.00/hr (minimum wage)
- **Regular hours:** $15.00 × hours
- **Overtime:** $15.00 × 1.5 × hours = $22.50/hr
- **Statutory holiday:** $15.00 × 2.5 × hours = $37.50/hr

---

## 📁 JSON DATA STRUCTURE

### Export Format
```json
{
  "version": "3.0",
  "exportDate": "2025-11-17",
  "employees": [
    {
      "id": 1001,
      "name": "Sarah Kowalchuk",
      "hourlyRate": 23.91,
      "defaultStore": "1339"
    }
  ],
  "schedules": [...],
  "otEntries": [...]
}
```

### Import Your Own Employee List
Create a JSON file with just employees:
```json
{
  "employees": [
    {"name": "John Doe", "hourlyRate": 18.50, "defaultStore": "1339"},
    {"name": "Jane Smith", "hourlyRate": 22.00, "defaultStore": "4505"}
  ]
}
```

---

## 🎯 QUICK WAGE REFERENCE (Saskatchewan)

- **Minimum Wage:** $15.00/hr
- **Typical Team Member:** $15.00-16.50/hr
- **Experienced Team Member:** $16.50-18.00/hr
- **Shift Supervisor:** $18.00-21.00/hr
- **Assistant Manager:** $21.00-25.00/hr
- **Store Manager:** $23.00-28.00/hr

---

## 💡 PRO TIPS

### Backup Your Data
1. Click **"Export JSON"** weekly
2. Save with date in filename
3. Store in Google Drive/Dropbox

### Bulk Import Employees
1. Export current data
2. Edit in any text editor
3. Add all employees at once
4. Import back

### Track Different Rates
If someone gets a raise:
1. Go to Manage Employees
2. Click "Edit" next to their name
3. Enter new rate
4. All future calculations use new rate

### Share Between Stores
1. Export from Store 1339
2. Send JSON file to Store 4505 manager
3. They import and have all employee data

---

## ⚠️ IMPORTANT NOTES

1. **Past entries keep their original rates** - If you change an employee's wage, it only affects future entries
2. **Always backup before importing** - Import replaces ALL data
3. **JSON files are plain text** - Can be edited in Notepad/TextEdit if needed
4. **No personal data in exports** - Only names and wage rates, safe to share

---

## 🚨 TROUBLESHOOTING

### "Employee not showing in dropdown"
- Click "Manage Employees" and add them

### "Wrong cost calculation"
- Check the employee's hourly rate in Manage Employees
- Verify if STAT holiday is checked

### "Lost all my data"
- Check browser's localStorage: `localStorage.getItem('employees')`
- Restore from your last JSON export

### "Import not working"
- Ensure JSON file is valid (no syntax errors)
- File must have "employees" array

---

## 📞 WORKFLOW EXAMPLE

**Monday Morning:**
1. Import last week's JSON backup
2. Input this week's schedule for all employees
3. See projected OT costs immediately

**Daily at 2 PM:**
1. Check who's approaching 40 hours
2. Make decisions on early dismissals
3. Record any approved OT

**Friday Evening:**
1. Export full data as JSON
2. Email to yourself as backup
3. Review week's OT costs by employee

---

## 🎯 MONEY-SAVING FORMULA

With individual wage tracking, you can now see:
- **High-wage employees** approaching OT → Send home early
- **Lower-wage employees** available → Let them cover
- **Example:** Swap Sarah ($35.87 OT) with Tyler ($22.50 OT) = **Save $13.37/hour**

Over a pay period, strategic swapping based on wages can save **$500-1000** easily!
