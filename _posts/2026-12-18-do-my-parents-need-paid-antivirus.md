---
layout: post
title: "Mom, Dad: You Can Stop Paying Norton. Here's What to Do Instead."
categories: [guides]
tags: [windows, mac, security, antivirus, scams, free, beginner]
last_checked: 2026-12-18
---
**What it is:** A plain-English guide to whether you need paid antivirus, and the free setup and habits that actually keep you safe.  
**Who it's for:** Anyone (hi Mom and Dad) paying Norton or McAfee every year on a Windows PC or a Mac.  
**Last checked:** {{ page.last_checked }}

> **TL;DR:** Your computer already has good antivirus built in, on both Windows and Mac. The thing that actually gets people hurt isn't a virus sneaking in. It's a scammer convincing *you* to let them in. Paying Norton or McAfee doesn't fix that. A few free settings and a few habits do.

---

## Who this is for

My parents. And probably yours. They have both a Windows PC and a Mac, they pay every year for Norton or McAfee, and they click on things they shouldn't. (Love you guys.)

I manage security for about 25,000 Windows computers for a living. This is what I'd set up for my own family, and why.

---

## Part 1: Is computer security even needed?

**Yes. 100%.** But probably not the kind you're paying for.

Here's what's actually happening out there. In 2025, Americans 60 and older reported losing **$7.75 billion** to online scams to the FBI. That's up **59%** from the year before. About **$1 billion** of that was *tech support scams*: the "your computer is infected, call this number" pop-ups and phone calls. The FTC found that older adults are **more than four times as likely** as younger people to lose money to those.

Notice what those scams have in common: **no virus required.** The scammer doesn't break in. They get you to open the door, install their "remote support" tool, and log into your bank while they "fix" things.

No antivirus, free or paid, can stop you from handing someone the keys. So the real protection is two things:

1. **Settings** that make it harder to do damage by accident.
2. **Habits** that make you un-scammable.

Both are free.

---

## Part 2: Free vs. paid. What are you actually paying for?

### Windows: Microsoft Defender is already there, and it's good

Every Windows 10/11 computer ships with **Microsoft Defender**. It's on by default, it updates itself, and it costs nothing.

Is it as good as the paid stuff? On the part that matters most (catching malware), yes:

- **AV-TEST** (independent German testing lab) gave Defender a perfect **18 out of 18** in its March–April 2026 home user test: 6/6 protection, 6/6 performance, 6/6 usability.
- **AV-Comparatives** (independent Austrian lab) gave it an **Advanced+** rating with **99.0%** protection in its Feb–May 2026 real-world test.
- Norton scored the max in AV-TEST too. Which is the point: **you're paying for the same score you get for free.**

### Mac: macOS has its own built-in protection

Macs have three layers working in the background by default:

- **XProtect**: Apple's built-in antivirus. Scans for known malware, updates itself silently.
- **Gatekeeper**: blocks apps that aren't signed by an identified developer unless you go out of your way to allow them.
- **Notarization**: Apple pre-scans apps from outside the App Store before they're allowed to run normally.

