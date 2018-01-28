## 28

### organisation

- I'm setting up noto⠶fr using Moritz Hardt's [E227C course site](http://ee227c.github.io/) as a nice example of one made from the bottom up.
- on my system, the set of sites under `spin ⠶ noto` go at `~/spin/w/noto/`
  - the main site goes at `~/spin/w/noto/noto/`
  - `noto⠶fr` goes at `~/spin/w/noto/fr/`
    - further sites [directories] can be placed alongside `fr` as needed, mirroring the placement of repositories under [the `ruinoto` organisation](https://github.com/ruinoto/)
- meanwhile, related material [e.g. source web pages] will be kept for posterity/filing purposes under `~/noto/fr` directly. 
- focusing on `fr`, the site will have multiple categories (e.g. AI, GDPR, digital in Macron's government, open data, etc.)
  - these categories will be the directories under `~/noto/fr/` (for my own notes, 'workings out' etc.), the directories under `~/spin/w/noto/fr/`

---

### site design

- I'm starting from Moritz's site (which according to the code comments was itself from another template)
- I'm removing [the syntax highlighting SCSS style](https://github.com/ee227c/ee227c.github.io/blob/master/_sass/_syntax-highlighting.scss) as this is not intended to be a code samples kind of website