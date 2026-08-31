# idea-journal
Jurnal ide sederhana dan elegan untuk mencatat, mengelola, mencari, dan melacak ide proyek Game, Website, dan berbagai proyek lainnya.

# 縁 Idea Journal

> **A simple, elegant, and privacy-friendly journal for capturing and managing project ideas.**

**縁 Idea Journal** is a lightweight single-file web application designed to help you collect, organize, search, track, and manage ideas for **games, websites, and other projects**.

The application runs directly in your browser and stores your data locally using **LocalStorage**, so there is no backend or database required.

---

## ✨ Features

### 📝 Idea Management

* ➕ Add new ideas
* ✏️ Edit existing ideas
* 🗑️ Delete ideas
* ✅ Mark ideas as completed
* 🏷️ Add multiple tags
* 📂 Categorize ideas:

  * Game
  * Website
  * Other
* 📅 Automatically record creation dates

### 🔎 Search & Organization

* 🔍 Search ideas by title or description
* 🎮 Filter by project type
* 📌 Filter by completion status
* 🏷️ Filter by tag
* ↕️ Sort ideas by:

  * Newest
  * Oldest
  * Title A-Z
  * Title Z-A
  * Status
* 📄 Pagination for large collections

### 📊 Progress Overview

The dashboard displays:

* Total ideas
* Completed ideas
* Uncompleted ideas
* Overall completion percentage

### 💾 Data Management

* 💾 Automatic LocalStorage saving
* ⬇️ Backup ideas as JSON
* ⬆️ Restore ideas from JSON backup
* 🗑️ Reset all data
* 📊 Export ideas to Excel

### 🖨️ Printing & PDF

The application includes a print-friendly layout that allows your idea collection to be printed or saved as a PDF using the browser's built-in print dialog.

### 🌙 Theme

* ☀️ Light mode
* 🌙 Dark mode
* Theme preference is saved locally

### 🌸 Interactive UI

Completing an idea triggers a small visual celebration with:

* Japanese-style **hanko completion stamp**
* Sakura petal animation
* Toast notification

The interface uses Japanese-inspired typography and visual elements.

---

## 🛠️ Technologies

Built with:

* HTML5
* CSS3
* Vanilla JavaScript
* LocalStorage API
* File API
* Blob API
* Browser Print API
* [SheetJS](https://sheetjs.com/) for Excel export

No framework is required.

No build process is required.

No server is required.

---

## 🚀 Getting Started

### Option 1: Open directly

Download or clone the repository and open:

```text
idea-journal.html
```

in your web browser.

### Option 2: Clone with Git

```bash
git clone https://github.com/YOUR_USERNAME/idea-journal.git
cd idea-journal
```

Then open `idea-journal.html` in your browser.

---

## 📁 Project Structure

```text
idea-journal/
│
├── idea-journal.html
└── README.md
```

The application is intentionally contained inside a single HTML file.

HTML, CSS, and JavaScript are all included in:

```text
idea-journal.html
```

---

## 🔐 Privacy

Your ideas are stored locally in your browser using **LocalStorage**.

There is no application backend and no account system.

This means your idea data remains on the browser/device where you use the application.

### Important

Clearing the browser's site data can remove your saved ideas.

For additional protection, use the built-in **Backup** feature regularly and keep the generated JSON file somewhere safe.

---

## 📦 Backup & Restore

### Backup

Click:

```text
Backup
```

The application generates a JSON file containing your ideas and settings.

Example:

```text
backup-idea-journal-2026-08-31.json
```

### Restore

Click:

```text
Restore
```

and select a previously generated JSON backup.

> Restoring a backup replaces the current idea collection.

---

## 📊 Excel Export

The **Export Excel** feature converts your current filtered idea collection into an `.xlsx` file.

The exported spreadsheet contains:

| Field       | Description             |
| ----------- | ----------------------- |
| Judul       | Idea title              |
| Tipe        | Game, Website, or Other |
| Status      | Completed or incomplete |
| Tag         | Idea tags               |
| Deskripsi   | Idea description        |
| Dibuat Pada | Creation date           |

---

## 🖨️ Export to PDF

Use:

```text
Cetak PDF
```

The browser's print dialog can then be used to:

1. Select **Save as PDF**
2. Choose the destination
3. Save your idea journal

The print layout automatically generates a table containing the currently filtered ideas.

---

## 🎯 Example Use Cases

Idea Journal can be used for:

* 🎮 Game concepts
* 🌐 Website ideas
* 💻 Software projects
* 📱 App ideas
* 🎨 Creative projects
* 💡 Business ideas
* 📚 Research ideas
* 🧪 Experiment concepts
* 📝 General brainstorming

---

## 🧩 Design Philosophy

The project follows a simple philosophy:

> **Capture the idea first. Organize it later. Execute the ones worth pursuing.**

Instead of maintaining ideas in scattered notes, documents, or chat messages, Idea Journal provides a small dedicated workspace for keeping them in one place.

---

## ⚡ Why Single File?

This project intentionally uses a single HTML file.

Advantages:

* No npm installation
* No framework
* No build system
* No backend
* Easy to copy
* Easy to modify
* Easy to deploy
* Can run offline for most features
* Beginner-friendly source code

Simply open the HTML file and start using it.

---

## 🌐 Browser Compatibility

The application is designed for modern browsers that support:

* LocalStorage
* ES6 JavaScript
* CSS Grid
* CSS Variables
* File API
* Blob API
* Browser Print API

Recommended browsers:

* Chrome
* Chromium
* Firefox
* Edge
* Safari

---

## 📌 Current Limitations

* Data is stored only in the browser's LocalStorage.
* There is no cloud synchronization.
* There is no user authentication.
* Excel export requires the SheetJS library loaded from CDN.
* Clearing browser/site data can remove locally stored ideas.

---

## 🔮 Possible Future Improvements

Potential features for future versions:

* ☁️ Cloud synchronization
* 🔐 Optional encrypted storage
* 📱 PWA support
* 📲 Installable mobile version
* 📎 Image/file attachments
* ⭐ Idea priority
* 📌 Favorite ideas
* 📅 Deadline management
* 🗂️ Projects and folders
* 📈 Advanced statistics
* 🧠 Idea scoring system
* 🔗 Related ideas
* 📝 Markdown notes
* 🌐 Offline-first improvements
* 🔄 Import/export additional formats

---

## 📄 License

Choose a license that matches how you want others to use the project.

For example:

```text
MIT License
```

---

## ⭐ Contributing

Suggestions, improvements, bug reports, and pull requests are welcome.

If you find the project useful, consider giving the repository a ⭐.

---

## 🌸 Project Name

**縁 (En)** represents connection or relationship.

In this project, it represents the connection between:

```text
Idea → Organization → Execution
```

A small idea can become a project when it is captured, organized, and eventually executed.
