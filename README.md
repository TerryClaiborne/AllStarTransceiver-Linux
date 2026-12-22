# AllStar Transceiver for Linux

**Version 1.0.2.0 · Linux desktop · 64-bit AMD64 (x86-64)**  

AllStar Transceiver connects your Linux desktop to the AllStarLink network. It supports Web Transceiver with App Authentication, Direct IAX2 and Node Mode, Hold/Toggle/VOX PTT, two-way audio, Favorites, local voice notifications and secure remembered credentials. The complete operating guide is also available from the application's **Help** button.

<p align="center"><strong><a href="https://github.com/TerryClaiborne/AllStarTransceiver-Linux/releases/download/v1.0.2.0/allstar-transceiver_1.0.2.0-5_amd64.deb">Download the Linux .deb (64-bit)</a></strong></p>

<p align="center"><a href="https://github.com/TerryClaiborne/AllStarTransceiver-Linux/releases/download/v1.0.2.0/SHA256SUMS">Download SHA256SUMS</a> · <a href="https://github.com/TerryClaiborne/AllStarTransceiver-Linux/releases/latest">View the latest release and release notes</a></p>

## Interface previews

The following images show the Windows edition's interface for reference. The Linux edition uses the same core interface; desktop decoration and platform-specific settings may differ.

<p align="center"><a href="screenshot.png"><img src="screenshot.png" alt="AllStar Transceiver dark interface (Windows preview)" width="850"></a></p>
<p align="center"><em>Dark interface — Windows preview</em></p>

<p align="center"><a href="screenshot-light.png"><img src="screenshot-light.png" alt="AllStar Transceiver light interface (Windows preview)" width="850"></a></p>
<p align="center"><em>Light interface — Windows preview</em></p>

## Download and install

