# PcFixer

### Get ROB RUN running again. Check your PC and fix what's wrong in one click.

Game won't start, says Secure Boot or TPM is missing, or the anti-cheat won't load? PcFixer scans your PC, tells you in plain words what's wrong, and repairs what Windows allows.

> ### 🧪 Alpha test
> This app is in **Alpha test**. Some things may not work as intended, and we update the app every day. If something does not work, update to the newest version first (the app does it for you).

<p align="center">
  <a href="https://github.com/MisterAlx/PcFixer/releases/latest/download/PcFixer.exe">
    <img src="https://img.shields.io/badge/%E2%AC%87%20Download-PcFixer-2ea44f?style=for-the-badge" alt="Download PcFixer">
  </a>
</p>

<p align="center">
  <b>Share this link, it always gives the newest version:</b><br>
  <code>https://github.com/MisterAlx/PcFixer/releases/latest/download/PcFixer.exe</code>
</p>

---

## 🔍 What it checks

- **Windows requirements:** TPM 2.0, Secure Boot, UEFI boot mode and GPT disk
- **Anti-cheat:** Easy Anti-Cheat, BattlEye, Riot Vanguard and FACEIT services
- **ROB RUN on Steam:** whether the game is installed and its files are complete
- **Connection:** internet, Steam, VPN or proxy, clock, plus a built-in speed test
- **System health:** free space, temp files, drive health, pending restarts, system files and the Windows image
- **Runtimes and graphics:** Visual C++, DirectX, .NET, page file and your graphics driver

Every result has a help button that explains the problem and what to do, step by step.

## 🛠️ What it can fix

- **Fix it for me:** repairs only what the scan found: anti-cheat services, clock, safe Windows settings, temp files, runtimes, DNS, system files and the Windows image. You see each step on a progress screen.
- **Advanced:** system file scan, Windows image repair, disk check, temp file cleanup, Windows Management repair, DNS flush and runtime installers
- **Verify game files:** asks Steam to check and re-download any damaged ROB RUN file

## 🔐 What PcFixer changes on your PC

PcFixer never changes anything hidden. These are the system changes it can make, when each one happens and how to undo it.

| Change | When it happens | Asks you first? | How to undo it |
|---|---|---|---|
| Adds the ROB RUN game folder to the Defender exclusions | Only in an error fix, and only if the game folder is found | ✅ Yes | Windows Security > Virus and threat protection > Manage settings > Exclusions > remove the folder |
| Sets DNS to 1.1.1.1 and 8.8.8.8 | Only in an error fix for connection problems | ✅ Yes | Press **Restore my DNS** in Advanced tools. Your old settings are saved first |
| Turns off hosts-file lines about Steam, EAC, Epic or Kefir with a `#` | Only in an error fix for sign-in problems, and only if such lines exist | ✅ Yes | Copy the `.bak` backup next to the hosts file back |
| Turns off test signing and kernel debug mode | During the anti-cheat repair, only if they are on | No | Run `bcdedit /set testsigning on` in an administrator Command Prompt |
| Starts or restarts anti-cheat and Steam services | During repairs | No | Stop them in Windows Services |
| Syncs the clock, flushes the DNS cache, clears the proxy | When the scan finds a problem with it | No | Nothing to undo. These are standard Windows resets |
| Deletes Windows temporary files | Only when you click **Clean temp files** | No | Not needed. Windows recreates these files |

Every change is written to the **Repair log** inside the app. If you press **Skip this step** in a question window, nothing is changed and the log says so.

## 🚀 How to use it

1. Click **Download** above and run `PcFixer.exe`.
2. Click **Yes** on the administrator prompt. Windows needs this for checks and repairs.
3. Wait a few seconds for the scan, then click **Fix it for me**.
4. Restart your PC if PcFixer asks you to.

## ⚠️ "PcFixer.exe isn't commonly downloaded" - what to do

Your browser or Windows may show a warning the first time. **This does not mean the file is harmful.** Microsoft shows it for every new program that few people have downloaded yet, and the warning fades as more people use it.

**1. In your browser (Edge or Chrome) 🌐**
1. Open the download list and find `PcFixer.exe`.
2. Click the **⋯** (three dots) next to it, then **Keep**.
3. Click **Show more**, then **Keep anyway**.

**2. When you run it (blue Windows box) 🛡️**
1. Click **More info**.
2. Click **Run anyway**.

**3. Still blocked? 🔓**
Right-click `PcFixer.exe` > **Properties**, tick **Unblock** at the bottom, click **OK**, then run it again.

✅ **Is it safe?** PcFixer only checks and repairs your PC, and it is free. Download it only from this page.

## 💡 Good to know

- **It only checks and repairs your PC.** PcFixer is not an antivirus. It does not look for cheats, and it does not hide or remove traces of anything.
- **Your files stay yours.** The only things it deletes are Windows temporary files, and only when you click the cleanup. It never touches your documents or games, and it never collects or sends your personal data.
- **Maintenance locks.** If something needs fixing, the author can lock PcFixer, or a single button, for a while. You will see a short message, and it unlocks by itself when the work is done. The lock only switches PcFixer features off. It never touches your PC.
- **It keeps itself up to date.** The bell shows what's new in each version. Older versions lock and update automatically, so everyone always has the latest fixes.
- **Windows may warn you the first time.** See the section below. It is normal for every new program.
- **What you need:** 64-bit Windows 10 or 11, with .NET Framework 4.8 (included in current Windows).
- **Internet use:** it only connects to Microsoft (runtime downloads), Steam, Cloudflare (speed test), GitHub (updates) and a small Cloudflare relay that delivers maintenance locks. The relay sees a random anonymous ID and the PcFixer version, only to count how many copies are open right now. If you press the thumbs up or down, that choice is sent with the same anonymous ID and version, so it is counted once per PC. PcFixer also sends anonymous usage counts to the same relay: how many times each button was used and whether it finished OK or with problems, plus which error-code help pages were opened and used. These counts carry the same random anonymous ID and version. No file names, PC names, game data or other personal data is sent.

---

Made by **MisterALX**. If PcFixer helped you, the **Support PcFixer** button inside the app is the way to say thanks.
