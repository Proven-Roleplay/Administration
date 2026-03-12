# Windows RDP Session Lock & Sleep Issue Guide
## Preventing Account Locks When a Remote Desktop Host Goes to Sleep

When a Windows machine hosting services such as FiveM, Rust, or other server software goes to sleep, Windows locks the active user session. When reconnecting through Remote Desktop Protocol (RDP), the system resumes the session at the lock screen.

This can interrupt services, automation scripts, watchdog systems, and remote administration.

This guide explains how to configure Windows so remote sessions remain accessible and services remain uninterrupted.

---

## 1. Disable System Sleep (Recommended for Servers)

If the machine is acting as a server, it should never enter sleep mode.

Sleep interrupts running services and can cause server crashes, failed reconnects, and watchdog loops.

### Steps

Open:

`Control Panel -> Hardware and Sound -> Power Options`

Click:

`Change plan settings`

Set the following:

| Setting | Value |
|---|---|
| Turn off display | Optional |
| Put the computer to sleep | Never |

Click:

`Change advanced power settings`

Expand **Sleep** and configure:

| Setting | Value |
|---|---|
| Sleep After | Never |
| Hibernate After | Never |
| Allow Hybrid Sleep | Off |

Click **Apply** and **OK**.

---

## 2. Disable Lock on Wake

If sleep must remain enabled, Windows can be configured to not require login after waking.

Open:

`Settings -> Accounts -> Sign-in options`

Find:

`Require sign-in`

Set it to:

`Never`

This prevents Windows from locking the session after waking from sleep.

---

## 3. Disable Automatic Screen Lock Through Group Policy

For systems used as servers or remote hosts, the inactivity lock policy can be disabled.

Press:

`Win + R`

Run:

`gpedit.msc`

Navigate to:

`Computer Configuration -> Windows Settings -> Security Settings -> Local Policies -> Security Options`

Locate:

`Interactive logon: Machine inactivity limit`

Set the value to:

`0`

This disables automatic inactivity-based locking.

---

## 4. Disable Screen Saver Lock

Still in Group Policy Editor, navigate to:

`Computer Configuration -> Administrative Templates -> Control Panel -> Personalization`

Disable the following policies:

- `Enable screen saver`
- `Password protect the screen saver`

This prevents a screen saver from locking the session.

---

## 5. Prevent RDP From Ending or Locking Sessions

RDP can end or lock sessions when disconnected depending on policy settings.

Open Group Policy Editor and navigate to:

`Computer Configuration -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Session Time Limits`

Set the following:

| Policy | Value |
|---|---|
| Set time limit for disconnected sessions | Disabled |
| End session when time limits are reached | Disabled |

This helps keep the session alive after disconnecting from RDP.

---

## 6. Recommended Configuration for Dedicated Servers

For systems hosting services such as:

- FiveM
- Rust
- Web servers
- Discord bots
- automation or watchdog scripts

Use the following settings:

| Setting | Value |
|---|---|
| System Sleep | Disabled |
| Hibernate | Disabled |
| Screen Lock | Disabled |
| RDP Session Timeout | Disabled |

This makes the machine behave more like a dedicated host than a desktop workstation.

---

## 7. Additional Power Stability Settings

Open **Advanced Power Settings** and configure the following:

### USB Settings

`USB selective suspend setting -> Disabled`

### PCI Express

`Link State Power Management -> Off`

These settings prevent Windows from powering down devices that may be used by services, storage, or network interfaces.

---

## Summary

To prevent RDP session lock issues:

1. Disable system sleep
2. Disable login requirement after wake
3. Disable screen saver lock policies
4. Disable RDP session timeout limits

This configuration helps ensure remote administration works correctly and prevents interruptions to running services.

---

## Quick Export to PDF

### Option 1: VS Code

1. Create a file named `rdp-session-fix.md`
2. Paste this Markdown into the file
3. Install the **Markdown PDF** extension
4. Right-click the file and choose **Export to PDF**

### Option 2: Dillinger

1. Open Dillinger in your browser
2. Paste this Markdown in
3. Use **Export** -> **PDF**

### Option 3: Typora

1. Paste this into Typora
2. Use **File** -> **Export** -> **PDF**