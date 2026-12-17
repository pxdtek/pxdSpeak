# pxd Speak privacy policy

_Last updated: 16 December 2026_

pxd Speak reads text aloud on your PC. It is made by pxd (pxdtek.com).

## What pxd Speak collects
**Nothing on its own.** There is no account, no analytics, no tracking and no advertising. The text you read, the files
you open and the audio pxd Speak makes never leave your PC. The only thing it ever sends about you is a message you
choose to send with Send feedback (below).

## Send feedback
Only when you use Send feedback (Settings tab or tray menu) and press Send, pxd Speak sends pxd support at pxdtek.com:
what you wrote, your name and email if you filled them in, the app's name and version, your Windows version, and a random
number made on your PC that groups your own tickets. The app's diagnostic info (its version, system details and
settings, with keys and passwords hidden) goes too only if you leave that box ticked, and you can read it first. Your
internet address is used to stop abuse. It's kept to answer you and isn't shared or sold. To have a ticket deleted, ask
on its page.

## What stays on your PC
- **Settings** (voice, speed, hotkeys, the text on the Read tab): `%APPDATA%\pxdSpeak\settings.json`.
- **Voices** you download: `%LOCALAPPDATA%\pxdSpeak\Voices`. Delete them in the app (Voices tab) or by uninstalling.
- In the Microsoft Store version Windows keeps these in the app's own storage, and removes them when you uninstall.
- If you choose "Advanced: load it unpacked" for the browser extension, a copy of the extension is put in
  `Documents\pxd Speak\BrowserExtension`.

## What pxd Speak downloads
Only when you click a download button: voice files from the sherpa-onnx project's public release on GitHub
(`github.com/k2-fsa/sherpa-onnx/releases`). GitHub sees an ordinary file download from your IP address, as with any
website; pxd Speak sends nothing else with it.

## The browser extension
The optional pxd Speak extension for Edge and Chrome reads the text you select on a page and sends it only to the pxd
Speak app on the same PC (over `127.0.0.1`, which never leaves the computer). See [extension-privacy.md](extension-privacy.md).

## Reading selected text
When you press the read hotkey, pxd Speak copies the selection in the app in front, reads it, and puts your clipboard
back. The copied text is kept out of Windows clipboard history and is not saved.

## Purchases
pxd Speak Pro is sold through the Microsoft Store. Microsoft handles the payment; pxd never sees your payment details.
The app only asks the Store whether this Microsoft account owns the add-on. Microsoft's privacy statement:
https://privacy.microsoft.com/privacystatement

## Children
pxd Speak collects no data from anyone, including children, except what someone chooses to send with Send feedback.

## Contact
Questions: open an issue at https://github.com/pxdtek/pxdSpeak/issues
