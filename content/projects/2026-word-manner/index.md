---
layout: project
collection: projects
title: "Word Manner"
subtitle: "A private macOS assistant for finding the right words in English."
date: 2026-12-01
date_start: 2026-12
resources:
- src: images/featured.png
  name: featured
  title: "Word Manner rephrasing a selected sentence, with sample text"
featured_position: fit
---

As a non-native English speaker, I always doubt whether I wrote something correctly. I often used ChatGPT to discuss a particular phrase or expression, or to find the best way to translate something from Russian. It worked well, but I didn’t like that I had a chat for every such interaction, and that I needed to write the instructions over and over again.

So Claude and I created a macOS utility, Word Manner, that opens with a shortcut and gives a simple way to translate, find a phrase to describe an idea or rephrase something that I’m not sure about. It defaults to using local Ollama models, with Gemma4:31b being the best in my tests, which is great for no-connection situations, sensitive data and to save on usage limits in ChatGPT. If I don’t like the quality of its suggestions, I can use ChatGPT either through a direct connection or using the OpenAI API with its credits.

As I edited Panda Pu stories, I found myself asking AI to review my whole stories. I liked many of its suggestions, but reviewing and applying them was tedious.

I tried ProWritingAid and Grammarly. Their integrations were nice, I didn’t struggle to apply the suggestions. But I didn’t like the suggestions and had no control over them. Additionally, they asked for another subscription, and I already had enough of those.

So I added another mode to Word Manner that allows me to review the current document in iA Writer or Scrivener. As with the other modes, it defaults to local models, which perform surprisingly well. Of course, for final passes on non-sensitive texts I use ChatGPT models, also from the same interface.

Word Manner lives in the menu bar. I select a passage in my writing app, press the shortcut, and it opens right beside the text. It gives me a few alternatives and tells me how it understood the question, so I can see when it got me wrong. I can ask why one version sounds more natural than another, or ask for something less formal. When I like one, I replace my text with it in one click (this works in iA Writer and Scrivener).

It’s a private project for now. I’d like to make it available to others one day, but I haven’t decided how to do it yet.

{{< gallery >}}
    {{< figure resource="featured" >}}
{{< /gallery >}}
