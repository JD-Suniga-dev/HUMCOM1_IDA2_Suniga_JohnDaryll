# Design Notes: Kalinga Baguio

**Name:** Suniga, John Daryll 
**Section:** IDA-2
**Course:** HUMCOM1

## 1. Target Audience

This site is for students and residents of Baguio City who want flexible part-time work and care about their city. It is also for local businesses and organizations that might sponsor cleanups, and for visitors who want to learn how to dispose of waste properly. The tone is friendly and simple, and the pages are short because most visitors will read them on a phone.

## 2. Persuasive Goal

**Goal:** I want visitors to sign up for a paid cleanup shift, or sponsor one, because caring for Baguio is fair work that benefits both the worker and the city.

**Persuasive elements used:**

1. **Benefit statements:** the "Why Join?" panel on the Hiring page lists pay, free gear, and flexible shifts.
2. **Call-to-action buttons:** "WE ARE HIRING!" and "SPONSOR US!" on the Home and About pages, plus "SUBMIT APPLICATION" on the Hiring form.
3. **Tips:** short tips on the Education page that make correct waste segregation easier.
4. **Reminders:** the "Golden rules" bar on the Education page.
5. **Step-by-step guide:** Sign up, Pick your area and schedule, Show up and clean, Get paid.

## 3. Accessibility Self-Check

| Principle | Page / element | Barrier found | Fix made |
| **Perceivable** | Education and form pages | Text was 12 to 15px, which is hard to read | Raised all body text to at least 16px
| **Operable** | Navigation bar, all pages | Links had no underline and no clear focus style, so keyboard users could not see where they were | Added underlines, hover styles, and a visible focus outline
| **Understandable** | Hiring, Sponsor, and Contact forms | Wrong or missing entries gave no clear message | Added hint text under the fields and styling for invalid fields
| **Robust** | All pages | Risk of invalid code and unlabeled fields | Every page has a `lang` attribute, a title, and a label for every form field, and I checked the pages with the W3C validator

## 4. Design Trade-offs

1. **One shared layout for Hiring, Sponsor, and Contact.**
   - *Chose:* one stylesheet and one reused form layout.
   - *Gave up:* each page having its own unique look.
   - *Why:* it is more efficient, there is less code to maintain, and users learn one pattern and use it on every form.

2. **Small, compressed images.**
   - *Chose:* photos kept under about 300 KB, with some backgrounds reused across pages [confirm].
   - *Gave up:* sharper, more decorative visuals.
   - *Why:* pages load faster and use less mobile data, which matters for a site meant for students on phones.

## 5. Ethical Consideration

The pay rates, sponsor tiers, and contact details on this site are proposed samples for a class project. I used no fake testimonials or pressure tactics. The forms do not send or store any data, and the site says that too.

## 6. Credits

- Inquirer, "Baguio mulls garbage tax for tourists, students" (2022): https://newsinfo.inquirer.net/1554730/baguio-mulls-garbage-tax-for-tourists-students
- Inquirer, "Baguio finding ways to cut P200-M trash hauling expenses": https://newsinfo.inquirer.net/1717794/baguio-finding-ways-to-cut-p-200-m-trash-hauling-expenses
- Inquirer, "Baguio eyes trash cut as landfill closure looms" (2024): https://newsinfo.inquirer.net/1955764/baguio-eyes-trash-cut-as-landfill-closure-looms
- Inquirer, "Baguio cleaned up 2,000 tons of trash during yuletide break" (2020): https://newsinfo.inquirer.net/1208726/baguio-cleaned-up-2000-tons-of-trash-during-yuletide-break
- Inquirer, "Baguio's garbage woes refuse to disappear": https://newsinfo.inquirer.net/504549/baguios-garbage-woes-refuse-to-disappear
- Manila Bulletin, "550 tons of garbage collected daily in Baguio" (2025): https://mb.com.ph/2025/09/05/550-tons-of-garbage-collected-daily-in-baguio
- Republic Act 9003, Ecological Solid Waste Management Act of 2000 (waste categories on the Education page)

## Images:

- https://www.istockphoto.com/photo/disposal-of-household-waste-gm881835298-245472649
- https://primer.com.ph/blog/2018/08/03/lets-go-to-baguio-city-a-weekend-guide-to-the-city-of-pines/
- https://manilastandard.net/?p=314538933
- https://www.geeksforgeeks.org/chemistry/biodegradable-and-non-biodegradable/
- https://www.klook.com/en-US/activity/157718-3d2n-baguio-city-tour-package-from-manila-shared/
- https://stock.adobe.com/search?k=%22beach+cleaning%22
- https://sdglocalaction.org/siglat-innovation-hub/
- https://commons.wikimedia.org/wiki/File:Baguio_downtown_-_Malcolm_Square_(Baguio,_Benguet)(2018-02-25).jpg
- https://www.britannica.com/science/recycling
- https://plaex.net/blog/residual-waste-and-its-impact-on-pollution

 ## Tools: AI