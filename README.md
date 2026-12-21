<img src="Resources/Icon@2x.png" width="128" alt="WhatsApp-Zero ikonu">

# WhatsApp-Zero

![İOS](https://img.shields.io/badge/İOS-6%2B-black?logo=apple)
![Diller](https://img.shields.io/badge/diller-English+7%20%7C%20T%C3%BCrk%C3%A7e-green)



An unofficial, fully on-device **WhatsApp multi-device companion client** for old iPhones and iPod touches, written in Objective-C with Theos
(armv7 + arm64, deployment target iOS 6.0). It links to your account like WhatsApp Web / "Linked devices" (scan a QR code with your phone).
One app, two looks: the classic iOS 6 interface on iOS 6, a modern flat WhatsApp-style interface on iOS 7 and newer (switch in Settings).

**Version 1.1.4**

> **Unofficial.** WhatsApp Zero is not affiliated with, endorsed by or connected to WhatsApp LLC or Meta Platforms, Inc.
> WhatsApp is a trademark of its owners. Using unofficial apps may go against the WhatsApp Terms of Service and your account could be limited.
> Calls especially: test them only with a second number. **Use at your own risk.**

## Features
- Chats and groups, replies, reactions (customizable tray), polls (create and vote), photos, videos, albums, voice notes (hold the mic to record), location, contacts, documents
- Multi-line message box that grows while you type, drafts, scheduled messages, disappearing messages, edit sent messages, search in chat, starred messages
- Stickers: receive (always auto-downloaded), send, create your own, Recent / Favorites tray with manage mode (Recent holds only the ones you used)
- Message translation, statuses (photo / video), linked-device list, storage manager
- **Voice calls**: two-way audio over WhatsApp's relay (SRTP) with the **MLow** codec; incoming calls are answered in the app, **outgoing 1:1 voice calls are experimental** (call button in the chat header)
- Notifications: in-app banner, custom ringtone, in-app sound on/off, background keep-alive; optional jailbreak helper `whatszerod` (launchd daemon), a separate package in `Daemon/` that works with any install method of the app
- Privacy: 4-digit app lock (Touch ID on iOS 8+), hide content in notifications, do not announce online presence, iOS file protection
- 8 interface languages that follow the device language (tr, en, it, de, es, fr, pt, ru)



## Not done yet
- Video calls and group calls (not implemented), GIF search, push notifications through Apple (not possible for companion clients; delivery depends on the background connection).
- Many parts were built without a compiler or a real device in the loop, so expect rough edges; please report bugs with the Settings → Diagnostics log.

## Privacy
Messages and encryption keys stay on the device (Keychain + app Documents) and are only sent to WhatsApp's servers.
Nothing is sent to any other server. The connection log stays on the device unless you copy and share it.

## Install
Jailbroken iOS 6+ device. Install the `.deb`, open the app, tap "Agree and Continue" and scan the QR code from
WhatsApp on your phone: Settings → Linked devices → Link a device. To update the device name shown on the phone, unlink and link again.

## License
The MLow voice codec files (`WAMLow*.c`, `WAMLow.h`) are ported from [meowcaller](https://github.com/purpshell/meowcaller) (MIT, Copyright (c) 2026 Rajeh Taher); the MIT notice is kept in `NOTICE` and in each file.

## Credits
Original WALegacy by **AndyOldTech**. WhatsApp Zero changes by u/lynxwrynl, developed with the assistance of **Claude**, an AI assistant by Anthropic.
MLow codec port based on meowcaller by Rajeh Taher. Thanks to everyone testing and sharing feedback.
