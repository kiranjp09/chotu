# FlowBoard — Project Management System

A responsive project-management dashboard built with **HTML5, CSS3 and vanilla JavaScript**. No React, build tools, backend, or package installation is required.

## Features

- Overview dashboard with task statistics and completion chart
- Project creation, descriptions, colour labels, and deletion
- Task creation, editing, and deletion
- Kanban board with To do, In progress, and Completed columns
- Drag-and-drop task status updates
- Search tasks by title or description
- Filter by project and priority
- Priority labels and due dates
- Responsive desktop, tablet, and mobile layouts
- Browser LocalStorage persistence

## Run on Windows 10/11

### Option 1 — Open directly
1. Extract `FlowBoard-Project.zip`.
2. Open the extracted `project-management-system` folder.
3. Double-click `index.html`.
4. The app opens in your default browser.

### Option 2 — Run using localhost (recommended)
1. Install Python if it is not already installed.
2. Open the project folder in File Explorer.
3. Click the address bar, type `cmd`, and press Enter.
4. Run:

   ```bash
   python -m http.server 8000 --bind 127.0.0.1
   ```

5. Open this URL in Chrome or Edge:

   `http://127.0.0.1:8000`

6. Keep the terminal open while using the website. Press `Ctrl + C` to stop the server.

## How to use

1. Select **Projects** in the sidebar and create a project.
2. Click **New task** to add a task and choose its project, priority, status, and due date.
3. Open **My board** to see tasks in Kanban columns.
4. Drag a task card to another column to change its status.
5. Use the search box and filters to find tasks.
6. Edit or delete a task using the actions on its card.

## Data storage and reset

The app saves projects and tasks in your browser's LocalStorage. Data remains in that browser on that device after refresh. It is not synced between devices and there is no multi-user login or cloud database.

To reset the app, open browser developer tools → **Application** (Chrome/Edge) → **Local Storage** → `http://127.0.0.1:8000`, then delete the `flowboard_data_v1` key and refresh. You can also clear this site's browser data.

## Project structure

```text
project-management-system/
├── index.html
├── style.css
├── app.js
└── README.md
```

## Technologies

- HTML5 — semantic page structure and forms
- CSS3 — responsive layout, cards, dashboard, and Kanban styling
- JavaScript ES6+ — CRUD operations, rendering, filtering, drag-and-drop, and LocalStorage
- Google Fonts — DM Sans and Manrope (requires internet for font loading; system fonts are used as fallback)
