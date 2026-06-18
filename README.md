# CodeEngine – Windows Installer Package

This folder contains everything needed to build a Windows `.exe` installer for CodeEngine.

---

## What the installer does

1. **Requirements check page** – detects Python 3.9+, pip, and Ollama (optional) before installation begins.
2. **Installs application files** to `C:\Program Files\CodeEngine\`.
3. **Installs Python dependencies** automatically via `pip install -r requirements.txt`.
4. **Creates a desktop shortcut** → `CodeEngine.lnk` that launches the server and opens the browser.
5. **Adds a Start Menu folder** with a launch shortcut and an uninstall shortcut.
6. **Registers with Windows** (Add/Remove Programs) so it appears in Settings → Apps.
7. **Full uninstaller** included – removes files, shortcuts, and registry entries.

---

## Prerequisites (build machine only)

| Tool | Version | Download |
|------|---------|----------|
| Python | 3.9 + | https://python.org/downloads |
| PyInstaller | any recent | `pip install pyinstaller` |
| NSIS | 3.x | https://nsis.sourceforge.io/Download |

These only need to be installed on the **machine that builds the installer**.  
End users only need Python 3.9+ installed.

---

## File layout

```
codeengine\                     ← your project root
│
├── app.py                      ← FastAPI entry point
├── requirements.txt
├── builder.py, projects.py …   ← other app modules
├── static\, templates\ …       ← app subdirectories
│
├── CodeEngine.spec             ← PyInstaller spec  (from installer_package\)
├── launcher.py                 ← server launcher   (from installer_package\)
├── build_installer.bat         ← ONE-CLICK BUILD   (from installer_package\)
│
└── installer_package\
    ├── CodeEngine_Installer.nsi
    ├── build_installer.bat     ← source
    ├── CodeEngine.spec         ← source
    ├── launcher.py             ← source
    └── app\                    ← staging area (created at build time)
```

---

## How to build

### Quick build (recommended)

1. Copy the three files from `installer_package\` to your **project root**:
   - `build_installer.bat`
   - `launcher.py`
   - `CodeEngine.spec`

2. Optionally place a 256×256 `icon.ico` in the project root.

3. Double-click `build_installer.bat` (or run it from a Command Prompt).

4. The finished installer will appear as `CodeEngine_Setup.exe` in the project root.

### Manual build (step by step)

```bat
cd C:\projects\codeengine

REM Step 1 – build the launcher exe
python -m PyInstaller CodeEngine.spec --noconfirm

REM Step 2 – stage app files
mkdir installer_package\app
copy dist\CodeEngine.exe installer_package\app\
xcopy /e /i static installer_package\app\static
xcopy /e /i templates installer_package\app\templates
copy *.py installer_package\app\
copy requirements.txt installer_package\app\
copy icon.ico installer_package\app\

REM Step 3 – compile NSIS
"C:\Program Files (x86)\NSIS\makensis.exe" installer_package\CodeEngine_Installer.nsi
```

---

## How the launcher works

`CodeEngine.exe` (built from `launcher.py`) is a small Python executable that:

1. Checks if port 8000 is already in use – if so, just opens the browser.
2. Finds the host Python interpreter (PATH → registry fallback).
3. Runs `pip install -r requirements.txt` to ensure deps are current.
4. Launches `uvicorn app:app --host 127.0.0.1 --port 8000` as a subprocess.
5. Waits up to 30 seconds for the server to accept connections.
6. Opens `http://localhost:8000` in the default browser.
7. Streams server output to the console window and keeps it alive.
8. Terminates the uvicorn process cleanly on Ctrl+C or window close.

---

## Customisation

| What to change | Where |
|----------------|-------|
| App name / version | `!define APP_NAME` / `APP_VERSION` at top of `.nsi` |
| Install directory | `!define INSTALL_DIR` in `.nsi` |
| Port number | `PORT = 8000` in `launcher.py` |
| Python min version | `!define MIN_PYTHON_VERSION` in `.nsi` |
| Console vs silent launcher | `console=True/False` in `CodeEngine.spec` |
| Shortcut description | `CreateShortcut` lines in `.nsi` |

---

## End-user requirements

- Windows 10 or 11 (64-bit recommended)
- Python 3.9 or later – with **"Add Python to PATH"** ticked during Python setup
- Internet connection on first run (to install pip packages)
- Port 8000 free

---

## Troubleshooting

**"Python not found" error at install time**  
→ Install Python from python.org and tick *Add to PATH*.

**Browser opens but shows "connection refused"**  
→ The server is still starting. Wait 5 seconds and refresh.

**pip install fails behind a corporate proxy**  
→ Set `HTTP_PROXY` / `HTTPS_PROXY` environment variables before running the installer, or install deps manually:
```bat
python -m pip install -r "C:\Program Files\CodeEngine\requirements.txt" --proxy http://proxy:port
```

**Port 8000 already in use**  
→ Edit `launcher.py` line `PORT = 8000` and rebuild, or stop the conflicting service.
