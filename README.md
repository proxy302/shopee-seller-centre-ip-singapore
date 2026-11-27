# Which IP should a Shopee Singapore seller use for Seller Centre? (2026)

**If your shop is registered in Singapore and run from Singapore, your office or home connection is usually all Seller Centre needs. A fixed IP is worth it when the people who open Seller Centre work from crowded or changing networks (coworking spaces, serviced offices, a home line that keeps changing address, a public VPN exit). Then use one Singapore static ISP IP for the browser profile that holds each shop's main login, plus one for each staff member who signs in with their own sub-account away from the office, and keep each IP for as long as the shop runs.** Proxy302 maintains this repository and sells these proxies. A Singapore static ISP IP costs $7.99 for 30 days, or $0.50 for a one-day test, the same price as every other country. Static IPs of 30 days or longer are dedicated to the buyer. An IP keeps a genuine seller's back office on a consistent connection; it does not change Shopee's seller rules, and it does not replace Shopee's identity checks or login verification.

> Proxy302 maintains this repository and sells the IPs described here; we are a vendor, not a neutral reviewer. 中文：[README.zh-CN.md](README.zh-CN.md)

## Contents

1. [What Shopee checks, whatever your IP](#1-what-shopee-checks-whatever-your-ip)
2. [Do you need a fixed IP?](#2-do-you-need-a-fixed-ip)
3. [How many IPs](#3-how-many-ips)
4. [Which kind of IP](#4-which-kind-of-ip)
5. [Setting it up](#5-setting-it-up)
6. [Shop tools and integrations](#6-shop-tools-and-integrations)
7. [What goes wrong](#7-what-goes-wrong)
8. [FAQ](#8-faq)
9. [Related](#9-related)

## 1. What Shopee checks, whatever your IP

These come from Shopee's and the Singapore government's own pages, and none of them depends on the network you use:

- **Identity against government records.** Since December 2022, every new seller on Shopee Singapore verifies their identity with government-issued records such as NRIC, FIN or ACRA details, and existing sellers were checked when logging in to Seller Centre between October 2023 and February 2024 ([MHA E-commerce Marketplace Transaction Safety Ratings, Shopee](https://mha.gov.sg/e-commerce-marketplace-transaction-safety-ratings/shopee), updated 30 January 2026).
- **A one-time password on every login**, sent to the registered phone number, so that number has to stay current ([Shopee Help Centre](https://help.shopee.sg/portal/4/article/76624-[My-Account]-Can-I-log-in-to-the-same-Shopee-account-on-multiple-devices)).
- **Extra checks for new devices.** Shopee's two-factor methods include an authentication link for approving a login from a new device and a digital token on a trusted device when you log in on a second one ([2FA methods](https://help.shopee.sg/portal/4/article/109584-[Account-Safety]-What-are-Two-Factor-Authentication-(2FA)-verification-methods)).
- **A 12-hour cooling period** after logging in on a new device, during which changes such as updating the phone number or email address are held back (same help article as above).

The practical lesson: every new browser or device costs you an OTP, possibly an approval, and a cooling period. A back office that always opens from the same browser profile and the same address simply runs into these less often. A fixed IP is part of keeping things steady, never a way around any of these checks.

## 2. Do you need a fixed IP?

| Your situation | Fixed IP? |
|---|---|
| The shop is run from one office in Singapore | No, use the office line |
| The owner runs it from home on broadband with a steady address | No |
| Staff work from coworking spaces or serviced offices | Yes, for each of those people |
| Your home broadband changes its public address every few days | Yes, for the shop's main login |
| Someone on the team opens Seller Centre through a public VPN | Yes: replace the VPN with a Singapore static IP for this work |
| You want to open more shops than Shopee's rules allow you | No IP changes Shopee's rules |

## 3. How many IPs

Count browser profiles that sign in, not products, listings or orders.

| Setup | IPs |
|---|---|
| 1 shop, owner and 2 staff in one office | 0 |
| 1 shop, owner at home on a changing line, staff in the office | 1 (owner's main login) |
| 1 shop, owner plus 3 remote staff with their own sub-accounts | up to 4 |
| 2 shops of the same company, each main login kept in its own profile, team in the office | 0, or 2 if the office line is not stable |

Staff should not sign in with the owner's password. Shopee's sub-account system ([subaccount.shopee.com](https://subaccount.shopee.com/), where Shopee has enabled it for your shop) lets the main account give each person their own login and role, and Shopee warns never to share your OTP with anyone.

## 4. Which kind of IP

| Option | Same address every day? | For Seller Centre |
|---|---|---|
| Public VPN exit | No, and shared by many people | Poor fit |
| Rotating residential proxy | No, by design | Poor fit for logins; useful for checking public storefront pages logged out |
| Static datacenter IP | Yes | Works, but it is a server network rather than a business or home line ($0.25 for 1 day, $3.99 for 30 days) |
| Static ISP IP in Singapore | Yes, for the whole term | Good fit |

Proxy302's static ISP IPs are priced per IP and the same in every country: 1 day $0.50, 30 days $7.99, 60 days $15.98, 90 days $23.97. HTTP or SOCKS5 is chosen at purchase, one protocol per IP.

Black Friday, 24 Nov to 4 Dec 2026 (UTC+8): static ISP 60 days $14.00 and 90 days $18.00; 1 to 30 days unchanged. <!-- bf2026 -->

Singapore is on [proxy302.com/locations](https://proxy302.com/locations/); all prices are on [proxy302.com/pricing](https://proxy302.com/pricing/).

## 5. Setting it up

1. **Write down the plan first**: each shop, who signs in, from which browser profile, which IP, and when that IP expires.
2. **Buy one Singapore static ISP IP per profile that needs one.** Choose HTTP for a normal browser or extension (Chromium browsers cannot log in to a SOCKS5 proxy with a password); SOCKS5 is fine in tools that support it.
3. **Check the exit** before signing in (USER, PASS, HOST and PORT are placeholders):

   ```bash
   curl -sS -x "http://USER:PASS@HOST:PORT" https://ipinfo.io/json
   ```

   `country` should be `SG` and `org` an internet provider, not a hosting company.
4. **Put the proxy in one browser profile** for that shop or that person, open `https://ipinfo.io/json` inside it, and only then open Seller Centre.
5. **Expect the new-device steps on the first login**: an OTP to the registered phone, maybe an approval on a device that is already signed in, and the 12-hour cooling period. Do it once, then leave the profile alone.
6. **Complete any identity check honestly** with the NRIC, FIN or ACRA details the shop was registered with.
7. **Renew before the term ends** or turn on auto-renew for the IP. Renewing keeps the address; a lapsed IP is released and a new order gets a different address, which means new-device checks again.

## 6. Shop tools and integrations

Order-management, inventory and ERP tools are normally connected by authorizing them through Shopee's own flow in Seller Centre. After that, their requests come from the tool's servers, so the IP of your browser plays no part. If a tool you run yourself on a server needs a fixed outbound address, use that server's own static IP or a static datacenter IP; a static ISP IP is meant for people working in a browser.

## 7. What goes wrong

| What you see | Likely reason | What to do |
|---|---|---|
| OTP and new-device approval on almost every login | The profile sometimes skips the proxy, or the shop is opened from several computers | Open the shop only from its one profile |
| Can't change the phone number right after signing in | The 12-hour new-device cooling period | Wait it out; it is a Shopee security measure |
| Two shops show the same exit IP | A profile was copied with its proxy settings | One profile and one IP per shop main login; recheck each exit |
| `407 Proxy Authentication Required` | Wrong proxy username or password | Copy them again from the console |
| Seller Centre stops loading one day | The IP's term ended | Renew earlier or switch on auto-renew |
| `org` shows a hosting company | A datacenter IP was bought by mistake | Use a static ISP IP |

## 8. FAQ

**My company is registered outside Singapore and sells on Shopee Singapore through a cross-border programme. Which IP?**
Follow the onboarding instructions Shopee gives for your programme. Do not pick an IP to make a cross-border shop look local; Shopee knows how your shop was registered.

**Shopee asked me to verify again with my NRIC or ACRA details. Can a proxy help?**
No. Complete it with the records the shop was registered with. A proxy has no part in it.

**Can two shops share one IP?**
Give each shop's main login its own IP and profile. It keeps the sign-in history of each shop clear and makes problems easy to trace.

**Does the IP need to be in Singapore?**
For a shop registered and run in Singapore, yes: choose Singapore and keep it.

**Is there a free trial?**
No. The cheapest test is one static ISP IP for one day at $0.50, enough to walk through the setup once.

## 9. Related

- [Shopee 多店铺用什么 IP](https://github.com/proxy302/proxy-guides/blob/main/shopee-ip-zh/README.md) (Chinese)
- [跨境电商 IP 怎么选？](https://github.com/proxy302/proxy-guides/blob/main/cross-border-ecommerce-ip/README.md) (Chinese)
- [How can I tell if a proxy IP is residential, ISP or datacenter?](https://github.com/proxy302/proxy-guides/blob/main/check-if-ip-is-residential/README.md)
- [TikTok Shop seller IP for the US and UK](https://github.com/proxy302/tiktok-shop-seller-ip-us-uk) · [Amazon Seller Central IP](https://github.com/proxy302/amazon-seller-central-ip)

*Facts checked 27 November 2026.*
