# JO Assembly IDE

A single-page HTML5 interactive workbench that accepts source code in multiple languages, detects the likely source language, renders a visual or structured preview, converts source into an Assembly-like representation, converts source into HEX, and converts HEX back into rendered output or original source.

This project is intentionally browser-first. It is designed as a portable front-end prototype that works without a backend.

---

# 1. Project Overview

## Purpose

JO Assembly IDE is a browser-based interactive environment for experimenting with code transformations.

The interface provides:

- **PANEL1** for entering source code
- **PANEL2** for viewing HEX output
- **modal popups** for rendered preview, Assembly-style output, and source recovery

The environment supports these source categories:

- HTML
- Markdown
- JavaScript
- Java
- Python

## Core idea

A user can:

1. enter source code in PANEL1
2. detect or select a language mode
3. render a visual or structured view
4. convert the source into Assembly-like pseudo output
5. convert the source into HEX in PANEL2
6. convert HEX back into:
   - rendered output
   - original source code

---

# 2. What This Tool Does

## Supported actions

### PANEL1
- **VIEW**  
  Renders the current source into a modal popup

- **ASM**  
  Converts the current source into Assembly-like pseudo instructions and displays it in a modal popup

- **HEX**  
  Converts the current source into hexadecimal representation and places it in PANEL2

- **CLEAR**  
  Clears source, HEX output, and temporary conversion state

- **SAMPLE**  
  Loads a sample snippet for the currently selected mode

### PANEL2
- **VIEW**  
  Converts HEX back to text, detects the language, and renders the result in a modal popup

- **SOURCE**  
  Converts HEX back to original text source and displays it in a modal popup

- **COPY HEX**  
  Copies the HEX content in PANEL2 to clipboard

### Footer / Navigation
- links to:
  - Workspace
  - Help
  - Contact
- footer branding link to:
  - `https://raiiarcomio.com`

### Contact
- opens a Bootstrap modal popup
- embeds:
  - `https://raiiarcomio.com/contact2`

---

# 3. What This Tool Does Not Do

This is important.

JO Assembly IDE does **not**:

- compile Java, Python, or JavaScript into real machine assembly
- execute Java or Python code in-browser
- act as a true compiler backend
- preserve binary-accurate compiled output
- validate syntax fully for all languages
- produce architecture-specific assembly like:
  - x86
  - x64
  - ARM
  - MIPS

Instead, the **ASM** feature produces an **Assembly-like educational representation** based on the detected source structure.

Example:

A JavaScript line like:

```javascript
console.log("Hello");
```

may become something like:

```asm
CALL JS_CONSOLE_LOG ; console.log("Hello");
```

This is interpretive, not compiler-generated.

---

# 4. File Structure

For the current version, you only need one file:

```text
index.html
```

All functionality is embedded in the page:

- HTML structure
- CSS styling
- JavaScript logic
- Bootstrap integration
- Tailwind usage
- FontAwesome icons
- Markdown rendering with `marked`

---

# 5. Dependencies

The page uses these CDN dependencies:

## Bootstrap 5
Used for:
- layout
- utility classes
- navbar
- modal popup system
- buttons

CDN:
```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

## Tailwind CSS
Used for:
- utility styling
- flexible layout helpers

CDN:
```html
<script src="https://cdn.tailwindcss.com"></script>
```

## FontAwesome
Used for:
- icons in buttons, headings, and navigation

CDN:
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>
```

## Marked
Used for:
- Markdown to HTML rendering

CDN:
```html
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
```

---

# 6. How to Run

## Option 1: Open directly in browser
Because this is a single HTML file, you can simply:

1. save the file as `index.html`
2. open it in your browser

## Option 2: Run from a local server
A local server is often better for iframe behavior and browser consistency.

### Python
```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

### Node simple server
If you already have a local static server:

```bash
npx serve .
```

---

# 7. Interface Layout

## Navbar
Contains:
- Workspace
- Help
- Contact

## Header
Contains:
- title
- summary
- handled types

## Main Workspace
Contains two horizontal panels:

### PANEL1
Source editor panel with:
- mode selector
- source textarea
- buttons:
  - VIEW
  - ASM
  - HEX
  - CLEAR
  - SAMPLE

### PANEL2
HEX output panel with:
- HEX textarea
- buttons:
  - VIEW
  - SOURCE
  - COPY HEX

## Help Section
Explains:
- detect
- view
- asm
- hex

## Footer
Contains:
- all navbar menu items
- contact trigger
- branding link

---

# 8. Language Detection

## Auto Detect Mode

When the mode selector is set to `Auto Detect`, JavaScript analyzes the source and attempts to infer the type.

## Detection heuristics

### HTML
Detected by patterns like:
- `<!doctype html>`
- `<html`
- `<head`
- `<body`
- closing tags like `</div>`

### Markdown
Detected by patterns like:
- `# Heading`
- `## Heading`
- bullet lists
- numbered lists
- fenced code blocks

