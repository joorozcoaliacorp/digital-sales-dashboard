# Digital Sales Dashboard

Monthly performance rankings dashboard tracking **Total Digital % of Sales** and **Kiosk % of Lobby Sales** across 35 restaurants and 8 supervisor groups for **Alia Corporation**.

## 📊 Features

- **Ranking Page**: Full restaurant rankings with composite scores and supervisor group analysis
- **Ranking Data**: Detailed KPI metrics, goals, and variance analysis
- **80/20 Analysis**: Top and bottom 5 performers by each metric
- **Monthly View**: Track progress against monthly goals
- **Goal Variance**: See which locations are ahead/behind targets
- **Responsive Design**: Works on desktop and mobile devices

## 📁 File Structure

```
digital-sales-dashboard/
├── README.md                    # This file
├── index.html                   # Main dashboard (open this in a browser)
├── data/
│   └── april-2026.json         # Monthly data (edit this to update)
└── docs/
    └── UPDATE_GUIDE.md         # Instructions for monthly updates
```

## 🚀 Quick Start

### View the Dashboard
1. Download the repository or clone it:
   ```bash
   git clone https://github.com/joorozcoaliacorp/digital-sales-dashboard.git
   ```
2. Open `index.html` in your web browser
3. The dashboard will load with the latest data from `data/april-2026.json`

### Update Monthly Data
See `docs/UPDATE_GUIDE.md` for detailed instructions on:
- Preparing your monthly data
- Converting CSV to JSON format
- Uploading new data files
- Changing KPI weights

## 📈 KPI Weights

Default weights (adjustable each month):
- **Total Digital % of Sales**: 60%
- **Kiosk % of Lobby Sales**: 40%

Weights are stored in the data JSON file and can be customized each month.

## 📋 Data Format

Each monthly data file includes:
- Restaurant ID and name
- Current metrics (Digital %, Kiosk %)
- Goal metrics
- Supervisor group assignment
- Composite score ranking

## 🔄 Monthly Update Process

1. Export your monthly report from your data source
2. Create a new JSON file in the `data/` folder
3. Update the `dataFile` variable in `index.html` to point to the new file
4. Push to GitHub
5. The live dashboard updates automatically

## 🎨 Customization

The dashboard uses:
- **Color Scheme**: Professional grayscale with accent colors
- **Typography**: DM Serif Display, DM Mono, DM Sans
- **KPI Scoring**: Weighted composite score ranking

All styling is in the `<style>` section of `index.html`.

## 🤝 Support

For questions about updating the dashboard, see `docs/UPDATE_GUIDE.md`.

---

**Dashboard Created**: April 2026  
**Company**: Alia Corporation  
**Restaurants**: 35  
**Supervisor Groups**: 8
