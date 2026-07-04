# 🧹 Clear Clutter

A simple Node.js script that automatically organizes files in a directory by moving them into folders based on their file extensions.

For example, all `.jpg` files are moved into a `jpg` folder, `.pdf` files into a `pdf` folder, `.mp4` files into an `mp4` folder, and so on.

## ✨ Features

* Automatically scans a directory.
* Groups files by their extension.
* Creates extension-based folders if they don't already exist.
* Moves files into their corresponding folders.
* Ignores JavaScript (`.js`) and JSON (`.json`) files.
* Uses asynchronous file operations for better performance.

## 📂 Folder Structure

### Before

```text
clear-clutter/
│
├── image.jpg
├── notes.pdf
├── movie.mp4
├── song.mp3
├── data.json
├── index.js
└── archive.zip
```

### After

```text
clear-clutter/
│
├── jpg/
│   └── image.jpg
│
├── pdf/
│   └── notes.pdf
│
├── mp4/
│   └── movie.mp4
│
├── mp3/
│   └── song.mp3
│
├── zip/
│   └── archive.zip
│
├── data.json
└── index.js
```

## 🚀 Getting Started

### Prerequisites

* Node.js v18 or later

### Installation

1. Clone the repository.

```bash
git clone https://github.com/your-username/clear-clutter.git
```

2. Navigate to the project directory.

```bash
cd clear-clutter
```

3. Open the script and update the `basepath` variable to the folder you want to organize.

```javascript
const basepath = "C:\\Path\\To\\Your\\Folder"
```

4. Run the script.

```bash
node index.js
```

> Replace `index.js` with your actual filename if it is different.

## ⚙️ How It Works

1. Reads all files in the target directory.
2. Extracts each file's extension.
3. Skips `.js` and `.json` files.
4. Creates a folder named after the extension if it doesn't already exist.
5. Moves the file into that folder.

## 🛠 Technologies Used

* Node.js
* `fs/promises`
* `fs`
* `path`

## ⚠️ Notes

* Only files with an extension are organized.
* Existing folders with the same extension are reused.
* JavaScript and JSON files are intentionally ignored to avoid moving project files.

## 📈 Future Improvements

* Command-line arguments for selecting the target directory.
* Recursive organization of subfolders.
* Custom folder names (e.g., Images, Documents, Videos).
* Undo feature.
* File type mapping instead of extension-based folders.
* Colored terminal output and logging.

## 📄 License

This project is open source and available under the MIT License.
