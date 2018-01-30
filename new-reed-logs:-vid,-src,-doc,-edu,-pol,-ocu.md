- I changed the purpose of `inf-log` from being a `pen`-like\* store of source listings [for [`qu⠶feeds`](https://github.com/spin-log/dev-propose/wiki/queck-feeds)] to being a log, removing news entries from `web`
  - \* [e.g. [`poll`](https://github.com/qu-poll/pen/wiki)]
  - in general, I wasn't adding news entries to `web-log`, just those particularly worth saving [e.g. on AI, tech regulation, etc.], and this will remain the guidance for `inf-log`
- I added new logs to further decrease the load in `web-log` (also providing potential structure for future display):
  - `vid`: videos -- I found a few videos, which don't really fit into `web` as the URL gives no hint of content
    - will probably standardise adding information to these entries (speaker, title, etc.)
  - `src`: source code -- I think separating this from general `web` will help prioritise reading code
  - `doc`: documentation -- may be helpful in excavating a train of thought while developing
    - also may help prioritise revisiting content to study further
    - when left in `web` tended toward detracting from its purpose of keeping particularly noteworthy links

- decided StackOverflow counts as 'documentation' (in a way, i.e. in the way it's used)
- also decided that anything that's basic, guides to the basics of programming (as reminder or just because it's newly written) e.g. blogs on Python class internals, count as 'docs' (it's the unofficial community form of the same thing)

- decided to also add `edu` (educational materials and how-to guides for simple things, cf. stat. theory blog posts)
  - if an article describes the process of doing something but doesn't provide a guide to do it yourself (e.g. [this, on style transfer](https://becominghuman.ai/creating-intricate-art-with-neural-style-transfer-e5fee5f89481)) then it can't go in `edu` (the tutorials [here](https://becominghuman.ai/tagged/tutorial) on the same site can though)
  - if something is just to 'observe' or comment on something rather than to teach or walk through (whether practically or theoretically) then it's not educational (though it may be insightful or interesting)
  - as a general rule, prefer educational over observational
  - making a point of this distinction will encourage the seeking out of more thorough resources
- decided to also add `pol` (things that fall into the `poll` category but don't merit a full [`pen`](https://github.com/qu-poll/pen/wiki/) entry)

- N.B. when adding new logs, select all + copy the `web` log (from which you're reducing) and run:
  ```
  xclip -o | sed '/-/d' | xclip -sel clip
  ```
  to get a no-entry version of the same list (obviously)