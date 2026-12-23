# Build Bloom Cafe as a Windows `.exe`

Follow these steps on your Windows PC after exporting the project (e.g., via GitHub):

1. Install **Node.js (LTS)** from https://nodejs.org if you don't already have it.
2. Open **Command Prompt** or **PowerShell** inside the `bloom-cafe` project folder.
3. Install the project packages and Electron build tools:
   ```bash
   npm install
   npm install -D electron electron-builder
   ```
4. Build the Windows executable:
   ```bash
   npm run build:exe
   ```
5. Open the new **`release/`** folder:
   - **`Bloom-Cafe-Portable.exe`** — double-click to play immediately (no install needed).
   - **`Bloom-Cafe-Setup.exe`** — standard Windows installer with a Start Menu / Desktop shortcut.

To test the desktop window without creating the `.exe` yet, run:
```bash
npm run desktop
```
