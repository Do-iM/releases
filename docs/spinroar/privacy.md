---
lang: en
title: Spinroar Privacy Policy
---

# Spinroar Privacy Policy

[한국어](/spinroar/ko/privacy) · **English** · [日本語](/spinroar/ja/privacy) · [繁體中文](/spinroar/zh-Hant/privacy) · [Español](/spinroar/es/privacy) · [Português](/spinroar/pt-BR/privacy) · [Deutsch](/spinroar/de/privacy) · [Français](/spinroar/fr/privacy)

- Effective date: January 12, 2027
- Version: 3

Spinroar ("the game") processes only what it needs to run. It does not ask for sign-up, email, phone number, location or contacts. If you link a Google or Apple account in Settings, we receive the email address, name and profile picture URL that Google or Apple provides.

## 1. What we process and why

| Data | When | Purpose | Where |
|---|---|---|---|
| Anonymous account ID (created automatically) | First launch | Tell players apart, connect matches | Supabase (auth) |
| Linked account information (account identifier, email address, name and profile picture URL provided by Google or Apple) | If you link an account in Settings (optional) | Sign in with the linked account, continue on another device. Email, name and picture URL are received only when provided | Supabase (auth) |
| Public ID (`#` + 6 characters, derived from the account ID) | First launch | Name tag shown to other players | Device, opponents |
| Nickname, number and time of changes | When you change your nickname | Show in matches and matchmaking, rename limit | Supabase (account data) |
| Matchmaking data: account ID, public ID, nickname, league, top power, device time zone | While searching for an opponent | Find an opponent in the same league and a nearby time zone | Supabase Realtime, other players in the same lobby |
| Connection data: IP address, network candidate addresses (ICE) | When a match connects | Direct device-to-device connection (WebRTC) | Opponent, relay (TURN) server |
| In-match game data (inputs, top state) | During a match | Real-time play | Opponent (direct or relayed) |
| Access logs (IP address, time) | When contacting our servers | Running the service, security | Server logs of Supabase and the TURN provider |
| Game progress: parts, currencies, chests, missions, transaction numbers of delivered purchases | While you play (every 10 seconds, after matches) | Saving progress, continuing on another device or after reinstalling | Supabase |
| Error logs: where the error happened and its message, app version, device OS name, count | When an error occurs | Fixing bugs | Supabase |
| Abuse check records: currency or purchase numbers that do not add up | When saved values do not make sense | Preventing abuse | Supabase |
| Purchase records: product, store transaction number, amount, country | When you buy | Delivering items, not delivering the same purchase twice, refunds | Apple / Google, Supabase |
| Usage statistics: match type (1v1, brawl, friendly), whether the opponent was a person, result and forfeits, app version, device type (Android, iOS), language | While you play | Usage analysis. Not stored with your account or IP address; stored with the install number below | Supabase |
| Dates you first used main features: first match, win, friendly match, chest, upgrade and purchase | At first use | Usage analysis. Only the date is stored, with your account and install number | Supabase |
| Install information: a random install number, install source (Google Play install information, links made by the operator), device information (OS version, model, language, time zone), days the game was opened | At first launch, then once on each day you open the game | Analyzing install sources and return visits. We do not read advertising identifiers (Android advertising ID, iOS IDFA) | Supabase |
| Notification data (optional): notification token (the address of the device to notify), record of turning news and night notifications on or off, language, time zone | When you agree to ads (news notifications) in the box alert window or in Settings > Alerts | Send news and event notifications, respect night hours, confirm consent | Supabase; Apple and Google, which deliver the notifications |

Game progress is stored on the server (Supabase), with a copy on the device for when the connection drops. The game therefore needs an internet connection. A guest account exists only on this device, so after deleting the app you cannot continue, even if you install it again. If you link a Google or Apple account in Settings > Account, you can continue on another device or after reinstalling.

### What your opponent can see

- Matches connect devices directly (WebRTC), not through a game server. While connecting, **your IP address may be shared with your opponent's device.** An IP address can reveal an approximate region or your network provider.
- If a direct connection fails, traffic goes through a relay (TURN) server. The relay sees IP addresses, but match data is encrypted (DTLS).
- Your nickname and public ID are visible to your opponent and to other players in the matchmaking lobby.
- Matches are calculated on the players' devices and follow the result of the host player's device.

## 2. Service providers and international transfers

