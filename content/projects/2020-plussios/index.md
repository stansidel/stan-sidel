---
layout: project
collection: projects
title: Plussios
subtitle: Envelope budgeting in Google Sheets, with companion tools for everyday use.
date_start: 2020-07
date_end: ""
date: 2020-07-01 22:59:06 +0500
resources:
- src: images/featured.png
  title: "Plussios budgeting template in Google Sheets, with sample figures"
  name: featured
- src: images/plussios-desktop-budget.png
  title: Original Plussios web app, budget (earlier version)
  name: original-web-budget
- src: images/plussios-mobile-categories.png
  title: Mobile Plussios, main screen
  name: mobile-categories
- src: images/plussios-mobile-transaction.png
  title: Mobile Plussios, new transaction screen
  name: mobile-transaction
- src: images/plussios-mobile-pick-category.png
  title: Mobile Plussios, pick category for transaction screen
  name: mobile-pick-category
- src: images/plussios-mobile-login.png
  title: Mobile Plussios, login screen
  name: mobile-login
featured_position: fit
---

Plussios began as a web and mobile app for planning personal and family finances using the envelope method: divide the money you already have between the things it needs to cover, then adjust the plan when circumstances change.

The project later moved towards Google Sheets. The budgeting template keeps the plan in a spreadsheet that users can own and adapt, with categories for allocating money, recording spending and moving funds between envelopes.

I also built companion tools around the spreadsheet: a Telegram bot for recording transactions and checking budget totals, and a native iOS app with widgets for viewing the current budget and expenses. Work on an Apple Watch companion brought budget totals to the wrist.

The current public offering is the Google Sheets template. It continues the original idea of planning with the money available and making adjustments visible, while giving users more control over the underlying data.

[Plussios budgeting template](https://www.plussios.com/).

{{< gallery >}}
    {{< figure resource="featured" >}}
{{< /gallery >}}

### Earlier web and mobile apps

These screenshots show the original version of Plussios, before the move towards Google Sheets.

{{< gallery title="Earlier Plussios apps" >}}
    {{< figure resource="original-web-budget" thumb-class="fill" >}}
    {{< figure resource="mobile-categories" thumb-class="top" >}}
    {{< figure resource="mobile-transaction" thumb-class="top" >}}
    {{< figure resource="mobile-pick-category" thumb-class="top" >}}
    {{< figure resource="mobile-login" thumb-class="top" >}}
{{< /gallery >}}
