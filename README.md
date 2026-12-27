![Orbit — Your Codex office, animated. Four workers in a city office at dusk.](Orbit-banner.png)

**Orbit turns Codex activity into an animated Windows office.** See who’s working, finished or interrupted. Click a desk to check in.

## Quick start

1. Download **Orbit-v0.3.0-Windows-x64.zip** from [Releases](https://github.com/Naw7k/orbit-for-codex/releases/latest) and choose **Extract All**.
2. Keep the folder together. Run **Orbit.exe** and choose **Preview with sample workers**. No account needed. To see your own activity, follow Connect to Codex below.

Requires Windows 11 x64, [WebView2 Evergreen Runtime (x64)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section) and .NET Framework 4.8 or later. **Orbit is unsigned**, so Windows may show a warning.

## Office focus

![Changing scenery and opening worker updates in Office focus](office.gif)

## Floating Office

Choose **Office focus → Float** to keep your team above other windows. Use **••• → Move to corner** to park it. Click a bubble for updates or follow the rolling feed.

<img width="1000" height="614" alt="floating-office" src="https://github.com/user-attachments/assets/6e636d3d-25bd-4ea7-b1a0-9ed803742aa4" />

*Sample chats and usage on a simulated desktop.*

- Each desk represents a chat. **+2** means two helpers. Use **•••** to show everyone or switch to **Desks only**.
- Enable **Weekly widget** to see usage even when minimized. A dash means no reading.
- Press **Ctrl + Alt + O** to restore controls after enabling click-through.

<details>
<summary>View dashboard</summary>




![Dashboard with sample activity](Sample-office.png)

</details>

**Customize** changes scenery, workers and motion. Usage depends on Codex data. Task labels are estimates.

**Pictures** shows available Codex image results by worker. **Seen before** means an exact match earlier in that chat. Some previews may be missing.

## Connect to Codex

1. Keep Orbit in a permanent folder. Start Codex for Windows, choose **Connect to Codex** in Orbit, then restart Codex.
2. [Review the hooks](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks) and verify they point to your Orbit.exe. Open the live office and start a new turn.

<details>
  <summary>Privacy</summary>


Orbit backs up an existing `hooks.json` and adds seven user-level hooks. **While connected, Orbit can process prompts and tool inputs even when closed.** It saves activity summaries instead of raw prompts and commands. Chat titles may contain prompt text.

Pictures reads local Codex logs while open. The automatic feed stays in memory. Orbit doesn’t record your desktop. Keep `%LOCALAPPDATA%\OrbitPortable` private. It can contain titles, IDs, folder names, usage, notes and sensitive images.

</details>

<details>
  <summary>Update or remove</summary>


Choose **Disconnect this copy** and restart Codex before moving or deleting Orbit.

- **Update** — Extract the new ZIP into a separate folder and repeat the connection steps. Keep OrbitPortable for history.
- **Remove** — Delete the extracted folder. See **READ ME FIRST.txt** in the ZIP to remove local data.

</details>

Orbit is independent and unaffiliated with OpenAI.
