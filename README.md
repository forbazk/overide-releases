# Overide

**English** · [Français](README.fr.md)

A control room for your coding agents. Overide runs Claude Code in your projects, groups your agents into teams that learn from their mistakes, and shows you at a glance who is working and who is waiting for you.

The app speaks English, French, Spanish, Italian, Russian, German and Portuguese.

Overide is in **private testing**: it opens with a test key.

## Install

Two ways, your choice.

### By hand

1. Download `Overide-Setup-x.y.z.exe` from the [latest version](https://github.com/forbazk/overide-releases/releases/latest).
2. Run it. Windows shows “Windows protected your PC”, because the installer is not signed yet: click **More info**, then **Run anyway**.
3. At first start, paste the key you received (stay connected to the internet this first time). It binds to your PC by itself and will only open here.

You need 64-bit Windows 10 or 11. After that, Overide updates itself.

### With Claude

Copy the prompt below and give it to Claude: preferably to Claude Code, which will do the steps itself; otherwise to Claude on claude.ai, which will guide you step by step. It checks your PC, installs Claude Code if it is missing, downloads Overide and verifies its checksum, offers Blender if you do 3D, then helps you with your first settings. It asks for your approval before each installation, and your test key stays yours: you paste it into Overide yourself.

````text
Help me install Overide on my Windows PC, from start to finish. Overide is a control room for coding agents: it runs Claude Code in my projects, groups my agents into teams that learn, and shows me who is working and who is waiting for me. It is in private testing: I received a test key, which I will paste into Overide myself. Do not ask me for it.

If you can run commands on my PC (you are Claude Code), do the steps yourself. Otherwise, guide me step by step: one step at a time, the exact command to copy into PowerShell, then wait for me to tell you what it printed.

Rules:
- Before each installation, say in one sentence what you are about to install and why, and wait for my approval.
- Only use the official sources given here. Do not disable the antivirus or SmartScreen.
- Never read my passwords, tokens or login files, and do not ask me for them: I sign in myself.
- Do not change anything else on my PC.

1. My PC. Check that I have 64-bit Windows 10 or 11 (`[Environment]::Is64BitOperatingSystem` and `[Environment]::OSVersion`). If not, stop and tell me.

2. Claude Code. See whether it is installed (`claude --version`). If it is missing, install it by following the official guide for Windows: https://code.claude.com/docs/en/setup. Then I run `claude` once in a terminal to sign in with MY Claude account; wait for me to confirm. Overide always uses my own account, never someone else's.

3. Overide. Take the latest published version:
   - read https://api.github.com/repos/forbazk/overide-releases/releases/latest and find the files `Overide-Setup-<version>.exe` and `latest.yml`;
   - download the installer into my Downloads folder;
   - check that it is intact: `latest.yml` gives its `sha512` checksum in base64. Compute the file's one with `[Convert]::ToBase64String([Security.Cryptography.SHA512]::Create().ComputeHash([IO.File]::ReadAllBytes("<path of the installer>")))` and compare. If they differ, delete the file and stop;
   - run the installer. It installs for me only, without administrator rights, in `%LOCALAPPDATA%\Programs\Overide`, with a desktop shortcut. It is not signed yet: if Windows shows “Windows protected your PC”, I click “More info” then “Run anyway” myself. Started with `/S`, it installs without a window.

4. Blender, only if I do 3D: ask me. Overide shows live the 3D models my agents work on, and it needs Blender for .blend files. See whether it is already in `C:\Program Files\Blender Foundation\`. If not, offer `winget install --id BlenderFoundation.Blender -e`, or the official site https://www.blender.org/download/.

5. First start. Open Overide (the “Overide” desktop shortcut). I pick my language on the key screen if I want another one than English, then I paste the test key I was given myself (with the internet the first time): it binds to this PC by itself. Do not ask me for my key. Then help me set it up:
   - ask me which folder I keep my projects in, and tell me to add it in Settings → Watched folders: each of its subfolders becomes a project;
   - if I have Claude Code skills (folder `%USERPROFILE%\.claude\skills`), they appear by themselves in the Skills list;
   - explain the difference to me: “Start in terminal” uses my Claude subscription; the “chat view” needs my own Anthropic API key (Settings), billed by usage. It is optional.

6. Check. I open a project in Overide and click “Start in terminal”: Claude Code must start in that project. Wait for me to confirm.

To finish, give me a short summary: what is installed (with versions), what is left for me to do, and where to find Overide. If a step gets stuck, tell me exactly which one, with the error message, so I can send it to the person who invited me, with the Overide version shown at the bottom left of its window.
````

## What you need

- **Claude Code**, installed and signed in to your own Claude account: [installation guide](https://code.claude.com/docs/en/setup).
- **Your test key**, given by the person who invites you.

The test key only opens Overide, and only on your PC: it binds to it the first time. It gives access to no account: your agents run on your PC, with your Claude account. Changing PC? Ask the person who invited you to reset your key.

## Terminal and chat view

- **Terminal**: Claude Code as it is, with your Claude subscription. This is the mode to use by default.
- **Chat view**: the conversation nicely laid out, with approvals inside Overide. It is built with the Claude Agent SDK, and Anthropic's rules require an API key for it: add yours in **Settings**. It is billed by usage on your [Claude Console](https://platform.claude.com/settings/keys) account, and encrypted by Windows on your PC.

## What Overide sends

Nothing about you. Overide only contacts GitHub, to look for updates and check that your test key is still valid. Your agents talk to Anthropic with your account, just like when you run Claude Code yourself.

Your settings and your teams' experience stay in `%APPDATA%\Overide`.

## Uninstall

Windows Settings, Apps, Overide, Uninstall. The `%APPDATA%\Overide` folder stays: delete it if you do not want to keep anything.

## A problem

Tell the person who gave you your key, with the version shown at the bottom left of Overide.

---

Overide is independent software. It is neither published nor endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