Download [allstar-transceiver_1.0.2.0-5_amd64.deb](https://github.com/TerryClaiborne/AllStarTransceiver-Linux/releases/download/v1.0.2.0/allstar-transceiver_1.0.2.0-5_amd64.deb) and [SHA256SUMS](https://github.com/TerryClaiborne/AllStarTransceiver-Linux/releases/download/v1.0.2.0/SHA256SUMS) directly into your Downloads folder. Check the download before installing:

```bash
cd "$HOME/Downloads"
sha256sum -c SHA256SUMS
```

Install the package using APT (an internet connection and enabled distribution package repositories are required for missing dependencies):

```bash
sudo apt update
sudo apt install "$HOME/Downloads/allstar-transceiver_1.0.2.0-5_amd64.deb"
```

Open **AllStar Transceiver** in the desktop application menu, or run `allstar-transceiver` from a terminal as your normal desktop user. Do not run the radio application as root.

## Compatibility

- Target: Linux Mint 22.3 Cinnamon, 64-bit (AMD64/x86-64); the native application has been tested on this platform.
- Ubuntu 24.04-based desktop distributions are potential targets, but do not assume compatibility until tested. Debian 13, ARM64 and other distributions are not certified by this release test.
- Runtime dependencies are installed by APT. No compiler, development Qt installation, source code or build tools are required.
- A working desktop audio session and microphone/speaker, a network connection, and the appropriate AllStarLink credentials are required. Remembered credentials require an available, unlocked desktop Secret Service keyring. Local voice alerts use Speech Dispatcher.

## Update or remove

Close the running application before installing an updated `.deb`. Download and verify the newer release and use `sudo apt install` with its actual downloaded path. GitHub downloads do not automatically create an APT repository. Normal package updates are designed to retain personal settings, Favorites and keyring credentials.

```bash
sudo apt remove allstar-transceiver
```

Removing the package leaves personal settings and credentials separate from the package. If you want to forget passwords, turn off Remember passwords and save before removing the application. Back up your Favorites before deleting any personal data. Never remove a shared desktop keyring to uninstall this application. If credentials appear blank after automatic login, see the remembered-password troubleshooting section below before changing or reentering credentials.

## Audio troubleshooting

Check the application's selected audio devices and desktop sound settings. If initial speech or receive audio breaks up after an idle period, investigate audio device suspension or virtual sound hardware. This package does not change PipeWire, WirePlumber or host settings. No machine-specific workaround is installed automatically.

## Ownership and dependencies

AllStar Transceiver is created by KC3KMV and distributed here as a compiled application. Its proprietary application source is not included. The application dynamically uses distribution-provided Qt and libsecret libraries; Speech Dispatcher is a separate installed program. See `THIRD-PARTY-NOTICES.txt` and installed documentation under `/usr/share/doc/allstar-transceiver/` for dependency information. See [LICENSE](LICENSE) for the author's proprietary license. The author authorizes downloading, installing and running the official binary release for its intended use. The proprietary LICENSE applies to the application, not the separately licensed system libraries. Notwithstanding that LICENSE, users may modify or replace the LGPL-covered libraries and reverse engineer the combined application for debugging those library modifications to the extent permitted by the applicable LGPL licenses. No additional restriction is imposed on those library rights.

---

# Operating guide

The following operating instructions are taken from the embedded Linux Help guide. The package installation commands above are the distribution-specific supplement.

# 1. Start Here

Before your first connection:

1. Open **Settings**.
2. Under **General**, enter your amateur-radio callsign.
3. Set up the connection mode you want to use:
   - **WT**
   - **IAX2**
   - **NM**
4. Under **Audio Devices**, choose your microphone and speaker or headset.
5. Click **Save**.
6. On the main window, enter the **Destination Node**.
7. Choose the connection mode.
8. Click **Connect**.

The most important thing to remember is that the three modes use different passwords.

---

# 2. Which Mode Should I Use?

## WT - Web Transceiver

Use **WT** when you want to connect using your normal **AllStarLink website account** through **AllStarLink App Authentication (AA)**.

AA replaces the legacy Web Transceiver authentication method. You still use your normal AllStarLink callsign and website/account password.

### App Authentication

**AllStar Transceiver 1.0.2.0 uses the production AllStarLink App Authentication system for WT connections.**

When you connect in WT mode, AllStar Transceiver securely requests a fresh one-time authentication token from AllStarLink. The token is used for that connection and is not reused.

Your AllStarLink login does **not** change. Continue using your normal AllStarLink callsign and website/account password in WT mode.



You need:

- your callsign;
- your AllStarLink website/account password.

You do **not** use:

- an AllStar Node Password;
- a Direct IAX secret.

WT is the **blue** mode.

If you are unsure where to start and you normally sign in to the AllStarLink website, WT is usually the simplest mode to understand.

---

## IAX2 - Direct IAX2 / IAXRpt

Use **IAX2** when the owner of a destination node has given you a special Direct IAX login.

You need:

- the destination node number;
- the IAX username;
- the IAX secret;
- your callsign.

The IAX username and secret belong to the destination node for which they were created.

You do **not** use:

- your AllStarLink website password;
- your own AllStar Node Password.

IAX2 is the **brown** mode.

---

## NM - Node Mode

Use **NM** when you own an AllStar node and want AllStar Transceiver to connect using that node as your identity.

You need:

- one of your own AllStar node numbers;
- that node's AllStarLink Node Password;
- your callsign.

NM is the **green** mode.

The node you choose to **Register As** is your identity. The **Destination Node** is the different node you want to reach.

---

# 3. Set Up WT

Open:

**Settings -> Connection -> Web Transceiver**

## What to enter

Make sure your callsign is entered under **General**.

Then enter:

**AllStarLink website/account password**

Enter the same password again under:

**Re-enter website/account password**

The two entries must match.

## Remember passwords

The option:

**Remember passwords and IAX secrets on this device**

controls whether the password is saved for later. On Linux, remembered passwords and IAX secrets are stored in the desktop Secret Service keyring, not as plaintext in application settings. The keyring must be available and unlocked; follow any desktop keyring prompt. Turning this option off and saving removes remembered credentials.

The two password boxes must still match even when Remember is turned off.

## Connect with WT

Return to the main window.

1. Enter the **Destination Node**.
2. Choose **WT**.
3. Click **Connect**.

AllStar Transceiver will use your AllStarLink website account to prepare the connection.

---

# 4. Set Up IAX2

Open:

**Settings -> Connection -> Direct IAX2 / IAXRpt**

AllStar Transceiver can save more than one Direct IAX login.

Each login should be saved for the node it belongs to.

## Add an IAX login

Click:

**Add Direct IAX Login**

Enter:

1. the destination AllStar node number;
2. the IAX username supplied by the node owner.

Then enter:

**IAX secret for this saved login**

and enter the same secret again under:

**Re-enter IAX secret**

The two entries must match.

## Automatic lookup

Normally leave this turned on:

**Use automatic AllStarLink IAX host/port lookup (recommended)**

This lets AllStar Transceiver find the current network address and port for the destination node automatically.

You normally do **not** need to enter a server address or port yourself.

Use the manual destination settings only when the node owner has specifically given you different information to use.

## One login belongs to one destination

If you save an IAX login for node 12345, use that saved login when connecting to node 12345.

Do not use it as a general password for unrelated nodes.

## Connect with IAX2

Return to the main window.

1. Enter the Destination Node that belongs to the saved IAX login.
2. Choose **IAX2**.
3. Choose the correct **Saved IAX Login**.
4. Click **Connect**.

---

# 5. Set Up NM - Node Mode

Open:

**Settings -> Connection -> Node Mode**

Node Mode uses one of your own AllStar nodes as the identity AllStar Transceiver registers as.

The physical AllStar node selected under **Register As** does not need to be online. AllStar Transceiver performs the Node Mode registration itself using that node number and its AllStarLink Node Password.

## Add one of your nodes

Click:

**Add Node**

Enter the AllStar node number that you own.

Then enter:

**AllStarLink Node Password**

Enter the same password again under:

**Re-enter Node Password**

The two entries must match.

You can save more than one owned node.

## Connect with Node Mode

Return to the main window.

1. Enter the **Destination Node** you want to reach.
2. Choose **NM**.
3. Under **Register As**, choose the AllStar node you own.
4. Click **Connect**.

The Destination Node cannot be the same node you selected under Register As.

For example:

- Register As: your node 11111
- Destination Node: node 22222

That tells AllStar Transceiver to use 11111 as your identity while connecting to 22222.

---

# 6. Main Window

After the three modes are configured, most normal operation happens on the main window. The window opens centered and adapts to the available screen space. You can resize it; when smaller, scroll the main window to reach controls that do not fit.

## Destination Node

Enter the AllStar node you want to reach.

## NM / WT / IAX2

Choose how AllStar Transceiver should make this connection:

- **NM** - green
- **WT** - blue
- **IAX2** - brown

## Connect

Starts the connection.

## Disconnect

Ends the active connection.

## Your Connection

Shows the current session.

It can show:

- Online;
- Offline;
- Connection Lost;
- destination node;
- active connection mode;
- session time;
- transmitting or idle state.

---

# 7. Push To Talk

AllStar Transceiver has three ways to control PTT.

## Hold PTT

Press and hold the PTT button while talking.

Release it when finished.

## Click On / Off (Toggle)

Click PTT once or press Space once while AllStar Transceiver has focus to transmit. Click PTT or press Space again to stop.

**Safety:** Minimizing the window or switching to another application stops transmission. Receiving audio continues while the connection remains active. Returning to AllStar Transceiver does not automatically rekey the microphone; press PTT deliberately to transmit again.

Keeping a window above other windows does not guarantee keyboard focus. **Never leave the radio keyed unattended.**

## VOX

VOX starts transmitting automatically when your voice reaches the selected level.

VOX settings include:

- sensitivity;
- attack time;
- hang time;
- maximum transmit time.

The PTT button turns red while AllStar Transceiver is transmitting.

The Space bar can also be used for manual PTT when the main AllStar Transceiver window is active and no other window is asking for keyboard input.

---

# 8. Audio

## Receive

Controls how loudly received radio audio is played. **Received audio continues when the window is minimized or another application is active**, as long as the radio connection remains active. Switching windows does not disconnect the session.

A good normal starting point is:

**100%**

## Mic Gain

Controls the level of your transmitted microphone audio. Losing window focus stops transmission; it does not disable receiving audio. Return to the application and deliberately key PTT to transmit again.

A good normal starting point is:

**100%**

## Mic Level

Shows microphone activity only while AllStar Transceiver is actually transmitting.

The meter stays at zero while the transmitter is unkeyed. In VOX mode it remains at zero while VOX is listening, then becomes active when VOX actually keys the transmitter.

## Choose your devices

Open:

**Settings -> Audio Devices**

Choose:

- the microphone you want AllStar Transceiver to use;
- the speaker, headphones, or headset you want to hear.

If you change audio hardware, check these selections again.

---

# 9. Connected Nodes / Stations

While connected, AllStar Transceiver shows the live information available for the destination node.

## Numeric node rows

A numeric AllStar node can be clicked.

Clicking it opens the Add/Edit Favorite window for that node, where you can look up its callsign or open QRZ when a callsign is available.

## Client / Station rows

Some entries are people, clients, or stations rather than numeric AllStar nodes.

These rows are for information only.

They are not clickable Favorite entries.

## Temporary update problem

If the live node information cannot be refreshed for a moment, AllStar Transceiver keeps the last good information and tries again.

The list is cleared when the radio session ends.

---

# 10. Favorites

Favorites save connections you use often.

A Favorite can contain:

- Destination Node;
- callsign;
- location;
- your own description;
- connection mode;
- saved IAX login when needed;
- owned Node Mode identity when needed.

The same destination may be saved more than once if you connect to it in different ways.

## Favorite colors

- **WT** - blue
- **IAX2** - brown
- **NM** - green

## Add Favorite

Click:

**Add Favorite**

You do not have to fill in the main Destination Node box first.

The Favorite window has its own Destination Node field.

## Lookup Node

**Lookup Node** can fill information such as:

- callsign;
- location;
- suggested description.

If you already entered your own description, AllStar Transceiver does not silently replace it.

## Favorite buttons

- **Connect:** Connects using that Favorite.
- **Edit:** Changes its saved information or description.
- **Remove:** Deletes the Favorite.

**QRZ** is in the Add/Edit Favorite window rather than on each Favorites row. It opens the callsign on QRZ when a callsign is available.

Removing a Favorite does **not** delete its saved Direct IAX login or owned Node Mode identity from Settings.

---

# 11. Settings

Settings are arranged from top to bottom as:

1. **General**
2. **Connection**
3. **Passwords**
4. **Audio Devices**
5. **VOX**
6. **Notifications**
7. **About**

## General

Enter your callsign and choose Light or Dark appearance.

## Connection

Set up:

- Web Transceiver;
- Direct IAX2 / IAXRpt;
- Node Mode.

## Passwords

**Remember passwords and IAX secrets on this device** controls whether AllStar Transceiver stores secrets for later use.

Linux uses the desktop Secret Service keyring for remembered passwords and IAX secrets. If the keyring cannot be accessed, credentials are not saved as plaintext. Unlock the keyring, then close and reopen the application before reentering or saving any passwords. Turning Remember off and saving removes remembered credentials.

It does not change which password a connection mode uses.

## Audio Devices

Choose your microphone and speaker or headset.

## VOX

Adjust voice-operated transmitting.

## Notifications

Controls AllStar Transceiver's local spoken notifications. With notifications enabled, IAX2 and NM announce Connected, and all three modes announce Disconnected locally. WT uses the existing node-provided connection announcement, when available. Linux speech uses Speech Dispatcher and the desktop's default audio output. The node-provided WT announcement is received radio audio, not a local notification.

## About

Shows:

- AllStar Transceiver
- Version 1.0.2.0
- By KC3KMV
- Contact: KC3KMV on QRZ

---

# 12. Activity, Help, and Clear

The **Activity** box shows useful messages about what AllStar Transceiver is doing.

## Help

The **Help** button is under Activity on the left.

Click it to open this user guide inside AllStar Transceiver.

The Linux user guide is embedded in the application. It opens directly from Help and does not depend on a separate README.md beside the executable or an internet connection.

## Clear

The **Clear** button is under Activity on the right.

It clears the Activity messages from the screen.

It does not disconnect the radio or erase Settings.

---

# 13. Light and Dark Appearance

Use the **Light** or **Dark** button at the top of the main window.

The same choice is available in Settings.

Scrollbars remain visible in long lists and panels, including Connected Nodes, Favorites, and Settings. When the main window is made small, its own scrollbar lets you reach Activity, Help, and Clear.

---

# 14. The Three Passwords

Do not mix these up.

## WT

Uses:

**AllStarLink website/account password**

## IAX2

Uses:

**IAX username and IAX secret supplied for that destination node**

## NM

Uses:

**AllStarLink Node Password for one of your own nodes**

If a connection will not start, this is one of the first things to check.

---

# 15. Troubleshooting

## Remembered passwords unavailable after automatic login

On Linux Mint and other desktops using an encrypted login keyring, automatic desktop login may leave the keyring locked. Remembered passwords and IAX secrets can then appear blank even though they are still securely stored. AllStar Transceiver preserves existing remembered credentials when the keyring is inaccessible; it does not save them as plaintext.

1. Close AllStar Transceiver without changing the password-retention option or reentering passwords.
2. Unlock your Login keyring with your desktop keyring manager (Passwords and Keys, if installed), or log out of the desktop and log back in manually with your Linux login password.
3. Reopen AllStar Transceiver. Previously saved credentials should return if the keyring is available and the saved item still exists.

If you prefer the login keyring to unlock during normal desktop sign-in, disable automatic login in your operating system's login settings. This is optional; no change to keyring security is required. Do not delete the keyring or set a blank keyring password as a workaround. Only reenter credentials if they are genuinely missing after unlocking and restarting the application.

## WT will not connect

Check:

- your callsign;
- your AllStarLink website/account password;
- both website-password boxes match;
- the Destination Node.

Do not enter a Node Password or Direct IAX secret in the WT password box.

## IAX2 will not connect

Check:

- Destination Node;
- correct saved IAX login;
- IAX username;
- IAX secret;
- both secret boxes match;
- automatic lookup is enabled unless you were specifically told to use manual connection information.

Make sure the selected IAX login belongs to the Destination Node you entered.

## Node Mode will not connect

Check:

- the selected Register As node is one you own;
- its Node Password is correct;
- both Node Password boxes match;
- Destination Node is not the same as the Register As node.

## No transmit audio

Open:

**Settings -> Audio Devices**

Make sure the correct microphone is selected.

Key PTT, speak, and watch the **Mic Level** meter. The meter intentionally stays at zero while the transmitter is unkeyed.

Check Mic Gain.

## No receive audio

Check:

- the selected speaker or headset;
- Receive level;
- Linux desktop speaker/headset volume.

If local speech is silent, check the desktop default output and Speech Dispatcher. If the first part of an announcement breaks up after audio has been idle, check your system audio device and power-saving configuration. This can occur with virtual sound hardware; consult your distribution documentation before changing system audio settings.

## VOX keys too easily

Lower the VOX sensitivity or adjust the VOX settings until normal background sound does not start transmitting.

## VOX does not key easily enough

Increase the VOX sensitivity and speak normally.

The Mic Level meter intentionally remains at zero until VOX actually keys the transmitter, so use the red keyed PTT state as the indication that VOX has triggered.

## AllStar Transceiver says another copy is already running

AllStar Transceiver allows one running copy at a time.

Close the existing AllStar Transceiver window before starting another copy.

## Connection Lost

If an active radio session ends unexpectedly, AllStar Transceiver shows **Connection Lost** instead of pretending the old session is still active.

Reconnect when the network or destination is available again.

---

# 16. Uninstalling

Use your Linux distribution package manager to remove the installed AllStar Transceiver package. Refer to the accompanying installation instructions for the exact package name and commands. Your personal settings and desktop keyring are separate from the installed application. Turn off Remember passwords and save before uninstalling if you want to remove remembered credentials. Back up any Favorites you want to retain.

---

# 17. Final Notes

The easiest way to remember the three modes is:

**WT = your AllStarLink website account through App Authentication (AA)**

**IAX2 = a special Direct IAX login for a destination node**

**NM = one of your own AllStar nodes and its Node Password**

After the correct mode is set up, normal use is simple:

1. choose the Destination Node;
2. choose NM, WT, or IAX2;
3. choose the saved identity when that mode needs one;
4. click Connect;
5. talk using your preferred PTT method;
6. click Disconnect when finished.

---

**By Terry Claiborne (KC3KMV) · Contact: KC3KMV on QRZ**

**Copyright (c) 2026 Terry Claiborne. All Rights Reserved.**
**By KC3KMV**
