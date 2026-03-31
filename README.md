# Simple OpenCV Webcam Project

A beginner-friendly OpenCV project in Python that opens your webcam and lets you switch between:

- **Normal color view**
- **Grayscale view**
- **Edge detection view (Canny)**

It also supports saving frames directly from the live stream.

---

## 1) Project Goals

This project helps you learn the OpenCV basics:

- Capture video from webcam
- Process frames in real time
- Display processed frames in a window
- Handle keyboard controls for interactive behavior
- Save images from a running stream

---

## 2) Folder Structure

```text
cv project 2/
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 3) Requirements

- Python **3.9+** (recommended)
- A working webcam
- Windows/macOS/Linux

---

## 4) Setup Instructions

### Step A: Create and activate a virtual environment

On Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step B: Install dependencies

```bash
pip install -r requirements.txt
```

---

## 5) Run the Project

Basic run:

```bash
python main.py
```

Run with a different camera index:

```bash
python main.py --camera-index 1
```

Start in edge mode:

```bash
python main.py --mode edges
```

---

## 6) Keyboard Controls

When the OpenCV window is active:

- `n` -> switch to normal mode
- `g` -> switch to grayscale mode
- `e` -> switch to edge detection mode
- `s` -> save current frame as `capture_XXX.png`
- `q` -> quit

---

## 7) How It Works (Concept)

1. `cv2.VideoCapture(camera_index)` opens webcam access.
2. Program loops through frames using `cap.read()`.
3. Depending on mode:
   - `normal`: raw BGR frame
   - `gray`: `cv2.cvtColor(..., cv2.COLOR_BGR2GRAY)`
   - `edges`: Canny on grayscale frame
4. A small HUD text bar is drawn on the frame.
5. `cv2.imshow(...)` shows the processed frame.
6. `cv2.waitKey(1)` reads keyboard input.
7. On exit, camera and windows are released cleanly.

---

## 8) Troubleshooting

### Webcam does not open

- Try another index:
  - `python main.py --camera-index 1`
  - `python main.py --camera-index 2`
- Close apps using your camera (Zoom, Teams, browser tabs).
- Check OS camera permissions for Python/Terminal.

### Window opens but closes quickly

- Make sure you are running directly in terminal (not from an environment that exits instantly).
- Look for error messages in console output.

### `ModuleNotFoundError: No module named 'cv2'`

- Ensure virtual environment is active.
- Reinstall dependency:
  - `pip install -r requirements.txt`

### Black screen / frozen frame

- Confirm webcam works in other apps.
- Try a lower-load environment (close heavy apps).

---

## 9) Learning Extensions (Next Steps)

After this starter project, you can extend it with:

- Face detection using Haar cascades
- Object detection with YOLO models
- Color tracking (HSV mask)
- Real-time FPS counter
- Video recording to `.mp4`
- GUI controls for threshold tuning

---

## 10) Quick Demo Commands

```bash
python main.py
python main.py --mode gray
python main.py --mode edges --camera-index 0
```

---

## 11) License

Use this project freely for learning and portfolio practice.
# Simple CV Project

A clean and beginner-friendly CV/Resume website built using **HTML**, **CSS**, and **JavaScript**.

This project is ideal if you want:
- a quick personal CV site,
- a printable resume layout,
- an easy template to customize for internships, jobs, or freelancing.

---

## Preview

The page includes:
- Hero section with name, role, and contact links
- Profile summary
- Skills chips/tags
- Experience section
- Projects section
- Education section
- Certifications
- `Download as PDF` button (opens browser print dialog)

---

## Project Structure

```text
cv project 2/
  index.html      # Main CV page content
  styles.css      # Styling, layout, responsive + print styles
  script.js       # Small JS for print/download button
  README.md       # Documentation
```

---

## How to Run

No installation is required.

### Option 1: Open directly in browser
1. Go to project folder.
2. Double-click `index.html`.
3. It will open in your default browser.

### Option 2: Use VS Code / Cursor Live Server (optional)
1. Open the folder in editor.
2. Right-click `index.html`.
3. Choose **Open with Live Server** (if extension installed).

---

## Customize Your CV

You can update the project quickly by editing `index.html`.

### 1) Personal Info
In the hero section, change:
- name
- role/title
- email
- phone
- LinkedIn and GitHub links

### 2) Profile
Update the paragraph under **Profile** with your own 2-4 line introduction.

### 3) Skills
Add or remove `<li>` tags inside:

```html
<ul class="tags">
  <li>HTML5</li>
  <li>CSS3</li>
  <li>JavaScript (ES6+)</li>
</ul>
```

### 4) Experience and Projects
Duplicate existing `<article class="item">...</article>` blocks and replace text with your own content.

### 5) Education and Certifications
Replace with your degree, institute, and certificate names.

---

## Styling Guide

Main colors are controlled by CSS variables in `styles.css`:

```css
:root {
  --bg: #f5f7fb;
  --surface: #ffffff;
  --text: #1e293b;
  --primary: #2563eb;
}
```

To quickly change theme:
1. Open `styles.css`.
2. Edit variable values in `:root`.
3. Save and refresh browser.

---

## Generate PDF Resume

Click the **Download as PDF** button.

What happens:
- JavaScript calls `window.print()`
- Browser opens print dialog
- You can select **Save as PDF**

Tip:
- Use A4 size in print settings
- Keep margins set to default or narrow

---

## Responsive and Print Support

The project includes:
- responsive layout for smaller screens,
- print optimization rules:
  - hides the print button,
  - removes unnecessary backgrounds/borders,
  - keeps CV content neat for PDF export.

---

## Deployment (Free Options)

You can host this static project on:
- **GitHub Pages**
- **Netlify**
- **Vercel**

### GitHub Pages (quick steps)
1. Push project to a GitHub repository.
2. Go to repository **Settings > Pages**.
3. Under source, choose branch (`main`) and root folder (`/`).
4. Save and wait for deployment.
5. Visit your public CV URL.

---

## Suggested Improvements

If you want to extend this project later:
- add profile image,
- add dark mode toggle,
- add downloadable `.pdf` file link,
- include achievements and languages section,
- add favicon and SEO meta tags,
- add contact form using a backend service.

---

## License

This project is free to use for personal and educational purposes.