### JavaScript
Detected by patterns like:
- `function`
- `const`
- `let`
- `var`
- `console.log`
- `document.`
- arrow functions `=>`

### Java
Detected by patterns like:
- `public class`
- `public static void main`
- `System.out.println`
- `import java.`

### Python
Detected by patterns like:
- `def `
- `print(`
- `if __name__ == "__main__"`
- `class `

### Plain Text
Anything not matched falls back to:
- `plain_text`

---

# 9. Rendering Behavior

## HTML
Source is returned directly into modal content.

This allows HTML to render visually.

## Markdown
Markdown is converted into HTML using `marked.parse()`.

## JavaScript
JavaScript is not executed.

Instead, it renders a structured developer view:
- number of functions detected
- number of `console.log` statements
- full source displayed in a code block

## Java
Java is not executed.

Instead, it renders a structural view:
- number of classes detected
- number of methods detected
- source preview

## Python
Python is not executed.

Instead, it renders a structural view:
- number of functions
- number of classes
- number of `print()` calls
- source preview

## Plain Text
Rendered as escaped text inside a `<pre><code>` block.

---

# 10. Assembly Conversion

## Purpose
The ASM button converts source code into a pseudo Assembly representation.

## How it works
The source is split into lines.

For each line, the converter attempts to create a simple instruction-like representation depending on the detected language.

## Examples

### HTML line
Input:
```html
<h1>Hello</h1>
```

Pseudo assembly:
```asm
LOAD HTML_NODE_1 ; <h1>Hello</h1>
```

### Markdown line
Input:
```md
# Title
```

Pseudo assembly:
```asm
PARSE_MD LINE_1 ; # Title
```

### JavaScript log
Input:
```javascript
console.log("Hello");
```

Pseudo assembly:
```asm
CALL JS_CONSOLE_LOG ; console.log("Hello");
```

### Java class
Input:
```java
public class Main {
```

Pseudo assembly:
```asm
DEFINE JAVA_CLASS_1 ; public class Main {
```

### Python function
Input:
```python
def greet():
```

Pseudo assembly:
```asm
DEFINE PY_FUNC_1 ; def greet():
```

## Important limitation
This is **not real assembly**.
It is a structured symbolic transformation meant for interaction and education.

---

# 11. HEX Conversion

## From source to HEX
When the user clicks **HEX** in PANEL1:

1. source text is encoded using `TextEncoder`
2. bytes are converted to hexadecimal
3. result is written into PANEL2

Example:
```text
Hi
```

May become:
```text
48 69
```

## From HEX back to text
When the user clicks:
- **VIEW** in PANEL2
- or **SOURCE** in PANEL2

the tool:

1. cleans the HEX string
2. validates that it contains an even number of hex digits
3. decodes it into bytes
4. reconstructs the original UTF-8 text with `TextDecoder`

---

# 12. Modal Popups

The page uses Bootstrap modals.

## Output modal
Used for:
- rendered preview from PANEL1 VIEW
- Assembly output from PANEL1 ASM
- rendered output from PANEL2 VIEW
- source recovery from PANEL2 SOURCE

## Contact modal
Used for:
- embedded contact page iframe

## Important implementation detail
The Bootstrap modal instance is initialized only after Bootstrap JS is available:

```javascript
document.addEventListener("DOMContentLoaded", () => {
  outputModalInstance = new bootstrap.Modal(document.getElementById("outputModal"));
});
```

This fixes the earlier issue where modal popups did not appear.

---

# 13. Button Behavior Reference

## PANEL1 buttons

### VIEW
Function:
```javascript
handleViewFromPanel1()
```

Does:
- reads source
- detects language
- renders HTML/Markdown/structured output
- opens modal

### ASM
Function:
```javascript
handleAsmFromPanel1()
```

Does:
- reads source
- detects language
- converts to Assembly-like output
- opens modal

### HEX
Function:
```javascript
handleHexFromPanel1()
```

Does:
- reads source
- detects language
- converts source to HEX
- writes HEX into PANEL2

### CLEAR
Function:
```javascript
clearAll()
```

Does:
- clears source editor
- clears HEX output
- resets labels and state

### SAMPLE
Function:
```javascript
loadSample()
```

Does:
- loads sample content according to selected mode

---

## PANEL2 buttons

### VIEW
Function:
```javascript
handleViewFromPanel2()
```

Does:
- reads HEX
- decodes back to source
- detects language
- renders source as preview in modal

### SOURCE
Function:
```javascript
handleSourceFromPanel2()
```

Does:
- reads HEX
- decodes back to source
- opens source in modal as plain text/code view

