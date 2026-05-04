# OpenDesign + OpenCode Setup Guide (Windows)

A beginner-friendly step-by-step guide to install and run OpenDesign with OpenCode on Windows.

---

## Goal

Run the following command:

```bash
pnpm exec tools-dev run web
```

And see this output in your terminal:

```
Open Design dev server ready
  Web: http://127.0.0.1:xxxxx
```

---

## Prerequisites

- Windows 10 or 11
- PowerShell
- Internet connection

---

## Phase 1 — Fix NVM / Node Issues

### Problem

Running `nvm version` or `node -v` opens a popup asking:

> "How do you want to open this file?"

### Fix

1. Navigate to `C:\Windows\System32`
2. Delete the file named `nvm` (no extension)
3. Restart PowerShell

### Verify

```bash
nvm version
```

Expected output: `1.2.2`

---

## Phase 2 — Install Node 24

```bash
nvm install 24
nvm use 24
node -v
```

Expected output: `v24.x.x`

---

## Phase 3 — Install pnpm

### Problem

```bash
pnpm -v
```

Returns: `pnpm not recognized`

### Fix

```bash
npm install -g pnpm
```

### Verify

```bash
pnpm -v
```

---

## Phase 4 — Install Project Dependencies

```bash
cd C:\Users\YOUR_USERNAME\open-design
pnpm install
```

### If you see this warning:

```
Ignored build scripts: better-sqlite3, opencode-ai, sharp
```

### Fix

```bash
pnpm approve-builds
```

Select all of the following when prompted:

- opencode-ai
- sharp
- electron-winstaller

Then run again:

```bash
pnpm install
```

---

## Phase 5 — Fix Build Errors (Visual Studio)

### Problem

```
gyp ERR! find VS could not find Visual Studio
```

### Fix

1. Download and install the Visual C++ Build Tools:
   https://visualstudio.microsoft.com/visual-cpp-build-tools/

2. During installation, select the following:
   - Desktop development with C++
   - MSVC v143
   - Windows SDK

---

## Phase 6 — Install OpenCode

```bash
npm install -g opencode-ai
```

### Verify installation path

```bash
where opencode
```

Expected output:

```
C:\Users\YOUR_USERNAME\AppData\Roaming\npm\opencode.cmd
```

### Test

```bash
opencode run "hello"
```

---

## Phase 7 — Run OpenDesign

```bash
pnpm exec tools-dev run web
```

### Expected output

```
Open Design dev server ready
  Web: http://127.0.0.1:xxxxx
```

Open the URL shown in your terminal in a browser.

> Note: The port number changes every time you start the server. This is normal. Do not hardcode the port unless you are modifying the source code.

---

## Quick Debug Commands

```bash
node -v
pnpm -v
where opencode
```

---

## Common Issues

| Issue | Fix |
|---|---|
| Command not found | Check your PATH environment variable |
| Popup opens on nvm/node | Delete the fake `nvm` file from System32 |
| Build fails with gyp error | Install Visual Studio Build Tools |
| opencode not found | Run `npm install -g opencode-ai` |
| Port changes on every run | Normal behavior, check terminal output each time |

---

## Daily Usage

```bash
cd C:\Users\YOUR_USERNAME\open-design
pnpm exec tools-dev run web
```

---

## Optional: One-Click Launcher

Create a file named `run.bat` with the following contents:

```bat
@echo off
cd /d C:\Users\YOUR_USERNAME\open-design
pnpm exec tools-dev run web
pause
```

Double-click the file to start the server without opening PowerShell manually.

---

## Done

If everything is working correctly:

- The UI loads in the browser
- OpenCode responds to commands
- No crashes or build errors
