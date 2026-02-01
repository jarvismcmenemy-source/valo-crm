# VALO CRM - Pipeline Tracker

A lightweight, self-contained CRM web application for tracking sales pipelines and deals. Built for VALO Studios (Chris McMenemy's AI consultancy).

![VALO CRM](https://img.shields.io/badge/VALO-CRM-blue?style=flat-square)
![Version](https://img.shields.io/badge/version-1.0.0-green?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

## Features

- **Kanban Board View** - Drag and drop deals between pipeline stages
- **List View** - Sortable, filterable table view of all deals
- **Dashboard** - Key metrics, charts, and recent activity
- **Pipeline Stages**: Lead → Qualified → Proposal Sent → Negotiation → Closed Won/Lost
- **Deal Fields**: Name, Company, Email, Value (£), Stage, Last Contacted, Notes
- **Local Storage** - Data persists in browser (no backend required)
- **Dark Mode** - Toggle between light and dark themes
- **Export/Import** - JSON backup and restore functionality
- **Mobile Responsive** - Works on desktop, tablet, and mobile

## Quick Start

Simply open `index.html` in any modern web browser. No server or build step required.

```bash
# Clone the repository
git clone https://github.com/jarvismcmenemy-source/valo-crm.git

# Open in browser
cd valo-crm
open index.html
```

## Usage

### Adding a Deal
- Click the "Add Deal" button in the header (or the floating + button on mobile)
- Fill in the deal details
- Click "Save Deal"

### Moving Deals
- **Board View**: Drag and drop cards between columns
- **List View**: Edit the deal and change its stage

### Views
- **Board**: Kanban-style pipeline visualization
- **List**: Sortable, filterable table with search
- **Dashboard**: Metrics, charts, and recent activity

### Data Management
- **Export**: Click the menu (⋮) → Export JSON
- **Import**: Click the menu (⋮) → Import JSON → Select file
- **Clear All**: Click the menu (⋮) → Clear All Data

## Tech Stack

- Pure HTML/CSS/JavaScript (no frameworks)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- LocalStorage for persistence
- No build step required

## Pipeline Stages

| Stage | Description |
|-------|-------------|
| Lead | Initial inquiry or prospect |
| Qualified | Vetted and qualified opportunity |
| Proposal Sent | Proposal delivered, awaiting response |
| Negotiation | Terms being negotiated |
| Closed Won | Deal successfully closed |
| Closed Lost | Deal lost or abandoned |

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13.1+
- Edge 80+

## Data Storage

All data is stored in the browser's LocalStorage. To backup:
1. Use the Export feature to download a JSON file
2. Store the file securely
3. Use Import to restore when needed

## Customization

The app is contained entirely in `index.html`. To customize:

- **Colors**: Edit the Tailwind classes
- **Stages**: Modify the `stages` array in the JavaScript
- **Fields**: Add/modify form inputs and the deal object structure

## License

MIT License - feel free to use for personal or commercial projects.

---

Built with ❤️ for VALO Studios