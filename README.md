![Orbit — Your Codex office, animated. Four workers in a city office at dusk.](Orbit-banner.png)

**Orbit turns Codex activity into a little office on your Windows desktop.** See who’s working, who’s finished and where a task was interrupted. Click a desk to read the latest update.

## Try Orbit

1. Open **Releases** and download **Orbit-v0.1.0-Windows-x64.zip** under Assets.
2. Choose **Extract All** and keep the extracted folder together.
3. Open **Orbit.exe** and choose **Preview with sample workers**.

**Windows 11 x64** · Microsoft Edge WebView2 Evergreen Runtime · .NET Framework 4.8 or later

Orbit runs in its own window. **You don’t need the Edge browser**, and you can keep Chrome or any other default browser. Windows 11 normally includes both runtimes. If WebView2 is missing, install the [Evergreen Standalone Installer for x64 from Microsoft](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section) and reopen Orbit.

No Orbit installer or separate Python download is required. The executable is unsigned, so Windows may display a warning. Only run software you trust.

## From the whole team to one desk

![The sample office switches from a sunset skyline to an aquarium, then zooms in on the lead worker’s activity.](office.gif)

*Office focus with the sample team. Switch scenery in Customize, then select a worker to see their updates.*

## Make it yours

- **Office focus** fills the app window. Drag the top grip to move it, then hover or press Tab to reveal the controls.
- **Worker bubbles** show short updates at each desk. Open the side feed when you want more detail.
- **Customize** lets you change the scenery, workers and motion while watching the office update.
- **Usage and effort** show what Codex reports. Some values may be unavailable, and task labels are estimates.

![Orbit’s dashboard with four sample robots, their status cards, a task summary and the activity feed.](Sample-office.png)

*The full dashboard with sample activity. Progress and usage depend on the data available for each session.*

## Connect your own Codex

Preview works without a Codex account. Live activity comes from Codex hooks only. Ordinary ChatGPT and Claude conversations do not appear. For live activity, choose a permanent location for the folder first. Start a compatible Windows version of Codex, choose **Connect to Codex** in Orbit, then restart Codex. Review the [hook commands](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks) and verify they point to your copy of Orbit.exe. Open the live office and start a new turn.

## Privacy and removal

Connecting adds seven user-level hooks and backs up an existing hooks.json. While connected, Orbit can process prompts and tool inputs even when the window is closed. The receiver saves activity summaries instead of raw prompts and commands. Local data can include chat titles, IDs, folder names, usage, notes and pictures. Titles may contain prompt text. Keep **%LOCALAPPDATA%\OrbitPortable** private.

To stop collection, choose **Disconnect this copy** before moving or removing Orbit, then restart Codex. See **READ ME FIRST.txt** inside the download for data removal and troubleshooting.

Orbit is an independent project and is not affiliated with OpenAI.
