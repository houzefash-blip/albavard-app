<p align="center"><img src="images/banniere-en.webp" width="100%" alt="Albavard: you talk, I type. A pixel-art sailor albatross holds out a microphone in front of the sea."></p>

<h1 align="center">Albavard</h1>

<p align="center"><a href="README.md">Français</a> | <b>English</b></p>

<p align="center">Hold two keys, talk, let go: the text is typed where your cursor is, in all your apps.<br>Free, no account, and your voice stays on your computer.</p>

## Download

| | Windows | Mac |
|---|---|---|
| **File** | [**Download**](https://github.com/houzefash-blip/albavard-app/releases/download/v1.6.0/Albavard-Installation.exe)<br>Version 1.6.0, 18 MB | [**Download**](https://github.com/houzefash-blip/albavard-app/releases/download/v1.6.0/Albavard.dmg)<br>Version 1.6.0, 20 MB |
| **You need** | Windows 10 or 11, 64-bit | Apple chip (M1 or later), macOS 14 or later |
| **Free space** | 2 GB | 2 GB |
| **Dictate** | Hold <kbd>Ctrl</kbd> + <kbd>Windows</kbd> | Hold <kbd>Control</kbd> + <kbd>Command</kbd> |
| **Call the handybird** | <kbd>Windows</kbd> + <kbd>Alt</kbd>, a quick press | <kbd>Option</kbd> + <kbd>Command</kbd>, a quick press |

On first launch, Albavard downloads its voice model (516 MB). After that, dictation works offline.

## What it does

<table>
<tr>
<td width="50%"><img src="images/dictee.gif" width="100%" alt="The sailor albatross dances with its microphone"></td>
<td width="50%"><img src="images/bosseur-en.gif" width="100%" alt="The albatross in a hard hat swings a hammer"></td>
</tr>
<tr>
<td valign="top"><b>It types what you say.</b><br>It removes the "ums" and repeated words, writes numbers as digits and learns the names you give it.</td>
<td valign="top"><b>It acts when you ask.</b><br>"Open YouTube", "set a ten-minute timer", "tidy my desktop". It drafts your emails and messages, but you are the one who sends them. It never pays for anything.</td>
</tr>
</table>

<p align="center"><img src="images/accueil-en.png" width="80%" alt="Albavard's home window"></p>

## Install

<details>
<summary><b>On Windows</b></summary>

1. Open `Albavard-Installation.exe`. If your browser hesitates to download it, choose "Keep".
2. Windows shows "Windows protected your PC": the app doesn't have the paid signature it expects. Click "More info", then "Run anyway".
3. Choose English or Français in the small window, then "OK". Next, click "Install", then "Finish".
4. Enter your first and last name, test your microphone, and give it time to download its voice model.

No "Run anyway" button? "Smart App Control" is active on your PC. It blocks apps without a paid signature, so Albavard can't be installed there.

</details>

<details>
<summary><b>On Mac</b></summary>

1. Open `Albavard.dmg` and drag the albatross to Applications.
2. Open Albavard. Your Mac refuses the first time: the app doesn't have Apple's paid approval. Click "Done", not "Move to Trash".
3. In System Settings, "Privacy & Security", at the very bottom, click "Open Anyway", then enter your Mac password.
4. Albavard opens: click "English" or "Français".
5. Allow the microphone, then accessibility, which lets it see the two keys and type for you.
6. From macOS 27.3, this happens on the "System & App Protection Override" page: click "+", choose Albavard, then "Override System Protections", and accept the warnings.

</details>

## Your voice and your data

Your voice is transcribed on your computer and isn't sent to anyone. No usage tracking, no error reports.

Albavard contacts three sites itself, which see your IP address as with any visit:

| Site | When | What it receives |
|---|---|---|
| GitHub | Once, on first launch | Nothing: Albavard downloads its voice model from there |
| YouTube | When you ask for a video or music | The words you searched for |
| Open-Meteo | When you ask for the weather | The city you gave |

Everything else opens in your browser or your apps, with your own accounts: Google, Maps, Claude, ChatGPT, WhatsApp, mail or calendar then receive the words you said, or the text you selected if you ask to look it up, translate it or fix it.

Your settings, words, notes, reminders and dictation history stay on your computer. You can turn the history off; on Windows, it is encrypted. The sound of your voice is never kept. On some Windows PCs, Albavard wakes the microphone for about a second at startup and when you come back, so it doesn't miss your first word. That sound is discarded immediately.

## Terms and licences

Personal, free project, provided as is, without warranty. This repository contains the installers, not the app's source code.

Albavard relies on [Cohere Transcribe 2 Nano](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) and sherpa-onnx (Apache 2.0), ONNX Runtime and Silero VAD (MIT), [Slint](https://slint.dev), the Schibsted Grotesk font (OFL 1.1), [Phosphor](https://phosphoricons.com) icons (MIT) and wordfreq (CC BY-SA 4.0). Forecasts come from [Open-Meteo](https://open-meteo.com) (CC BY 4.0). The full list is in the app.

Windows is a trademark of Microsoft. Mac and macOS are trademarks of Apple. Albavard is not affiliated with or endorsed by these companies.

<p align="center">New versions are announced on X: <a href="https://x.com/HOUZEFA_sh">@HOUZEFA_sh</a></p>
