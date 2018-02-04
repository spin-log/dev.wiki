Although I previously [[looked into|qu⠶ocu Twitter DM app]] using the Twitter API to access the backlog of tweets for naiveoculus, the API only goes back a month - so while this would make a good mechanism for automation going forward, right now the input needs to be pulled from the DOM manually.

This is fine, just required determining the format of the problem

---

## Properties

- let `li` denote a declared DOM element, `ol.DMConversation-content li.DirectMessage`
- let the date cutoff be 1 July 2017 (first subsequent log is mid-July)
- let each entry here denote multiple papers, and others none (e.g. where a paper is later in a thread)
- ignore Unix timestamp (`span._timestamp`'s `data-time` attribute)
  - ...or store that as the ID? if this to be more of a database...? 🤔  (except it's kind of not...)

|Property|ref|
|--------|---|
|`date_logged`|`(li div.DirectMessage-footer span.DirectMessage-footerItem span._timestamp).textContent`|
|`tw_src_url`|`(li div.QuoteTweet-container a.QuoteTweet-link).href`|
|`url(s)`|`map: [(li div.QuoteTweet-container div.QuoteTweet-text span.twitter-timeline-link)], getAttribute('data-expanded-url')`|

- also the tweet may be a quote tweet itself, and the link may be inside that ! but 🙄 

Also useful to tag would be:

- `own_work` (words like "our", "collab", "work with", etc.)
- images

but I'll leave these as something to potentially acquire in post-processing, these 3 are the most important things to get

### also

- videos (format: link tweet which appears below its video link)
- a certain DL researcher deleted all their tweets... –_–
- also some just text with a link
- also some just an arxiv link

## Code

```js
tweet_list = document.querySelectorAll('ol.DMConversation-content li.DirectMessage')
```