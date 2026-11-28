<p align="center">
  <b>🇬🇧 English</b> · <a href="SECURITY.tr.md">🇹🇷 Türkçe</a>
</p>

# 🔒 Privacy & security

This page explains clearly what information Arcana uses, what stays on your PC and what goes online.
In short: **Arcana doesn't track you.** No ads, no account, and no usage statistics (telemetry) are collected.
If something goes online, it's either needed for a feature to work or you chose to send it.

## 💻 What stays on your PC

This information is never sent anywhere; it only lives in the `%AppData%\Arcana` folder:

| What | Why |
|---|---|
| Your settings (`config.json`) | Style, theme, pinned apps, the city you chose, your game records |
| Log file (`arcana.log`) | To see what went wrong when there's a problem |
| Error records (`hatalar` folder) | Your recent errors, **anonymized** |
| Your AI keys | Stored with encryption tied to your Windows account (DPAPI); another user or PC can't read them |

What you see on the dock (open windows, window previews, the song playing, tray icons, battery and brightness)
is read live from Windows and is **never saved or sent anywhere.**

## 🌐 What goes online

| When | Where | What is sent |
|---|---|---|
| On every start (can be turned off) | GitHub | Checks whether there's a new version. No personal data is sent. |
| On every start | GitHub | Reads the website address (`site.json`). |
| If weather is on | [Open-Meteo](https://open-meteo.com) | The city you chose or your location's coordinates. If you use "Find my location", your location is read from Windows **with your permission**. |
| If you use the AI assistant | The provider you chose (Anthropic, Google, xAI or OpenAI) | Your question and your own key. The key only goes to that provider. |
| If you choose "Send to leaderboard" | The Arcana website | The nickname you typed, your score and the Arcana version. |
| If you send the "Report a bug" form | The Arcana website and the developer's Discord channel | What you wrote, your contact info if you add it, and a system summary if you choose to include it. |
| If you choose "Send anonymously" on the error card | The Arcana website and the developer's Discord channel | Only the type of error, where in the code it happened, and the Arcana and Windows versions. |

### 🐞 How are error reports anonymized?

When an error happens, Arcana **asks you first.** With the "What will be sent?" link you can see the full text
that would be sent. Before sending, these are removed automatically:

- Your Windows user name and your computer's name
- File and folder paths (only the file name is kept)
- E-mail addresses and IP addresses
- Extra information in links

You can turn this off, turn it on, or choose "send without asking" anytime in **Settings › Debugging**.

## 🗄️ What's stored on the server?

The website ([arcanadock.com](https://arcanadock.com)) and its database run on Vercel and Neon,
in the USA. What's stored:

- Your account, if you create one: your username and your password, stored only as a one-way hash (no e-mail)
- Topics and replies you post in the community forum
- **Match & play** chats: guest chats and chats you don't save are deleted after **1 day**; chats you save are deleted after **90 days**. Guest identities are deleted after 2 days. If a chat is reported, its last 30 messages go to the admin for review.
- What you write on the requests & ideas board, and your votes
- Your nickname and score on the leaderboard
- Error reports you send

**Your IP address isn't stored.** To prevent spam and stop the same person from voting twice, your IP address and
browser information are turned into a **one-way** code with a secret key. Your IP address can't be recovered from
this code.

The website uses no tracking or advertising cookies. If you create an account or chat as a guest, a single session cookie is used.
Your language choice and your votes are only stored in your own browser. For the "on the site now" count, your browser makes up a random number; the server keeps only that number and when it was last seen, and deletes it within a day. Fonts
are loaded from Google Fonts.

## 🧹 Deleting your data

- **From your PC:** close Arcana, then delete `Arcana.exe` and the `%AppData%\Arcana` folder. That's all.
- **From the server:** send us your nickname, your request or your error report number on
  [Discord](https://discord.gg/s8wB5ft3P) and we'll delete it.

## 🛡️ Security

- Only download Arcana **from this GitHub page or the [official website](https://arcanadock.com)**.
  Files downloaded from anywhere else may have been changed.
- Every release includes an `Arcana.exe.sha256` file. You can check that your download wasn't changed like this;
  the code you get should match the one on the release page:

  ```powershell
  Get-FileHash .\Arcana.exe -Algorithm SHA256
  ```

- Arcana isn't digitally signed yet, so Windows may warn about an "unknown publisher":
  choose **More info › Run anyway**.
- Updates are only downloaded from this GitHub page.

### Reporting a vulnerability

If you find a security vulnerability, please don't share it publicly. Send the developer a **direct message** on
[Discord](https://discord.gg/s8wB5ft3P) and we'll look at it and fix it as soon as possible. Thank you! 💜
