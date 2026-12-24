# NUMBSKULL POS v1.0 beta

Windows 64-bit | Build 195.4.183 | Free for testing

**Before you download**  
The Windows apps are unsigned. Windows may show **Unknown publisher**. The POS checks a separate signature on update packages. If antivirus flags a file or the download looks wrong, stop. Keep Windows protection on.

Use a spare PC and made-up records. Keep your normal register running separately. Skip real customer details and payments during this beta.

## New computer

1. [Download Setup](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.183/NUMBSKULL-POS-Preview-Setup-195.4.183.exe) and open it. Allow setup to install Microsoft WebView2 if needed.
2. Open NUMBSKULL POS and create the owner account on the main PC. Keep your recovery details somewhere safe.
3. For one register, choose **Use this PC by itself**. For two, pick **Host a store on this PC** on the main PC under **Host or connect registers**. Choose **Allow new registers** and leave that window open.
4. On the second PC, install Setup, join the same network, choose **Join a store** and select the main PC. Follow the pairing prompts.

## Already on 195.4.182?

Back up first and verify the backup. On the main PC, open **Check for updates** and use the official update source. If you were using private updates, you can [download Update once](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.183/NUMBSKULL-POS-Preview-Update-195.4.183.exe) and run it with POS closed. Keep your existing installation. Earlier versions have no tested direct path for this release.

## Future updates

Finish sales and sign out of the second register. Leave it open with the PIN box empty. On the main PC, open **Check for updates**, then choose **Update host and share** when offered. Standalone users can update directly. Wait for both PCs to restart and check their build numbers. No GitHub account or token is needed.

## Files

[Signed update package](https://github.com/VVretcher/numbskull-pos-downloads/releases/download/preview-195.4.183/NUMBSKULL-POS-Preview-195.4.183.nspupdate) for manual package import. Setup and Update already include it.

SHA-256 checksums

- `NUMBSKULL-POS-Preview-Setup-195.4.183.exe` — `09f72330544e660498639f8b208a1cd46833303ff842612a7751709c83b40ff3`
- `NUMBSKULL-POS-Preview-Update-195.4.183.exe` — `44838f642b0a2e7871a0810d6dd8ff03943d4a0634e687a808c4aa5ca3665422`
- `NUMBSKULL-POS-Preview-195.4.183.nspupdate` — `36717a04a28e56ac6f182cca8904caf308a4ed9980d7109533a235677580642d`
