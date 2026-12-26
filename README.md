# NUMBSKULL POS v1.0 beta

Windows 64-bit | Build 195.4.190 | Free for testing

**Before you download**  
The Windows apps are unsigned. Windows may show **Unknown publisher**. The POS checks a separate signature on update packages. If antivirus flags a file or the download looks wrong, stop. Keep Windows protection on.

Use a spare PC and made-up records. Keep your normal register running separately. Skip real customer details and payments during this beta.

## New in this build

Every earlier public beta can update directly to .190. On a two-register setup, start the update once on the main PC. The second register updates and restarts automatically when it is ready.

## New computer

1. [Download Setup](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.190/NUMBSKULL-POS-Preview-Setup-195.4.190.exe) and open it. Allow setup to install Microsoft WebView2 if needed.
2. Open NUMBSKULL POS and create the owner account on the main PC. Keep your recovery details somewhere safe.
3. For one register, choose **Use this PC by itself**. For two, pick **Host a store on this PC** on the main PC under **Host or connect registers**. Choose **Allow new registers** and leave that window open.
4. On the second PC, install Setup, join the same network, choose **Join a store** and select the main PC. Follow the pairing prompts.

## Already using a public beta? Update directly from 195.4.183 or later

1. Make a backup on the main PC and verify it. Finish all work on both registers.
2. Sign out of the second register. Leave POS open and the PIN box empty.
3. On the main PC, choose **Check for updates**, then **Update host and share**. If you have one PC, choose the update offered there.
4. Wait for the registers to restart. Check that both show **195.4.190** and verify your saved totals.

**Still waiting for sign-out?** Finish any open payment, form or signature. Sign out and leave the PIN box empty.

**Updating by hand?** [Download Update](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.190/NUMBSKULL-POS-Preview-Update-195.4.190.exe) and run it with POS closed on the PC you are updating. Keep the existing installation. For public betas, you can skip intermediate versions.

## Future updates

Finish sales and sign out of the second register. Leave it open with the PIN box empty. On the main PC, open **Check for updates**, then choose **Update host and share** when offered. Standalone users can update directly. Wait for both PCs to restart and check their build numbers. No GitHub account or token is needed.

[Previous beta (.189)](https://github.com/VVretcher/numbskull-pos-downloads/releases/tag/preview-195.4.189)

## Files

[Signed update package](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.190/NUMBSKULL-POS-Preview-195.4.190.nspupdate) for manual package import. Setup and Update already include it.

SHA-256 checksums

- `NUMBSKULL-POS-Preview-Setup-195.4.190.exe` — `6bdea5596064080f52b70c282aabc79ff3aa0f94f0a1b52ed5bba43a67ac19c6`
- `NUMBSKULL-POS-Preview-Update-195.4.190.exe` — `d9c36cb38540b81be84683fd175145dfcfeeac7ef60811a8920ba2695e4c472f`
- `NUMBSKULL-POS-Preview-195.4.190.nspupdate` — `1abbcf6d42fe3e4b7dd9ed33572983d5e9999725bcb06de9290e8fd877f37b5a`
