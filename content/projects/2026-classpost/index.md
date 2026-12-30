---
layout: project
collection: projects
title: "Classpost"
subtitle: "Turn a web page into a Google Classroom assignment."
date: 2026-12-01
date_start: 2026-12
resources:
- src: images/featured.png
  name: featured
  title: "Classpost preparing an IXL assignment, in mock mode with sample classes"
featured_position: fit
---

I homeschool our children and create assignments for each day in Google Classroom. They mostly study on IXL, and for each assignment I had to copy the title and the short code, paste them into the title field in Google Classroom, format them, copy the URL, paste it into the other field, set the date and subject, and click Assign.

To simplify this tedious process, I vibe-coded a simple extension (Chrome, Edge and Safari) that creates an assignment from a web page, trying to detect the subject.

I open a page, click the extension, check the details and click Assign. It works with any public web page, but it knows a bit more about IXL: it picks up the skill’s name and short code by itself. It also remembers the class and topic I chose the last time, so most days there’s nothing left to fill in.

There’s no server behind it, the extension talks directly to Google. I made it for myself, so it’s not in the Chrome Web Store, and it needs a one-time Google Cloud setup.

[About Classpost](https://stansidel.github.io/classpost-site/).

{{< gallery >}}
    {{< figure resource="featured" >}}
{{< /gallery >}}
