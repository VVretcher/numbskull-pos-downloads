# NUMBSKULL POS v1.0 beta

Windows 64-bit | Build 195.4.185 | Free for testing

**Before you download**  
The Windows apps are unsigned. Windows may show **Unknown publisher**. The POS checks a separate signature on update packages. If antivirus flags a file or the download looks wrong, stop. Keep Windows protection on.

Use a spare PC and made-up records. Keep your normal register running separately. Skip real customer details and payments during this beta.

## New in this build

An idle customer display can stay on during updates once both registers run .185. The main PC tells you which register needs attention. A payment in progress or a customer signing a form still pauses the update. If you reopen Payment, check the amount already entered before taking more money.

## New computer

1. [Download Setup](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.185/NUMBSKULL-POS-Preview-Setup-195.4.185.exe) and open it. Allow setup to install Microsoft WebView2 if needed.
2. Open NUMBSKULL POS and create the owner account on the main PC. Keep your recovery details somewhere safe.
3. For one register, choose **Use this PC by itself**. For two, pick **Host a store on this PC** on the main PC under **Host or connect registers**. Choose **Allow new registers** and leave that window open.
4. On the second PC, install Setup, join the same network, choose **Join a store** and select the main PC. Follow the pairing prompts.

## Already on 195.4.184?

1. Make a backup on the main PC and verify it. Finish all work on both registers.
2. Sign out of the second register. Leave POS open and the PIN box empty.
3. On the main PC, choose **Check for updates**, then **Update host and share**. If you have one PC, choose the update offered there.
4. Wait for the registers to restart. Check that both show **195.4.185** and verify your saved totals.

**Still waiting for sign-out on .184?** Check for a payment, held sale, form or signature on that register. Finish the work first. If its customer display is showing only the welcome screen, temporarily turn off that display in POS, sign out again and retry. Turn the display back on after the update.

**Updating by hand?** [Download Update](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.185/NUMBSKULL-POS-Preview-Update-195.4.185.exe) and run it with POS closed on the PC you are updating. Keep the existing installation. If you have an earlier version, use **Check for updates** to follow the available steps in order.

## Future updates

Finish sales and sign out of the second register. Leave it open with the PIN box empty. On the main PC, open **Check for updates**, then choose **Update host and share** when offered. Standalone users can update directly. Wait for both PCs to restart and check their build numbers. No GitHub account or token is needed.

[Previous beta (.184)](https://github.com/VVretcher/numbskull-pos-downloads/releases/tag/preview-195.4.184)

## Files

[Signed update package](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.185/NUMBSKULL-POS-Preview-195.4.185.nspupdate) for manual package import. Setup and Update already include it.

SHA-256 checksums

- `NUMBSKULL-POS-Preview-Setup-195.4.185.exe` — `e5c1bace08d269860d6f58094ea283f797a06b2738fdef4ebd3127f5cc193463`
- `NUMBSKULL-POS-Preview-Update-195.4.185.exe` — `effb03dae590483faa6a2a6e62e1e2691baffd6bf6fa6a454abb7d7e0beb2074`
- `NUMBSKULL-POS-Preview-195.4.185.nspupdate` — `e1024e13f4ae4a278abc1b85370989089a1583b5701df22bbfe3e25ddd51f222`
