# Cloud Account and Data

This page covers your Flashback Cloud account itself: how sign-in and the age check work, what Cloud keeps about you, and how to download your data, sign out, or delete the account. None of it affects the clips and settings on your PC.

You only have a Cloud account if you signed in to Cloud. Recording, editing and the Library never need one.

## Signing in

Flashback Cloud has **no passwords**. You sign in through **Discord**, or **Google** where it's offered, in your normal web browser, from the app's Cloud tab or at [flashbk.gg/account](https://flashbk.gg/account).

- **Use the same sign-in each time.** A Discord sign-in and a Google sign-in are separate Cloud accounts.
- When you sign in from the app, your browser opens, you approve the sign-in, and the browser hands the result straight back to Flashback on your PC.
- The Discord or Google sign-in tokens are used once to read your basic profile and are then revoked. Flashback doesn't keep access to your Discord or Google account.

### The age check

Before you sign in for the first time, Flashback asks for your **date of birth**.

- You must be **13 or older** to create a Cloud account.
- Your date of birth is used only to check eligibility and to set an **age band**: 13 to 17, or 18 and over. **The date itself isn't stored**; only the age band and the fact that the check passed are kept.
- Accounts of people aged 13 to 17 have friends-only profiles, can't post clips publicly, and can't put links or contact details in their bios. If you're under the age of legal majority where you live, a parent or guardian must approve your use and any purchase.

### Agreeing to the Terms

Signing in requires accepting the Terms and Privacy Policy. When they change materially, you're shown the change before your next Cloud sign-in and asked to accept it before using the features it covers, such as profiles and friends. Uploads, billing and the clips you already have keep working while you decide.

## How your session is protected

| Where | Protection |
|---|---|
| **In the app** | Your Cloud session is stored under `%LOCALAPPDATA%\Flashback\Cloud`, encrypted for your Windows user with Windows DPAPI. Sessions use short-lived access tokens and refresh tokens that rotate on use; if an old refresh token is ever reused, the whole session is revoked. |
| **On the web** | One essential, secure session cookie lasting up to 30 days, plus a 10-minute cookie during sign-in. No analytics or advertising cookies. |
| **Everywhere** | **Sign out of all browsers and apps** on the web ends every session at once, the app's included. |

The Flashback app itself contains no Discord, Cloudflare, storage or Stripe secrets. Your access lives only in your own protected session.

## What Cloud keeps about you

This is a summary. The [Privacy Policy](https://flashbk.gg/privacy) is the full and authoritative version.

| Kind | What is stored |
|---|---|
| **Account** | Your age band, that the age check passed, the agreement versions you accepted and when. From Discord: your user ID, display name and avatar reference. From Google: account ID, name, picture reference and your email address if Google has verified it. |
| **Each upload** | The file and its poster image, title, size, duration, dimensions, frame rate, codec details, detected game, tags, visibility, a random share identifier and the upload state. Screenshots are stripped of hidden details (text notes, EXIF and XMP, timestamps) before they leave your PC. |
| **Profile** (only if you make one) | Username, display name, bio, picture, friends, friend requests, blocks, the reactions you add (others see only counts), collections, pins, and search terms made from your clips' titles, tags and games. |
| **Views** | The day a link was last viewed, and a once-a-day count per viewer using a key that changes daily, so viewers can't be followed across days. |
| **Billing** | Stripe customer, subscription and checkout identifiers, your plan and status, paid-through date, any refund or dispute hold, and a record of the renewal terms you agreed to. **Never your full card number.** |
| **Network** | Your IP address is turned into a secret-keyed, rotating value for rate limits and view counts instead of being stored raw. Operational logs use random request IDs and are normally kept no more than 30 days. |
| **Support** | If you contact support: your email, the name you give, the messages and replies, and the request type. |

Uploaded content is **not used to train AI models or to target advertising**.

Cloud's service providers are Cloudflare (delivery, database, security and storage), Discord and Google (sign-in), Stripe and Link (payments, tax and receipts) and Resend (email).

## Download your data

You can get a copy of everything Flashback Cloud keeps about your account as a JSON file:

- **In the app**: Cloud tab > **Export my data**, then choose where to save the file.
- **On the web**: Settings > **Download my data**.

On the web you can also see **Your reports**, the reports you've sent.

## Sign out

- **This PC only**: Cloud tab > **Sign out**.
- **Everywhere**: on the web, Settings > **Sign out of all browsers and apps**. It signs you out in every browser and in the Flashback app. You can sign in again anytime.

## Delete your profile only

If you just want to stop using profiles and friends, **Delete profile** removes your @username, friends, requests, reactions, pins and collections, and keeps your account, plan and clips. See [[Profiles and Friends|Profiles-and-Friends]].

## Delete your Cloud account

You can delete the whole Cloud account in either place:

- **In the app**: Cloud tab > **Delete Cloud account**, then confirm.
- **On the web**: Settings > **Delete Cloud account**, tick the confirmation box, and confirm.

Want a copy first? Download your data before you delete.

### What happens

| When | What happens |
|---|---|
| **Immediately** | Any paid plan is cancelled (the month already started isn't refunded). Every share link stops working. You're signed out everywhere. Your profile and clips disappear for everyone else. |
| **Within about seven days** | Your Cloud clips and account content are normally purged. Provider backups roll off on their own bounded schedules. |
| **Kept** | Billing, renewal-consent, dispute, safety and legal records, for as long as the law requires. Reports you filed are kept without any link to your account, and deleted a year after they're resolved. |
| **Never touched** | **The clips, screenshots and settings on your PC.** |

A narrow legal or safety hold can delay deletion of the specific material it covers.

If you ask Link to delete your payment information, Link also cancels your Flashback subscription.

## Other privacy requests

For anything not covered by the buttons above, or to exercise a privacy right, follow the steps on the [Privacy Policy](https://flashbk.gg/privacy) or use the [support form](https://flashbk.gg/support).

Related pages: [[Privacy]] · [[Security]] · [[Cloud Plans and Billing|Cloud-Plans-and-Billing]] · [[Profiles and Friends|Profiles-and-Friends]]
