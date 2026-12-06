<div align="center">

# 🧪 WebR Studio — Data Visualizing in R
### *Zero-Backend, Browser-Native R IDE & `ggplot2` Visualization Studio Powered by WebAssembly*

**A lightweight, interactive R statistical computing and data visualization studio running 100% client-side in your browser via WebR (WebAssembly R). Write and execute R scripts with CodeMirror, load custom CSV datasets into the virtual filesystem, render publication-ready `ggplot2` charts onto an HTML5 canvas, resize panels freely, and export plots as PNGs—with zero server setup.**

---

[![Runtime](https://img.shields.io/badge/Runtime-WebR%20(WebAssembly%20R)-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://docs.r-wasm.org/webr/latest/)
[![Visualization](https://img.shields.io/badge/Graphics-ggplot2%20%7C%20scales-5B9CF6?style=for-the-badge&logo=r&logoColor=white)](https://ggplot2.tidyverse.org/)
[![Data Wrangling](https://img.shields.io/badge/Data-dplyr%20%7C%20tidyr-10B981?style=for-the-badge)](https://dplyr.tidyverse.org/)
[![Editor](https://img.shields.io/badge/Editor-CodeMirror%205%20(Dracula)-282A36?style=for-the-badge)](https://codemirror.net/5/)
[![Isolation](https://img.shields.io/badge/COOP%2FCOEP-coi--serviceworker%20v0.1.7-8B5CF6?style=for-the-badge)](coi-serviceworker.js)
[![Deployment](https://img.shields.io/badge/Deployed-GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://meer-md-shoaib.github.io/Data-visualizing-in-R/)

<br/>

<!-- Quick Action Buttons -->
<p align="center">
  <a href="https://meer-md-shoaib.github.io/Data-visualizing-in-R/">
    <img src="https://img.shields.io/badge/🚀_Launch_WebR_Studio-Live_Site-4384E3?style=for-the-badge&labelColor=12141A" alt="Launch WebR Studio" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/meer-md-shoaib/Data-visualizing-in-R/actions">
    <img src="https://img.shields.io/badge/⚙️_CI%2FCD-GitHub_Pages-10B981?style=for-the-badge&labelColor=0F291E" alt="GitHub Actions" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/meer-md-shoaib/Data-visualizing-in-R/stargazers">
    <img src="https://img.shields.io/badge/⭐_Star_Repository-GitHub-F59E0B?style=for-the-badge&labelColor=1E1B18" alt="Star Repository" />
  </a>
</p>

</div>

---

## 📌 Table of Contents

- [💡 Overview & Why Browser-Native R?](#-overview--why-browser-native-r)
- [🎯 The Studio Experience](#-the-studio-experience)
- [✨ Key Features & Capabilities](#-key-features--capabilities)
- [🏗️ System Architecture & Execution Pipeline](#️-system-architecture--execution-pipeline)
- [🔄 Interactive Execution Workflow](#-interactive-execution-workflow)
- [📊 Built-In Templates & CSV Data Pipeline](#-built-in-templates--csv-data-pipeline)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Project Directory Structure](#-project-directory-structure)
- [🚀 Run Locally & GitHub Pages Deployment](#-run-locally--github-pages-deployment)

---

## 💡 Overview & Why Browser-Native R?

Traditional R data visualization workflows require installing R, RStudio, system graphics libraries, and package toolchains locally—creating friction for quick exploration, sharing reproducible demos, and classroom or browser-only environments:

- **Zero Installation Friction:** Boot a real R environment directly in the browser with `ggplot2`, `dplyr`, `tidyr`, and `scales` preloaded as WebAssembly binaries.
- **No Backend Compute Costs:** Every R statement, dataframe transformation, and plot render executes inside the user's browser tab via Web Workers and WebAssembly.
- **Static Hosting Ready:** Ships as plain static files powered by [`coi-serviceworker.js`](coi-serviceworker.js) to enable `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers on static hosts like GitHub Pages.

> [!TIP]
> **Keyboard-First Execution:** Press `Ctrl+Enter` (Windows/Linux) or `Cmd+Enter` (macOS) right inside the CodeMirror editor to run your R script immediately.

---

## 🎯 The Studio Experience

**WebR Studio** pairs a dark, distraction-free IDE workspace (`#12141A`) with draggable splitters and a crisp white plot card so your `ggplot2` visualizations stand out clearly and export cleanly as PNGs.

> *"Write R in the browser. Visualize instantly. Export anywhere."*

---

## ✨ Key Features & Capabilities

<table>
  <tr>
    <td width="50%">
      <h3>📊 Native WebAssembly `ggplot2` Rendering</h3>
      <ul>
        <li><b>Preloaded Tidyverse Core:</b> Automatically installs and loads <code>ggplot2</code>, <code>dplyr</code>, <code>tidyr</code>, and <code>scales</code> at startup.</li>
        <li><b>OffscreenCanvas Graphics Pipeline:</b> Captures plots directly as high-resolution <code>ImageBitmap</code> frames via <code>shelter.captureR()</code>.</li>
        <li><b>Crisp White PNG Export:</b> Composites plots over a solid <code>#ffffff</code> canvas before exporting <code>plot.png</code> via one-click download.</li>
        <li><b>Fallback Stream Support:</b> Handles <code>webr::canvas</code> stream events when <code>OffscreenCanvas</code> capture is disabled.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🧠 Ergonomic Dark R Editor &amp; Console</h3>
      <ul>
        <li><b>CodeMirror 5 Integration:</b> Syntax-highlighted R editing with the <b>Dracula</b> theme, line numbers, and 2-space indentation.</li>
        <li><b>Readable R Conditions:</b> Formats <code>stdout</code>, <code>stderr</code>, and R condition objects (<code>message</code> &amp; <code>warning</code>) cleanly in the console.</li>
        <li><b>Re-Entrancy Guard:</b> Prevents overlapping R evaluations when triggering runs rapidly via button or keyboard shortcut.</li>
        <li><b>Memory-Safe Shelters:</b> Purges WebR shelters in <code>try ... finally</code> blocks and frees consumed <code>ImageBitmap</code> objects.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📁 Client-Side CSV Upload &amp; Preview</h3>
      <ul>
        <li><b>Virtual Filesystem Mount:</b> Writes uploaded <code>.csv</code> files straight into WebR's Emscripten FS at <code>/tmp/upload.csv</code>.</li>
        <li><b>Instant DataFrame Binding:</b> Automatically parses the file into <code>df &lt;- read.csv('/tmp/upload.csv')</code> in <code>globalEnv</code>.</li>
        <li><b>Live Data Preview:</b> Displays <code>head(df)</code> output in both the Console and the collapsible Plot &amp; Data preview strip.</li>
        <li><b>100% Private:</b> Uploaded datasets never leave your browser tab.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>📐 Movable Margins &amp; Responsive Layout</h3>
      <ul>
        <li><b>Horizontal &amp; Vertical Splitters:</b> Drag the divider between the Editor and Output panes, or between Console and Plot panes.</li>
        <li><b>Smart Minimum Bounds:</b> Clamps panel sizes cleanly so neither editor nor plot collapses unexpectedly.</li>
        <li><b>Live Editor Reflow:</b> Syncs <code>editor.refresh()</code> during drags so CodeMirror gutters and scrollbars stay crisp.</li>
        <li><b>Double-Click Reset:</b> Double-click any splitter handle to snap back to the default <code>56%</code> / <code>42%</code> layout.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🏗️ System Architecture & Execution Pipeline

WebR Studio runs completely inside the browser, coordinating Service Worker isolation headers, CodeMirror input, WebR Worker execution, and HTML5 `<canvas>` rendering:

```text
+-----------------------------------------------------------------------+
|                       WebR Studio (index.html)                        |
|   CodeMirror 5 (R / Dracula)  |  Console Output  |  Plot Canvas Card  |
+---------------+---------------+---------+--------+---------+----------+
                |                         ^                  ^
      Ctrl/Cmd+Enter                      |                  |
        or Run Btn               stdout / stderr /      ImageBitmap
                |                message / warning     (800 x 500 px)
                v                         |                  |
+-----------------------------------------+------------------+----------+
|                    WebR Shelter & Capture Engine                      |
|  - shelter.captureR(code, { withAutoprint, captureGraphics, env })    |
|  - webR.FS.writeFile('/tmp/upload.csv', bytes) -> df <- read.csv(...) |
+-----------------------------------------+-----------------------------+
                                          |
                              COOP / COEP Isolation
                           (SharedArrayBuffer Support)
                                          |
+-----------------------------------------v-----------------------------+
|                   coi-serviceworker.js (v0.1.7)                       |
|  - Injects Cross-Origin-Opener-Policy: same-origin                    |
|  - Injects Cross-Origin-Embedder-Policy: require-corp                 |
+-----------------------------------------------------------------------+
```

### 🧬 Execution Lifecycle Flow (Mermaid Sequence)

```mermaid
sequenceDiagram
    autonumber
    actor User as Data Analyst (Browser)
    participant SW as coi-serviceworker.js
    participant UI as WebR Studio UI (index.html)
    participant WebR as WebR WASM Worker

    Note over User,SW: Page Boot & Cross-Origin Isolation
    User->>UI: Open Studio (HTTP/HTTPS)
    UI->>SW: Register COOP/COEP Service Worker
    SW-->>UI: Cross-Origin Isolated Context Ready
    UI->>WebR: new WebR() -> installPackages([ggplot2, dplyr, tidyr, scales])
    WebR-->>UI: R Ready (options(device = webr::canvas))

    rect rgb(20, 30, 50)
        Note over User,WebR: Optional: Upload Custom CSV
        User->>UI: Click [Upload CSV] & select file.csv
        UI->>WebR: webR.FS.writeFile('/tmp/upload.csv', bytes)
        UI->>WebR: captureR("df <- read.csv('/tmp/upload.csv'); print(head(df))")
        WebR-->>UI: Render head(df) in Console & #dataOut
    end

    rect rgb(18, 42, 34)
        Note over User,WebR: Run R Script & Render Visualization
        User->>UI: Select template or write R code -> Press Run
        UI->>WebR: shelter.captureR(code, { captureGraphics: { width: 800, height: 500 } })
        WebR-->>UI: { output: [...], images: [ImageBitmap] }
        UI->>UI: Log stdout/stderr/conditions & draw ImageBitmap onto #plotCanvas
        User->>UI: Click [Download PNG] -> Save plot.png
    end
```

---

## 🔄 Interactive Execution Workflow

| Step | Stage | Component | What Happens |
|:---:|---|---|---|
| **1** | **COI Boot** | `coi-serviceworker.js` | Enables `Cross-Origin-Opener-Policy` & `Cross-Origin-Embedder-Policy` for fast WebR threading. |
| **2** | **WASM Init** | `boot()` | Initializes WebR, installs `ggplot2`, `dplyr`, `tidyr`, and `scales`, and shows live progress in `#progressCard`. |
| **3** | **Code / Data** | CodeMirror & `#csvInput` | Write custom R scripts, load a starter `ggplot2` template, or upload a `.csv` into `/tmp/upload.csv` (`df`). |
| **4** | **Capture & Plot** | `runCode()` | Runs R in `globalEnv` via `Shelter.captureR()`, prints console output, and draws the returned `ImageBitmap` on `#plotCanvas`. |
| **5** | **Resize & Export** | `setupResizer()` & `#downloadPng` | Drag splitters to inspect large console logs or charts, and download the rendered plot as `plot.png`. |

---

## 📊 Built-In Templates & CSV Data Pipeline

WebR Studio includes three ready-to-run `ggplot2` templates in the **Insert template…** dropdown using the built-in `mtcars` dataset:

1. **Scatter + Trendline (`scatter`):** `geom_point()` + `geom_smooth(method = "lm")` plotting `mpg` vs `wt`.
2. **Grouped Bar Chart (`bar`):** `dplyr` pipeline (`mutate` with `factor()`) + dodged `geom_bar()` with `scale_fill_brewer(palette = "Set2")`.
3. **Histogram (`hist`):** `geom_histogram(binwidth = 2)` visualizing `mpg` distribution.

When uploading a CSV via **Upload CSV**, the dataset is immediately available in R as `df`, so you can immediately run custom plots like:

```r
ggplot(df, aes(x = names(df)[1])) +
  geom_bar(fill = "#5b9cf6") +
  theme_minimal()
```

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **R WebAssembly Engine** | [WebR (`latest`)](https://webr.r-wasm.org/latest/webr.mjs) | Client-side R runtime, Emscripten VFS, `Shelter.captureR()`, and `OffscreenCanvas` graphics |
| **R Packages** | `ggplot2`, `dplyr`, `tidyr`, `scales` | Grammar of graphics plotting, data manipulation, tidying, and axis formatting |
| **Code Editor** | [CodeMirror 5.65.16](https://cdnjs.com/ajax/libs/codemirror/5.65.16/codemirror.min.js) | R syntax highlighting (`mode/r`), `dracula` theme, and `Ctrl/Cmd+Enter` keybindings |
| **Cross-Origin Isolation** | [`coi-serviceworker.js` v0.1.7](coi-serviceworker.js) | COOP/COEP header injection for `SharedArrayBuffer` on static hosts |
| **UI & Styling** | Vanilla HTML5 / CSS3 / ES Modules | Zero-build single-file app with resizable split panes and canvas PNG export |
| **CI/CD Hosting** | [GitHub Actions & Pages](.github/workflows/deploy.yml) | Automated static deployment on every push to `main` |

---

## 📂 Project Directory Structure

```text
Data-visualizing-in-R/
├── index.html                  # Complete WebR Studio UI, styles, R runner, canvas renderer & resizers
├── coi-serviceworker.js        # COOP/COEP service worker (v0.1.7) for static cross-origin isolation
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions workflow deploying to GitHub Pages
└── README.md                   # Project documentation
```

---

## 🚀 Run Locally & GitHub Pages Deployment

> [!NOTE]
> Because WebR Studio uses ES modules and `coi-serviceworker.js` (which requires a secure context), serve the folder over HTTP (`localhost`) rather than opening `index.html` directly via `file://`.

### 1. Run Locally (Python)

```bash
git clone https://github.com/meer-md-shoaib/Data-visualizing-in-R.git
cd Data-visualizing-in-R
python -m http.server 8765 --bind 127.0.0.1
```

Open **[http://127.0.0.1:8765](http://127.0.0.1:8765)** in your browser, wait for WebR to finish installing the WASM packages, pick a template or write R code, and click **Run** (or press `Ctrl+Enter` / `Cmd+Enter`).

### 2. Automatic GitHub Pages Deployment

Every push to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which uploads the static site artifact and publishes it directly to:

**[https://meer-md-shoaib.github.io/Data-visualizing-in-R/](https://meer-md-shoaib.github.io/Data-visualizing-in-R/)**

---

<div align="center">

**🧪 WebR Studio — Write R in the browser. Visualize instantly. Export anywhere.**

Built by **[meer-md-shoaib](https://github.com/meer-md-shoaib)**

</div>
