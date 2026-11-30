# Kindday: Google Play store listing

Everything you need to copy into the Google Play Console, plus answers for its forms.
Anything marked **TO ADD** needs you.

## Store listing (Main store listing page)

**App name** (25 of 30 characters)

```
Kindday: calm day planner
```

**Short description** (70 of 80 characters)

```
A calm, kind day planner. No accounts, no pressure, all on your phone.
```

**Full description** (2374 of 4000 characters)

```
Kindday is a calm, kind planner for your day. Set it up in the morning, then let it gently carry you through.

It was made with autistic and ADHD people in mind, and for anyone who finds busy planner apps loud, rigid or stressful. Nothing is ever urgent, nothing turns red, and you never "fail" a day.

NO TIME TO PICK
Add a task with just a name and a rough length. Tap Start when you're ready and a soft timer keeps you company. Nothing moves around by itself. If something has a real time, like an appointment, you can set one.

YOUR DAY PICTURE
A little sky follows your day from morning to evening. Your friend, a cloud, a sun or a moon, lives there and keeps you company. Tap them for a wiggle and a giggle, as often as you like. Every task you finish drops a marble into your jar. Two more friends are hiding somewhere in the picture. Can you find them?

FOCUS WITH ME
A calm companion for when you need help getting started. A gentle shape breathes with you, kind words appear now and then, and you can choose rain or a soft hum in the background. If it all gets too much, one tap turns everything quieter.

BRAIN DUMP
Empty your head into one box, messy is fine. Kindday sorts it into a tidy list for you.

TO DO LIST WITH ENERGY TAGS
For things without a time. Tag each one low, okay or good energy, tell Kindday how your energy is today, and the right ones rise to the top.

DONE LIST
Everything you finished, day by day. No streaks and no pressure, just proof that you did things. Even the tiny ones count.

MADE TO BE GENTLE
Kind words at the top that change every hour
Gentle wording, with invitations instead of instructions
A soft heads up before something ends, so switching is never sudden
A "low energy day" button that clears the rest of today, with no guilt
Calm themes, including a dark Night theme with soft stars
Bigger text options, and calm or still movement if you prefer

YOURS TO SHAPE
Switch off anything you don't need. Rename the tabs. Pick your friend, what they wear (headphones, sunglasses, a chewy necklace, a sunflower lanyard or a weighted blanket) and how lively they are.

PRIVATE BY DESIGN
No account. No adverts. No tracking. Everything you type stays on your phone and is never sent anywhere. You can save a backup file whenever you like.

Kindday is a planning tool, not a medical app, and it is not a treatment for any condition.
```

## Graphics

All in the `store` folder of this repository:

| What Google asks for | File |
|---|---|
| App icon, 512 × 512 | `icons/icon-512.png` |
| Feature graphic, 1024 × 500 | `store/feature-graphic.png` |
| Phone screenshots (2 to 8), 1080 × 1920 | `store/screenshot-1.png` to `store/screenshot-6.png` |

## Store settings

| Setting | Answer |
|---|---|
| App or game | App |
| Free or paid | Free |
| Category | Productivity |
| Tags (pick up to 5 in the Console) | Planner, To do list, Productivity, Calendar, Lifestyle (pick whichever the Console offers that are closest) |
| Contact email (shown publicly) | **TO ADD**, ideally one just for Kindday |
| Website | https://ameena19962a.github.io/Zoomie/ |
| Privacy policy | https://ameena19962a.github.io/Zoomie/privacy.html |

## App content forms (Policy, App content)

**Privacy policy:** https://ameena19962a.github.io/Zoomie/privacy.html

**App access:** All functionality is available without special access (no login).

**Ads:** No, my app does not contain ads.

**Content rating questionnaire (IARC)**
- Category: Utility, Productivity, Communication, or Other
- Violence, fear, sexuality, language, drugs, gambling: No to all
- Can users interact or exchange content with each other? No
- Does the app share the user's location with other users? No
- Does the app allow purchases of digital goods? No
- Expected rating: Everyone / PEGI 3

**Target audience and content:** choose **13 and over** (13 to 15, 16 to 17, 18 and over).
Choosing ages under 13 brings in Google's extra Families rules, which isn't worth it for launch.
**Appeals to children?** No.

**Data safety**
- Does your app collect or share any of the required user data types? **No**
- Kindday keeps everything on the phone and never sends it anywhere, which Google does not count as "collecting".
- Is all user data encrypted in transit? Not applicable: no data is transmitted.
- Do you provide a way for users to request that their data be deleted? Not applicable: there is no data on any server. Users can delete everything by clearing the app's data or uninstalling.

**Government app:** No. **Financial features:** None. **Health apps:** Not a health app. Kindday is a planner.
If the Console asks whether the app has health features, answer No: it doesn't track symptoms, give medical advice or claim to treat anything.

**News app:** No.

## Wording rules used (so future updates stay consistent)

- No dashes in any text.
- No health claims: never say it reduces meltdowns, treats ADHD or autism, or improves symptoms. "Made with autistic and ADHD people in mind" is fine.
- British spelling: colour, customise, favourite.

## Before you submit (TO DO)

1. Add a contact email here and in `privacy.html` (look for "CONTACT EMAIL TO ADD").
2. Create the Google Play developer account ($25, one off).
3. Line up at least 12 testers with Android phones for the 14 day closed test.
4. Package the app with PWABuilder (pwabuilder.com) and keep the signing key file safe forever.
5. Set up the small `ameena19962a.github.io` repository for the verification file, so the app opens without an address bar.
