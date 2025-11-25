# FitCRM — Client Management System

**Course:** CSCE 4502 – Design of Web‑Based Systems (Fall 2025)  
**Assignment:** Assignment #2  
**Project Type:** Frontend-only (HTML, CSS, JavaScript)  
**Target Users:** Fitness instructors, personal trainers, small gyms  
**Purpose:** Manage basic client information and track fitness goals.

---

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox/Grid, responsive design
- **JavaScript (ES6+)** - Client-side functionality
- **localStorage** - Data persistence
- **Wger API** - Exercise recommendations

---

## Folder Structure
```
fitcrm_final_release/
├── index.html          # New Client Form (Page 1)
├── clients.html        # Client List View (Page 2)
├── client.html         # Client Detail View (Page 3)
├── css/
│   └── styles.css      # Styling
├── js/
│   └── main.js         # Main JavaScript functionality
└── README.md
```

---

## Features Implemented

### Page 1: New Client Form
- **Add Client** - Save client information to localStorage
- **Form Validation** - Email format, required fields validation
- **Data Persistence** - All data saved to browser localStorage
- **Auto-redirect** - Redirects to client list after successful submission

### Page 2: Client List View
- **Dynamic Client List** - Loads clients from localStorage
- **Search Functionality** - Search clients by name in real-time
- **Edit Client** - Update client details with form repopulation
- **Delete Client** - Remove client with confirmation prompt
- **View Client** - Click on client name to view details (navigates to Page 3)
- **Responsive Table** - Works on desktop and mobile devices

### Page 3: Client Detail View
- **Client Information Display** - Name, Email, Phone, Fitness Goal, Membership Start Date
- **Training History** - Display training session history (expandable for future use)
- **Exercise Recommendations** - Fetches 5 exercises from Wger API for next session
- **Error Handling** - Handles missing clients and API failures gracefully

### Non-Functional Requirements
- **Data Persistence** - localStorage implementation with data persistence across refreshes
- **Responsive Design** - Works on desktop and mobile using CSS Flexbox/Grid
- **Form Validation** - Email format validation, required field checks
- **Clean Codebase** - Well-organized, commented code

---

## Run Locally

1. Clone or download this repository
2. Open `index.html` in any modern web browser
3. No build process or server required - works directly from file system

**Note:** For best results, use a local web server (e.g., Python's `python -m http.server` or VS Code Live Server) to avoid CORS issues with the Wger API.

---

## Deploy to GitHub Pages
1. Create a **public repository** (e.g., `fitcrm`).  
2. Upload the entire folder or push via Git:
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "FitCRM: initial release"
   git remote add origin https://github.com/<USERNAME>/fitcrm.git
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Source:**  
   - Branch: `main`  
   - Folder: `/ (root)`  
4. Wait 1–2 minutes for the site to publish.

## API Integration

The app integrates with the **Wger Workout Manager API** to fetch exercise recommendations:
- **Endpoint:** `https://wger.de/api/v2/exercise/`
- **Usage:** Fetches 5 exercises for the next training session
- **Fallback:** If API fails, displays default exercise list

## Data Storage

All client data is stored in browser **localStorage**:
- **Storage Key:** `fitcrm_clients`
- **Data Format:** JSON array of client objects
- **Persistence:** Data persists across browser sessions and page refreshes

## Sample Data

The app initializes with 11 sample clients on first load. You can:
- Add new clients via the New Client form
- Edit existing clients
- Delete clients (with confirmation)
- Search through all clients

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Deployment

### GitHub Pages
1. Create a **public repository** (e.g., `fitcrm`)
2. Upload the entire folder or push via Git:
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "FitCRM: Assignment 2"
   git remote add origin https://github.com/faressmahmoud/FitCRM_V2
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Source:**
   - Branch: `main`
   - Folder: `/ (root)`
4. Wait 1–2 minutes for the site to publish

### Netlify
1. Drag and drop the project folder to Netlify
2. Or connect your GitHub repository for automatic deployments

---

## Deployment Links

- **GitHub Repo:** [https://github.com/faressmahmoud/FitCRM_V2]
- **Live App:** [https://faressmahmoud.github.io/FitCRM_V2/]

---

2025 FitCRM — Assignment 2 Implementation
