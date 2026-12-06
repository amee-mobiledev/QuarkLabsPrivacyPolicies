# Privacy Policy — Remora Connect

Effective date: December 5, 2026

## Overview

Remora Connect ("the app") is a Windows app, published by QuarkLabs, for viewing and controlling another computer (such as a Mac with Screen Sharing turned on) over the VNC protocol. This policy describes what information the app handles, where it is stored, and where it goes.

**Summary: the app has no server or backend of its own, no account, no ads and no analytics. It connects only to the computers you choose, and anything it remembers is stored on your own PC. We never receive any of your information.**

## Information stored on your PC

To let you reconnect quickly, the app saves the following in a settings file on your PC (`%AppData%\Remora\settings.json`):
- The addresses and port numbers of computers you have connected to.
- The user names you used for them.
- Your passwords, **only** if you tick "Remember password on this PC". Saved passwords are encrypted with Windows Data Protection (DPAPI), so only your Windows user account on that PC can read them.
- Display preferences, such as "Fit to window" and "Ctrl = ⌘".

This file is **never transmitted to us or to any third party**.

## Information sent over the network

When you connect, the app talks directly to the computer whose address you entered, and to nothing else. It sends:
- Your user name and password, to log in to that computer.
- Your keyboard and mouse input, to control that computer.

It receives that computer's screen image and pointer shape, and shows them only in the app window. None of this passes through servers run by QuarkLabs; we never see it.

## Information we do not collect

We do not collect analytics, use advertising, use crash-reporting services, check for updates, or share any data with third parties. Apart from the computer you connect to, the app only asks Windows for its Microsoft Store licence (to know whether the free trial is running or the app has been bought).

The app is distributed through the Microsoft Store, which handles the free trial and purchases; we never receive your payment details. Microsoft may collect information about downloads, purchases and app crashes under the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement), and may share anonymous, combined statistics (such as install counts and crash reports) with us as the publisher. We use these only to improve the app.

## Data security

When you log in with a macOS user name and password, the password is encrypted before it is sent. A VNC password is never sent as text (a challenge–response check is used instead). Passwords you choose to save are encrypted on your PC with Windows DPAPI.

The rest of a VNC session, including the screen image and your keystrokes, is **not encrypted** on the network, as with most VNC apps. Please use Remora Connect only on networks you trust, or over a VPN such as Tailscale, and do not open the remote computer's screen sharing port (5900) to the internet. The app shows this reminder on its connect screen.

## Data retention and deletion

Saved connections remain on your PC until you delete them. You can remove a saved computer at any time with the ✕ next to it in the app's address list. Uninstalling the app normally removes this data too; you can also delete the `%AppData%\Remora` folder yourself.

## Children's privacy

Remora Connect is not directed at children under 13. We do not knowingly collect personal information from children under 13. If you believe a child has provided us information in a way not described here, contact us using the details below and we will address it.

## Changes to this policy

We may update this policy from time to time. Changes will be posted on this page with an updated effective date.

## Contact

Questions about this policy can be sent to: **amee.gajjar.dev@outlook.com**
