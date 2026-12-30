---
layout: project
collection: projects
title: "Notes Transcriber"
subtitle: "Turn handwritten pages and scans into text on a Mac."
date: 2026-12-01
date_start: 2026-12
resources:
- src: images/featured.png
  name: featured
  title: "Review page with a made-up sample note, set in a handwriting font, beside its transcription"
featured_position: fit
---

I love writing by hand in my notebooks. I can write a post for my blog or a whole story of Panda Pu (like [this one][ppl2dp1]), but turning it into digital form is challenging. I used ChatGPT to transcribe my pages and it did well. But I wanted to have an option to transcribe my writings offline: for no-Internet situations, to depend less on a subscription to ChatGPT, and to transcribe private texts that I’d rather not give to any online AI model.

So I used ChatGPT to create a small tool that transcribes notes with decent quality. I initially wanted to use the Apple Vision framework, but its quality was too bad.

Instead, it uses a Qwen model that runs on my Mac through Ollama. I give it a photo, a PDF or a whole folder of pages, and get one text file with everything, plus a separate file for each page. It also makes a review page with my handwriting next to the text. I still need to proofread, as the model can miss a word or make one up.

It needs an Apple silicon Mac with plenty of memory. Once the model is downloaded, everything works without the Internet.

[Source code and instructions](https://github.com/stansidel/notes-transcriber).

[ppl2dp1]: https://www.pandapustories.com/books/panda-pu-learns-to-draw-p1/read-aloud/ "I wrote half of Panda Pu Learns to Draw Part 1 in my notebook"

{{< gallery >}}
    {{< figure resource="featured" >}}
{{< /gallery >}}
