# Monthly Update Guide

## How to Update the Dashboard

This guide walks you through updating the dashboard with new monthly data.

---

## Step 1: Prepare Your Data

Export your monthly report as a CSV file with this exact structure:

```csv
Restaurants,Total Digital % of Sales,Total Digital % of Sales Goal,Kiosk % of Lobby Sales,Kiosk % of Lobby Sales Goals,Supervisor Groups
1313,59.40%,64.58%,71.12%,76.45%,Mona
2327,44.80%,46.79%,78.96%,74.05%,Frances
```

**Important**: Values should be in percentage format (e.g., `59.40%`)

---

## Step 2: Create a New JSON Data File

### File Naming Convention
- Location: `data/` folder
- Format: `[month-lowercase]-[year].json`
- Examples:
  - `april-2026.json`
  - `may-2026.json`
  - `june-2026.json`

### JSON File Structure

Use this template for your new file:

```json
{
  "month": "April",
  "year": 2026,
  "dateRange": "2026-04-01 to 2026-04-30",
  "company": "Alia Corporation",
  "totalRestaurants": 35,
  "totalSupervisors": 8,
  "kpiWeights": {
    "digitalSales": 0.60,
    "kioskLobby": 0.40
  },
  "restaurants": [
    {
      "id": "1313",
      "name": "1313",
      "digitalSales": 59.40,
      "digitalGoal": 64.58,
      "kioskLobby": 71.12,
      "kioskGoal": 76.45,
      "supervisor": "Mona"
    },
    {
      "id": "2327",
      "name": "2327",
      "digitalSales": 44.80,
      "digitalGoal": 46.79,
      "kioskLobby": 78.96,
      "kioskGoal": 74.05,
      "supervisor": "Frances"
    }
  ]
}
```

**Key Points:**
- `month`: Capitalize first letter only ("April", not "APRIL" or "april")
- `dateRange`: Format as "YYYY-MM-DD to YYYY-MM-DD"
- **Values are numbers, not strings** (e.g., `59.40` not `"59.40%"`)
- All 35 restaurants must be included
- `kpiWeights` must sum to 1.0 (100%)

---

## Step 3: Update the Dashboard

Edit `index.html` and find this line (near the top of the `<script>` section):

```javascript
const dataFile = './data/april-2026.json';
```

Change it to point to your new file:

```javascript
const dataFile = './data/may-2026.json';
```

---

## Step 4: Upload to GitHub

### Option A: Using GitHub Web Interface (Easy)

1. Go to https://github.com/joorozcoaliacorp/digital-sales-dashboard
2. Click `Add file` > `Create new file`
3. Name it: `data/may-2026.json`
4. Paste your JSON content
5. Click `Commit changes`
6. Repeat for `index.html` (update the dataFile line)

### Option B: Using Git Command Line

```bash
# Clone if you haven't already
git clone https://github.com/joorozcoaliacorp/digital-sales-dashboard.git
cd digital-sales-dashboard

# Edit the files locally
# Then commit and push
git add data/may-2026.json
git add index.html
git commit -m "Update: May 2026 digital sales data"
git push origin main
```

---

## Step 5: Verify & Deploy

1. Open `index.html` in your browser
2. Verify the data loads correctly
3. Check that rankings make sense
4. The live dashboard is now updated!

---

## Customizing KPI Weights

If you want to change how Digital Sales and Kiosk % are weighted:

1. Open your JSON data file
2. Update the `kpiWeights` section:

```json
"kpiWeights": {
  "digitalSales": 0.65,  // Increased to 65%
  "kioskLobby": 0.35     // Decreased to 35%
}
```

**Rule**: The two weights must add up to exactly `1.0` (100%)

### Example Weight Changes

| Scenario | Digital Sales | Kiosk % | Notes |
|----------|---------------|---------|-------|
| Default (balanced) | 0.60 | 0.40 | Current setup |
| Digital focus | 0.70 | 0.30 | Emphasize digital adoption |
| Kiosk focus | 0.50 | 0.50 | Equal weight |
| Kiosk priority | 0.40 | 0.60 | Emphasize kiosk usage |

---

## Troubleshooting

### "Dashboard shows old data"
- Hard refresh your browser: `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac)
- Clear browser cache and cookies
- Check that `dataFile` in `index.html` points to the correct file

### "JSON file won't load"
- Validate your JSON syntax at https://jsonlint.com
- Check file path in `index.html` matches the actual filename
- Open browser console (F12) and look for error messages
- Ensure all 35 restaurants are included

### "Rankings look wrong"
- Verify all values are numbers (not strings like `"59.40%"`)
- Check that goals are reasonable (not all the same)
- Ensure `kpiWeights` add up to 1.0
- Reload the page and hard refresh

### "I need to change supervisor assignments"
- Update the `"supervisor"` field for each restaurant in the JSON
- The dashboard will recalculate supervisor group rankings automatically

---

## Quick Checklist

- [ ] CSV data exported from source system
- [ ] Created new JSON file in `data/` folder
- [ ] Converted all 35 restaurant records
- [ ] Values are numbers (not percentage strings)
- [ ] All 35 restaurants included
- [ ] kpiWeights sum to 1.0
- [ ] Updated `dataFile` in `index.html`
- [ ] Pushed to GitHub
- [ ] Tested in browser (hard refresh)
- [ ] Rankings appear correct

---

## Questions?

Refer back to this guide or check the JSON format in `data/april-2026.json` for examples.