### COPY HEX
Function:
```javascript
copyHex()
```

Does:
- copies current HEX output to clipboard

---

## Modal button

### Copy
Function:
```javascript
copyModalContent()
```

Does:
- copies modal visible text content to clipboard

---

# 14. Sample Inputs You Can Test

## HTML
```html
<!doctype html>
<html>
<body>
  <h1>Hello World</h1>
  <p>This is HTML.</p>
</body>
</html>
```

## Markdown
```md
# Hello Markdown

- Apple
- Banana
- Orange
```

## JavaScript
```javascript
function greet(name) {
  console.log("Hello " + name);
}
greet("World");
```

## Java
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

## Python
```python
def greet(name):
    print("Hello " + name)

greet("World")
```

---

# 15. Editing Behavior in Modals

The output modal body is marked:

```html
contenteditable="true"
```

This means the displayed modal content can be edited manually by the user.

This is useful for:
- adjusting rendered content
- copying modified output
- annotating Assembly conversion
- editing recovered source before reuse

Note that edits in the modal do **not automatically sync** back into PANEL1 or PANEL2 unless you manually copy and paste.

---

# 16. Footer Requirements Implemented

The footer has been refactored to include:

- **Workspace**
- **Help**
- **Contact**

And branding:

- `Another Website by Julius Olatokunbo`

Link:

- `https://raiiarcomio.com`

Contact modal popup target:

- `https://raiiarcomio.com/contact2`

---

# 17. Troubleshooting

## Problem: Modal popup does not appear
### Cause
Usually Bootstrap JavaScript was not loaded before modal creation.

### Fix
Ensure:
```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

appears before your custom modal initialization logic.

Also ensure:
```javascript
document.addEventListener("DOMContentLoaded", () => {
  outputModalInstance = new bootstrap.Modal(...);
});
```

---

## Problem: HEX cannot convert back
### Cause
HEX string may contain:
- invalid characters
- odd-length byte groups
- corrupted formatting

### Fix
Ensure HEX only contains valid hexadecimal pairs.

Good:
```text
48 65 6c 6c 6f
```

Bad:
```text
48 6G ZZ
```

---

## Problem: HTML output looks escaped instead of rendered
### Cause
You may be using SOURCE recovery or plain text display rather than render flow.

### Fix
Use:
- PANEL1 → VIEW
or
- PANEL2 → VIEW

rather than SOURCE.

---

## Problem: Java or Python does not execute
### Cause
The browser version is intentionally non-executing for Java and Python.

### Fix
This is expected behavior. The tool provides:
- structural preview
- symbolic transformation
- display logic

not execution.

---

# 18. Security Notes

This version is front-end only and relatively safe, but keep these in mind:

## HTML rendering
User-entered HTML is rendered directly in the output modal.

This means:
- embedded HTML can execute in the page context
- untrusted content should not be used in sensitive environments

If you need safer rendering, sanitize HTML before display.

## Iframe contact embed
The contact modal embeds an external site:
- `https://raiiarcomio.com/contact2`

Ensure the target site allows embedding.

## Clipboard
Copy actions use browser clipboard APIs. Some browsers may restrict this unless on a secure origin.

---

# 19. Extension Ideas

You can enhance JO Assembly IDE further by adding:

- Monaco Editor
- syntax highlighting
- tabs for multiple files
- downloadable source / ASM / HEX files
- drag-and-drop file input
- localStorage autosave
- diff compare mode
- AI source explanation
- AI code conversion between languages
- backend compiler integration
- real bytecode or machine code backends
- WebAssembly compilation support

---

# 20. Summary

JO Assembly IDE provides:

- a black/white/green JO-branded interface
- one-page HTML5 application
- support for HTML, Markdown, JavaScript, Java, Python
- source preview in modal
- Assembly-like symbolic conversion
- source-to-HEX conversion
- HEX-to-rendered preview
- HEX-to-source recovery
- working Bootstrap modal popups
- footer navigation and branded contact modal

It is best understood as:
- an interactive code transformation demo
- a front-end educational IDE
- a prototype for deeper compiler or AI-assisted tooling

---

# 21. Branding

## Project title
**JO Assembly IDE**

## Footer text
**Another Website by Julius Olatokunbo**

## Footer branding link
`https://raiiarcomio.com`

## Contact modal link
`https://raiiarcomio.com/contact2`

---

# 22. Final Usage Flow

A typical user flow is:

1. paste source into PANEL1
2. leave mode on Auto Detect or choose a language manually
3. click:
   - VIEW to preview
   - ASM to get pseudo assembly
   - HEX to convert to PANEL2
4. in PANEL2:
   - click VIEW to render decoded HEX
   - click SOURCE to recover source
   - click COPY HEX to copy encoded output
5. use CLEAR to reset
6. use SAMPLE to load example code quickly

---
