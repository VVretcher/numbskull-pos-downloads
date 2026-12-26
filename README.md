# NUMBSKULL POS v1.0 beta

Windows 64-bit | Build 195.4.187 | Free for testing

**Before you download**  
The Windows apps are unsigned. Windows may show **Unknown publisher**. The POS checks a separate signature on update packages. If antivirus flags a file or the download looks wrong, stop. Keep Windows protection on.

Use a spare PC and made-up records. Keep your normal register running separately. Skip real customer details and payments during this beta.

## New in this build

Activity, daily totals and drawer history now group related amounts in tables. Standalone registers also show clearer Short and Over totals at closing. Owners can find the optional Buy me a coffee link under Settings → Administration.

## New computer

1. [Download Setup](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.187/NUMBSKULL-POS-Preview-Setup-195.4.187.exe) and open it. Allow setup to install Microsoft WebView2 if needed.
2. Open NUMBSKULL POS and create the owner account on the main PC. Keep your recovery details somewhere safe.
3. For one register, choose **Use this PC by itself**. For two, pick **Host a store on this PC** on the main PC under **Host or connect registers**. Choose **Allow new registers** and leave that window open.
4. On the second PC, install Setup, join the same network, choose **Join a store** and select the main PC. Follow the pairing prompts.

## Already on 195.4.185?

1. Make a backup on the main PC and verify it. Finish all work on both registers.
2. Sign out of the second register. Leave POS open and the PIN box empty.
3. On the main PC, choose **Check for updates**, then **Update host and share**. If you have one PC, choose the update offered there.
4. Wait for the registers to restart. Check that both show **195.4.187** and verify your saved totals.

**Still waiting for sign-out?** Finish any open payment, form or signature. Sign out and leave the PIN box empty.

**Updating by hand?** [Download Update](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.187/NUMBSKULL-POS-Preview-Update-195.4.187.exe) and run it with POS closed on the PC you are updating. Keep the existing installation. If you have an earlier version, use **Check for updates** to follow the available steps in order.

## Future updates

Finish sales and sign out of the second register. Leave it open with the PIN box empty. On the main PC, open **Check for updates**, then choose **Update host and share** when offered. Standalone users can update directly. Wait for both PCs to restart and check their build numbers. No GitHub account or token is needed.

[Previous beta (.185)](https://github.com/VVretcher/numbskull-pos-downloads/releases/tag/preview-195.4.185)

## Files

[Signed update package](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.187/NUMBSKULL-POS-Preview-195.4.187.nspupdate) for manual package import. Setup and Update already include it.

SHA-256 checksums

- `NUMBSKULL-POS-Preview-Setup-195.4.187.exe` — `0339cffe672a071a4f9a4abb86ed468935a70e321f761307f3db66470f1f039a`
- `NUMBSKULL-POS-Preview-Update-195.4.187.exe` — `b97946b2d2a6fab0f3d5262d3274cd142373dc34d559ccc3f1c72bdecc9cd5e8`
- `NUMBSKULL-POS-Preview-195.4.187.nspupdate` — `4975ee2acd05d02c4cde74f63da982680bbb6359f18d50d99327c0210820001a`
