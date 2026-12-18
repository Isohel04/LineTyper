<p align="center">
  <img src="docs/icon.png" width="128" height="128" alt="LineTyper icon: a blue key with a white L and an orange bar">
</p>

# LineTyper
Types your commands into Teams calls and remote consoles when paste is blocked, and lets you check each line before it runs.

<p align="center">
  <a href="https://github.com/Isohel04/LineTyper/releases/latest/download/LineTyper.exe"><img src="docs/download-button.svg" width="320" height="64" alt="Download LineTyper for Windows"></a>
</p>

<p align="center">
  Free · Windows · No installer · <a href="https://github.com/Isohel04/LineTyper/releases/latest">Release notes and SHA-256</a>
</p>

## Why I made this
I'm Mark Paul Ramos, a technical consultant in Dubai. I often support customers by controlling their screen over a Teams or Webex call, and copy-paste often doesn't work there. Typing long PowerShell or Linux commands by hand was slow, and one wrong character could break them.

So I made LineTyper. Paste a command, click the other window, press F8, and it types for you.

The first version worked on a Linux console but failed over Teams: letters went missing and Shift got stuck. After a lot of testing with a colleague, I added a Meeting speed that gives Teams time to keep up.

I designed and tested it, and built it in Rust with the help of Claude Code.

![LineTyper with a short PowerShell script, ready to type line 1 of 6 at Meeting speed](docs/screenshot.png)

## How to download
1. Click the **Download for Windows** button above. You get one file, `LineTyper.exe`.
2. Double-click `LineTyper.exe` to run it. There is nothing to install.

Windows may warn you the first time ("Windows protected your PC") because the app is not signed. First check that the file is the real one: compare its SHA-256 with the one on the [release page](https://github.com/Isohel04/LineTyper/releases/latest). In PowerShell:

```
Get-FileHash .\LineTyper.exe -Algorithm SHA256
```

If it matches, choose **More info**, then **Run anyway**. If your company blocks the app, ask your IT team.

## Features
- Types the command as real key presses into the window you clicked, for places where paste does not work.
- One small Windows .exe (about 270 KB). No installer, no .NET, no Electron.
- Meeting speeds for remote control over a call: slower, steadier key events, and Shift is held and released carefully so it does not get stuck.
- Line by line in the Meeting speeds: each start types one line and stops, so you can check it and press Enter yourself.
- "Type all lines automatically" if you want it, with a pause before each Enter that you can stop with Esc.
- Warns before typing risky commands such as `rm -rf`, `shutdown`, `Format-Volume` or `DROP`, and types them only if you start again.
- Fixes characters that web pages, Word and chat apps put into commands (curly quotes, long dashes, odd spaces, invisible characters), and shows you the fixed text first.
- PowerShell and bash colouring and line numbers in the command box (display only: the typed text is the same).
- Command text size from 14 to 28 px, also with Ctrl + mouse wheel.
- Shows how long typing will take before you start.
- Remembers your settings, speed and window size. Never saves your commands.

## How to use
1. Download `LineTyper.exe` with the button above and run it. Nothing is installed.
2. Paste or type your command into the box.
3. Pick a speed. Use **Meeting (Teams/Webex)** when you control a screen over a call.
4. Click inside the other window where the command should go (the console, the terminal, the remote screen).
5. Press **F8**. LineTyper types the command. It never presses Enter at the end: check the line, then press Enter yourself.
6. In the Meeting speeds, press F8 again for the next line.

Esc or F8 stops typing at any time. You can also use the **Type in 3 sec** button and then click the other window during the countdown. The start key, countdown and timings can be changed in **Settings**.

## Speeds
| Speed | Use it for | How it types |
|---|---|---|
| Slow | Slow or busy consoles | Twice the Normal delay per key |
| Normal | Local windows, VM consoles | 40 ms per key (can be changed) |
| Fast | Fast local windows | About a third of Normal, at least 5 ms |
| Meeting (Teams/Webex) | Remote control over a call | A gap after every key event (35 ms), Shift held over runs of capitals and released twice, a pause every 20 characters (400 ms), one line per start |
| Meeting (laggy call) | A slow or choppy call | The same rules with a fixed 100 ms gap and a 1 second pause every 20 characters |

## Safety rules
These cannot be turned off in Settings:
1. Never presses Enter at the end of the text. Enter is only pressed between lines, and only if you tick the box for it.
2. Esc, or the start key again, stops typing.
3. Stops if the window in front changes.
4. If characters were fixed (for example curly quotes), shows the new text and waits for a second start.
5. Types nothing if Caps Lock is on, a modifier key is held, or your keyboard layout lacks a character, and says why.
6. Never saves or logs the command text.
7. No network access. The About window shows the GitHub link as text to copy; the app never opens it.

## Known limits
What has been tested:
- 55 unit tests, including the order and timing of key events for every speed and the risky command check.
- Live tests on Windows 11 Pro with the US English keyboard layout at 100% display scaling, typing into a test window. Two test commands, one PowerShell and one bash with many symbols, came out exactly at all five speeds. Esc and the start key stop typing. Caps Lock is refused. The risky command warning shows. Curly quotes are fixed. Several lines are refused until the box is ticked. In the Meeting speeds, line by line works, a stopped line is typed again, and "Type all lines automatically" presses Enter only between lines and stops with Esc before Enter.
- By the author: a Linux console, and `LineTyper.exe` over Teams remote control with a colleague on the Meeting speed.
- The stop when the window in front changes was checked by hand. It has no automatic live test.

Not tested yet:
- **Webex** and **Remote Desktop (RDP)**.
- Other keyboard layouts, AltGr characters on a real non-US layout, and display scaling above 100%.

Other limits:
- Windows only.
- The .exe is not signed, so Windows SmartScreen may warn the first time you run it. See [How to download](#how-to-download).
- Windows does not let a normal program type into a window that runs as administrator. To type into one, run LineTyper as administrator too.
- Only characters your keyboard layout can type are sent. LineTyper says which character is missing and types nothing.

## License
Free for personal and work use. See [LICENSE.txt](LICENSE.txt). Copyright (c) 2026 Mark Paul Ramos.