| Recipient | Role | Country | Retention |
|---|---|---|---|
| Supabase, Inc. | Anonymous auth, account data (nickname), matchmaking signals (Realtime), server functions | Republic of Korea (AWS Seoul region). Staff in the US and Singapore may access it for support | Until the account is deleted |
| Cloudflare, Inc. | Relaying match data when a direct connection fails, STUN | The country where the Cloudflare server nearest to you is located (the US, etc.) | Not stored (only while relaying) |
| Apple, Google | App distribution, payments, sign-in with a linked account, delivering notifications | USA and others | Their own policies |
| Google LLC | Delivering notifications on Android (Firebase Cloud Messaging): Device notification token, Firebase installation ID, title and content of the notification | Countries where Google has facilities (the US, etc.) | Notifications: until delivered (28 days at most). Installation ID: deleted within 180 days after 270 days without use or after deletion is requested |

We do not sell data. Only players who agreed to news notifications receive game news and events (advertising) as notifications. The game itself contains no ads and no advertising or analytics SDK from other companies. On Android, notifications are delivered with Google Firebase Cloud Messaging. Usage statistics are stored only on the operator's server (Supabase).

## 3. Retention and deletion

- Anonymous account and nickname: until the account is deleted.
- Linked account information: until you delete your entire account. The operator's apps share one login account.
- Matchmaking data: removed as soon as you leave the lobby (not stored).
- Connection data: not stored by the game after the match.
- Game progress, error logs, abuse check records: until the account is deleted (deleted at once when you delete your account).
- Access logs: 3 months (Protection of Communications Secrets Act of Korea).
- Records of consumer complaints or disputes: 3 years (Korean e-commerce law).
- Usage statistics, first-use dates and install information: 13 months from when they were recorded. When you delete your account, the link to it is removed and only statistics that do not identify you remain.
- Notification data: the notification token is deleted as soon as you turn news off. The record of turning it on or off is kept until you delete your account.
- Payment records: kept after account deletion in a form that does not identify you (product, amount, store transaction number, country) for 6 years from the year after the payment (revenue accounting). While the account exists, delivered-purchase records are kept so the same purchase is not delivered twice.
- Purchase records required by law are kept for the legal period (Korean e-commerce law: 5 years for payment and delivery records).

## 4. Your rights

- You can change your nickname in Profile > Change nickname (once a day after the first change).
- Account deletion: in the game, Settings > Delete account > Delete Spinroar account. This deletes the guest account on this device and the game progress, nickname, error and abuse records on the server, and cannot be undone. Remaining gems and coins are lost too. You can also ask via the contact below. If you linked an account, this deletes only your Spinroar data and your login account stays. To delete the login account and your data in all of the operator's apps, use Settings > Delete account > Delete entire account, or https://apps.dee3.me/account/.
- You can turn news notifications off at any time in Settings > Alerts. Box reminders are scheduled on the device only and send nothing to the server.
- Send requests to access, correct, delete or restrict your data to the contact below. Depending on where you live (e.g. EU/UK GDPR, California CCPA) you may have further rights, including complaining to a data protection authority.

## 5. Children

We do not knowingly collect data from children under 13 (under 14 in Korea, under 16 where local law requires). If we learn that we have, we delete it.

## 6. Security

- Traffic to our servers uses HTTPS; matches between devices use DTLS.
- Server data access is limited to the account owner.

## 7. Contact

- Privacy officer: Donghyun Kim (CEO)
- Email: contact@dee3.me
- Phone: 050-5070-5030 (Republic of Korea)
- Operator: DDD (502-1 Ho 37, 56 Yongho 1-ro, Gunpo-si, Gyeonggi-do, Republic of Korea (Dang-dong, Daelim Plaza))

If you need to report or get advice about a privacy violation, you can contact the following Korean agencies:

- Personal Information Infringement Report Center: privacy.kisa.or.kr, 118 (in Korea)
- Personal Information Dispute Mediation Committee: www.kopico.go.kr, 1833-6972
- Supreme Prosecutors' Office Cyber Investigation Division: www.spo.go.kr, 1301 (in Korea)
- Korean National Police Agency Cyber Bureau: ecrm.police.go.kr, 182 (in Korea)

## 8. Changes

We announce changes on this page and in the game at least 7 days before they take effect.

| Date | Change |
|---|---|
| December 25, 2026 | First published |
| January 12, 2027 | Added the device time zone to matchmaking data |
| January 12, 2027 | Added the notification data used for news |

Earlier text (version 1): https://apps.dee3.me/spinroar/history/privacy/1
