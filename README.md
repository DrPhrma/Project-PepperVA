# Install PepperVA on Windows

PepperVA 5.0 is a voice assistant for Windows that runs on your own PC. She hears you, thinks, remembers, and talks back locally. Say "Hey Pepper" and talk. It is free for personal use under the PolyForm Noncommercial License 1.0.0; commercial use requires a separate license.

## What you need

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit
- 4 GB of RAM minimum; 8 GB recommended
- About 10 GB of free disk space (about 6 GB of setup downloads)
- A microphone and speakers or headphones
- Internet for setup downloads, weather and city lookups, and the optional Telegram link

After setup, voice, thinking, and memory run locally. Weather lookups need the internet. Telegram is optional; if enabled, Telegram messages pass through Telegram's servers.

## Install

1. **Download and extract.** Download `PepperVA_v5.0.zip`, right-click it, choose **Extract All...**, and pick a simple folder such as `C:\PepperVA`. Don't run anything from inside the zip. A folder outside OneDrive is recommended.
2. **Run setup.** Double-click `Setup PepperVA.bat`. It installs Python 3.11 and Ollama if needed, then sets up Pepper's packages, voice, hearing, brain, and vision model. Setup takes about 20 to 50 minutes and downloads about 6 GB. If it stops, run it again; it picks up where it left off.
   - If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
   - If Windows asks for permission while installing Python or Ollama, click **Yes**.
3. **Start PepperVA.** Start it from the Desktop or Start Menu icon. A terminal dashboard opens and a system tray icon appears. On first start, a small window asks your name. Then say **"Hey Pepper"**.
4. **Optional: connect Telegram.** Double-click `extras\Connect Telegram.bat` to set up your own bot. Start PepperVA, then send `/pair` with the code shown in her log.

## Using PepperVA

- **Tray and dashboard:** Click the tray icon to show or hide the terminal dashboard. Right-click for pause/wake, restart, log, Doctor, startup, and quit options. Press **H** in the terminal to hide it; Pepper keeps listening in the tray.
- **Things to try:** "What time is it", "open Chrome", "show my downloads", "set a timer for 5 minutes", "remember that my birthday is April 4th", "remind me every weekday at 6 PM to stretch", and "what's the weather".
- **Features:** Local voice interaction, persistent memory, reminders and routines, document and image help, screen descriptions, clipboard assistance, and optional Telegram. Actions that change files or are sensitive ask first.
- **Settings:** Create `data\settings.json` to change options without editing code, then restart PepperVA. For example:

  ```json
  {
    "wake_threshold": 0.4,
    "followup_s": 8,
    "ollama_model": "qwen2.5:1.5b"
  }
  ```

  The available options are listed in `config.py`. Do not share `data\settings.json`; it may contain your Telegram token.

## If something goes wrong

Right-click the tray icon and choose **Run Doctor**, or double-click `extras\PepperVA Doctor.bat`. It checks your setup and writes `logs\doctor.txt`. If setup failed, check `logs\setup.log`.

| Problem | What to do |
|---|---|
| She doesn't hear me | Windows Settings > Privacy & security > Microphone: turn on access, including "Let desktop apps access your microphone". Check that the right mic is the default and its volume is 80–100. |
| Setup stopped with a message | Read the error, fix it, then run setup again. Details are in `logs\setup.log`. |
| "winget isn't available" | Install "App Installer" from the Microsoft Store, or install Python 3.11 (tick "Add python.exe to PATH") and Ollama from ollama.com manually, then run setup again. |
| She says she can't reach her brain | Open the Ollama app from the Start Menu, or restart your PC. Run the Doctor to check the connection. |
| Replies are slow | Set `"ollama_model": "qwen2.5:1.5b"` in `data\settings.json`, restart PepperVA, and keep the PepperVA folder outside OneDrive (for example `C:\PepperVA`). |
| Antivirus warning | PepperVA is made of plain, readable scripts (Python, batch, and PowerShell). Check what a flagged file does before allowing it. |
| Telegram says "Not Found" or rejects the token | Copy the token again from @BotFather (without `bot` in front or spaces), or rerun `extras\Connect Telegram.bat`. |
| Photos or screen descriptions don't work | Run `ollama pull moondream` once. Setup normally downloads it; it needs about 1.7 GB. |
| Memory looks reset after updating | Copy your old `data` folder into the new PepperVA folder. If it contains `pepper.db.corrupt-...` files, run `python scripts\recover_memory.py`. |

## Updating and uninstalling

For an update, extract the new version into a **new folder**, run `Setup PepperVA.bat` again, then copy your old `data` folder into the new one. Your memories, name, and settings carry over.

To uninstall, double-click `extras\Uninstall PepperVA.bat`, then delete the folder.

## Privacy and license

<<<<<<< HEAD
Microphone audio is not uploaded. Hearing, thinking, voice, and memory run on your PC; memory is stored locally in the `data` folder and is **not encrypted**. Internet access is used for setup downloads and weather/city lookups, and Telegram only if you enable it.

PepperVA 5.0 and later is source-available under the **PolyForm Noncommercial License 1.0.0**. It is free for personal, hobby, educational, and research use. Commercial use requires a separate license from the author. Versions up to 4.5 remain under GPL-3.0 for copies already distributed.

PepperVA, built by Aadi. © 2026 Aadi. Free for personal use under the PolyForm Noncommercial License 1.0.0.
=======
---
PepperVA, built by Aadi.

## License
This project is licensed under the [PolyForm Noncommercial License 1.0.0](./LICENSE).
>>>>>>> 911ebe43a057c04bc5b7364fd3dfbcb69fa0e972
