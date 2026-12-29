# Stan Sidel’s Notebook

Source of https://stan.sidel.family, built with [Hugo](https://gohugo.io).

## Write a post

    bin/new "My title"      # creates content/blog/<date>-my-title/index.md
    hugo server -D          # preview at http://localhost:1313
    bin/publish "My title"  # checks, uploads, publishes

Put photos in the same folder as the post. Use one as `cover: photo.jpg`, others as `![Description](photo.jpg)`.
The folder name must start with the date. `summary` is the text shown in the list of posts.
Remove `draft: true` when the post is ready. `bin/publish` removes locations from photos and refuses to upload drafts.

From a phone or browser: add the folder and `index.md` on github.com. Locations are not removed from photos there.

## Contact form

Messages go through [Web3Forms](https://web3forms.com). The key is `web3formsKey` in `hugo.toml`.

## Rights

Texts and pictures: © Stan Sidel, all rights reserved.
Fonts Literata and Fira Sans: SIL Open Font License 1.1.