Macs *can* get malware (it's growing, mostly "info stealers" that come from fake downloads). But nearly all of it requires you to download something sketchy and click past warnings. Same story: it's about behavior, not software.

### So what does Norton/McAfee actually add?

Mostly extras bundled together:

| What's in the box | Free alternative you already have (or can get) |
|---|---|
| Antivirus | Defender (Windows) / XProtect (Mac) |
| Password manager | Apple Passwords, Google Password Manager, or Bitwarden (free) |
| "Safe browsing" / scam site blocking | Built into Chrome, Edge, and Safari |
| VPN | You don't need one at home. Your home Wi-Fi is fine. |
| Dark web monitoring | [Have I Been Pwned](https://haveibeenpwned.com) (free) |
| Cloud backup | OneDrive / iCloud / Time Machine |
| Identity theft insurance | Freeze your credit (free, and actually prevents it) |

### The renewal trap

This is where the money goes. These companies sell you year one cheap, then **auto-renew at 2–3x the price**:

| Product | First year | Auto-renews at |
|---|---|---|
| Norton 360 Deluxe | ~$50 | ~$125/yr |
| McAfee Essential | ~$40 | ~$120/yr |

*(Prices change constantly. Check your last charge and you'll see what I mean.)*

McAfee got hit by the UK's consumer protection regulator over exactly this, and had to refund customers and make auto-renewal easier to turn off and the year-two price clearer.

**Bottom line:** For you two, paid antivirus is mostly a $100+/year subscription to things you already have.

---

## Part 3: The free setup (I'll do this with you)

### On the Windows PC

1. **Make sure Defender is running.**
   Start → type `Windows Security` → open it. Everything should have a green check. If Norton or McAfee is installed, Defender will step aside, so we uninstall those first (see Part 5).
2. **Turn on the extra protections.**
   Windows Security → **App & browser control** → **Reputation-based protection** → turn **everything** on, especially **Potentially unwanted app blocking**.
   Windows Security → **Virus & threat protection** → **Manage settings** → make sure **Cloud-delivered protection** is on.
3. **Turn on automatic updates.** Settings → Windows Update → let it do its thing. Restart when it asks.
4. **Use a regular (Standard) account day to day, not an Administrator account.**
   This is the single biggest one. If you click something bad, a Standard account can't install software or change system settings without an admin password. I'll keep the admin login, and you call me if something asks for it.
5. **Browser:** If you use Chrome: Settings → Privacy and security → Security → **Enhanced protection**. If you use Edge, SmartScreen is already on.
6. **Add an ad blocker:** [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home) in Chrome/Edge/Firefox. Blocks a lot of the fake "Download" buttons and scam pop-ups before you ever see them.

### On the Mac

1. **Updates on.** System Settings → General → Software Update → **Automatic Updates** → turn everything on, especially "Install Security Responses and system files."
2. **Gatekeeper on.** System Settings → Privacy & Security → "Allow applications from" → **App Store & Known Developers** (or just App Store).
3. **Standard account.** Same idea as Windows. System Settings → Users & Groups. Daily account = Standard. I keep the admin password.
4. **Safari scam warnings.** Safari → Settings → Security → **Warn when visiting a fraudulent website** = on.
5. **Skip the "Mac cleaner" apps.** MacKeeper and friends are more trouble than the problems they claim to fix.

### On both

- **Password manager.** Stop reusing passwords. Apple Passwords (Mac/iPhone) or Bitwarden (works everywhere, free).
- **Two-step login (2FA) or passkeys** on email, bank, Amazon, Apple ID, Microsoft account. Email is the big one. Whoever owns your email can reset everything else.
- **Backups.** Time Machine on the Mac. OneDrive or File History on Windows. If anything ever goes sideways, we just restore.
- **Freeze your credit** at Equifax, Experian, and TransUnion. Free. Stops anyone from opening accounts in your name. Unfreeze for a day when you actually need a loan.
- **Optional second opinion:** [Malwarebytes Free](https://www.malwarebytes.com/mwb-download). Not running all the time, just a scanner you run if something feels off. It'll offer a premium trial; when that ends it drops back to free.

---

## Part 4: The rules (this is the part that actually matters)

Print this out. Tape it next to the computer.

1. **Microsoft, Apple, and your bank will never call you about your computer.** Ever. Hang up.
2. **A pop-up that says "call this number" is the scam.** It's not your computer talking. Close the browser.
   - Windows: `Ctrl + Alt + Delete` → Task Manager → close the browser.
   - Mac: `Cmd + Option + Esc` → Force Quit the browser.
   - Can't close it? Hold the power button until it turns off. You won't break anything.
3. **Never let anyone remote into your computer** unless it's me, and you called *me*.
4. **Nobody legit asks for payment in gift cards, crypto, or a wire transfer.** That's a scam 100% of the time.
5. **"Your account is locked / your package is held / you owe a fine"** in a text or email? Don't click the link. Open the app or type the website yourself.
6. **Bank calls about fraud?** Hang up and call the number on the back of your card.
7. **When in doubt, call me first.** I'm never going to be mad you asked. I'll be mad if you didn't.

---

## Part 5: If you still want to pay for something

Totally fine. It's your money and your peace of mind. Just:

- **Pick one.** Never run Norton *and* McAfee at the same time. Two real-time antivirus products fight each other and slow everything down.
- **Turn off auto-renew the day you buy it.** Then each year, either buy the new-customer deal again or let it lapse.
- **Watch for the pre-installed McAfee trial** on new Windows laptops. Uninstall it unless you meant to buy it.

### How to cancel

- **Norton:** sign in at my.norton.com → My Subscriptions → turn off **Automatic Renewal**.
- **McAfee:** sign in at home.mcafee.com → My Account → **Auto-Renewal Settings** → turn off.
- Then uninstall: Windows → Settings → Apps → uninstall. Mac → use the vendor's uninstaller (just dragging it to the Trash can leave pieces behind).
- Once it's gone, Defender turns itself back on. Check Windows Security for green checks.

---

## The short version

| | Paid (Norton/McAfee) | Free (built-in + habits) |
|---|---|---|
| Catches malware | Yes | Yes, same test scores |
| Stops tech support scams | No | The rules in Part 4 do |
| Stops you installing junk | Sometimes | Standard account does, every time |
| Cost | ~$100–150/yr after year one | $0 |

Save the money. Take me to lunch instead.

---

## Sources

- [FBI IC3 2025 Internet Crime Report](https://www.ic3.gov/AnnualReport/Reports) — elder fraud losses
- [HousingWire: FBI senior cybercrime figures for 2025](https://www.housingwire.com/articles/fbi-seniors-cybercrime-2025/)
- [InvestmentNews: FTC elder fraud report (tech support scam likelihood)](https://www.investmentnews.com/practice-management/elder-fraud-losses-hit-3b-as-investment-scams-surge-42-ftc-says/268749)
- [AV-TEST: Microsoft Defender results](https://av-test.org/en/antivirus/home-windows/manufacturer/microsoft/)
- [Windows Report: Is Windows Defender enough in 2026?](https://windowsreport.com/is-windows-defender-enough-protection-in-2026/)
- [AV-Comparatives: Is Microsoft Defender enough?](https://av-comparatives.org/is-microsoft-defender-enough/)
- [Macworld: Do Macs need antivirus in 2026?](https://www.macworld.com/article/670537/do-macs-need-antivirus.html)
- [Norton: Is McAfee worth it? (McAfee renewal pricing)](https://us.norton.com/blog/security-tips/is-mcafee-worth-it)
- [Norton pricing page](https://us.norton.com/pricing)
- [ITPro: McAfee refunds after UK CMA auto-renewal probe](https://www.itpro.com/security/antivirus/359674/mcafee-to-refund-customers-following-cma-investigation)
