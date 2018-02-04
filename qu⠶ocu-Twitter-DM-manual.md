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
july_unix_date = 1499000000

tw = []

for (i=0; i<tweet_list.length; i++){
  li = tweet_list[i];
  if (li.querySelector('span.DirectMessage-footerItem') == null) { continue; }
  tw_ud = li.querySelector('span.DirectMessage-footerItem').getAttribute('data-time')
  if (parseInt(tw_ud) < july_unix_date) { continue; }
  if (li.querySelector('div.QuoteTweet-innerContainer') != null) {
    tw_src_url = "https://twitter.com"
    tw_src_url += li.querySelector('div.QuoteTweet-innerContainer').getAttribute('href')
    tw_src_url_id = li.querySelector('div.QuoteTweet-innerContainer').getAttribute('data-item-id')
    date_logged = li.querySelector('div.DirectMessage-footer span.DirectMessage-footerItem span._timestamp').textContent.trim()
    url_nodes = li.querySelectorAll('div.QuoteTweet-container div.QuoteTweet-text span.twitter-timeline-link')
    url_set = []
    // tw_img_set = []
    if (url_nodes.length > 0) {
      for (j=0; j<url_nodes.length; j++){
        if (url_nodes[j].hasAttribute('data-expanded-url')) {
          url_set.push(url_nodes[j].getAttribute('data-expanded-url'))
        } else {
          // deal with images (may be multiple, think they're subnodes) - not doing this now
        }
      }
    } else {
      url_set = null
    }
    tw.push({tw_src_url: tw_src_url, tw_src_url_id: tw_src_url_id, date_logged: date_logged, url_set: url_set})
  }
}

copy(tw)
```

## Output

(oops the time check failed, just deleted manually)

- create time - 21:45, Sunday 4 February 2018

```json
[
  {
    "tw_src_url": "https://twitter.com/wikipedian/status/175576803866451969",
    "tw_src_url_id": "175576803866451969",
    "date_logged": "16 Feb 2017",
    "url_set": [
      "http://twurl.nl/414k2j"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/YadKonrad/status/832122195375632384",
    "tw_src_url_id": "832122195375632384",
    "date_logged": "17 Feb 2017",
    "url_set": [
      "http://mathesonmarcault.com/index.php/2015/12/15/randomly-generated-title-goes-here/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/interintel/status/624747232978276352",
    "tw_src_url_id": "624747232978276352",
    "date_logged": "28 Feb 2017",
    "url_set": [
      "https://en.wikipedia.org/wiki/Watts_and_Strogatz_model"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jackclarkSF/status/836442484121067520",
    "tw_src_url_id": "836442484121067520",
    "date_logged": "28 Feb 2017",
    "url_set": [
      "https://docs.google.com/spreadsheets/d/1MT8LRuEn3xdJ7j6_XQjRZwV_fRmrpjaWwZKGk2Dqm4k/edit#gid=0",
      "https://docs.google.com/a/jack-clark.net/forms/d/e/1FAIpQLSepCmDx1f7RN-e7sz1LotKstkXLyVdp5ZNDUAW_1NAJN_XbWw/viewform",
      "https://docs.google.com/spreadsheets/d/1xej5Nca2xUUtrZ1GCyPjFMqI9ZgNq_OhgnTxOOMQ2js/edit#gid=404493967"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sathiyapk/status/831951485416116225",
    "tw_src_url_id": "831951485416116225",
    "date_logged": "28 Feb 2017",
    "url_set": [
      "https://youtu.be/-O01G3tSYpU"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/836487232663998468",
    "tw_src_url_id": "836487232663998468",
    "date_logged": "28 Feb 2017",
    "url_set": [
      "https://arxiv.org/abs/1702.08235"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/stdlib/status/836407044844421120",
    "tw_src_url_id": "836407044844421120",
    "date_logged": "28 Feb 2017",
    "url_set": null
  },
  {
    "tw_src_url": "https://twitter.com/eAssessmentChap/status/836876701355356161",
    "tw_src_url_id": "836876701355356161",
    "date_logged": "1 Mar 2017",
    "url_set": [
      "https://www.youtube.com/user/dcms"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/837023288090050562",
    "tw_src_url_id": "837023288090050562",
    "date_logged": "1 Mar 2017",
    "url_set": [
      "https://arxiv.org/abs/1702.08656"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nite0wl/status/616804537131757568",
    "tw_src_url_id": "616804537131757568",
    "date_logged": "1 Mar 2017",
    "url_set": [
      "https://twitter.com/maradydd/status/511801239135612929"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jmgosney/status/837050427300511749",
    "tw_src_url_id": "837050427300511749",
    "date_logged": "1 Mar 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/IACR_News/status/836227930707509248",
    "tw_src_url_id": "836227930707509248",
    "date_logged": "2 Mar 2017",
    "url_set": [
      "https://ia.cr/2017/174"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/artsy/status/834908587818434561",
    "tw_src_url_id": "834908587818434561",
    "date_logged": "2 Mar 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/strife076/status/832654855353180163",
    "tw_src_url_id": "832654855353180163",
    "date_logged": "3 Mar 2017",
    "url_set": [
      "https://medium.com/@thoszymkowiak/deepmind-just-published-a-mind-blowing-paper-pathnet-f72b1ed38d46#.oksh6a7rw"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xfxie/status/837487743362076672",
    "tw_src_url_id": "837487743362076672",
    "date_logged": "3 Mar 2017",
    "url_set": [
      "http://www.wiomax.com/maos-tsp/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/fchollet/status/837833897358450689",
    "tw_src_url_id": "837833897358450689",
    "date_logged": "5 Mar 2017",
    "url_set": [
      "https://arxiv.org/abs/1610.02357"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/837946887319638016",
    "tw_src_url_id": "837946887319638016",
    "date_logged": "5 Mar 2017",
    "url_set": [
      "https://arxiv.org/abs/1703.00548"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/haldaume3/status/838076427945795584",
    "tw_src_url_id": "838076427945795584",
    "date_logged": "5 Mar 2017",
    "url_set": null
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/840843682559492097",
    "tw_src_url_id": "840843682559492097",
    "date_logged": "12 Mar 2017",
    "url_set": [
      "http://zmjones.com/static/statistical-learning/hornik-nn-1991.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DeepMindAI/status/841699974253563904",
    "tw_src_url_id": "841699974253563904",
    "date_logged": "14 Mar 2017",
    "url_set": [
      "http://www.pnas.org/content/early/2017/03/13/1611835114.abstract"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/846166073858756608",
    "tw_src_url_id": "846166073858756608",
    "date_logged": "27 Mar 2017",
    "url_set": [
      "https://arxiv.org/abs/1703.08537"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MelMitchell1/status/845445618470273024",
    "tw_src_url_id": "845445618470273024",
    "date_logged": "29 Mar 2017",
    "url_set": [
      "https://twitter.com/mtrc/status/845312746308734976"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ACMRecSys/status/847401086067462145",
    "tw_src_url_id": "847401086067462145",
    "date_logged": "30 Mar 2017",
    "url_set": [
      "http://j.mp/2nOOHy2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/847888177411088384",
    "tw_src_url_id": "847888177411088384",
    "date_logged": "31 Mar 2017",
    "url_set": [
      "http://www.cs.cmu.edu/~rsalakhu/talk_GA_Simons_pdf.pdf",
      "https://simons.berkeley.edu/talks/russ-salakhutdinov-2017-3-29"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/juliabloggers/status/840945391377960960",
    "tw_src_url_id": "840945391377960960",
    "date_logged": "1 Apr 2017",
    "url_set": [
      "http://www.juliabloggers.com/more-dots-syntactic-loop-fusion-in-julia/?utm_source=ReviveOldPost&utm_medium=social&utm_campaign=ReviveOldPost"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KristofferC89/status/835906848221974530",
    "tw_src_url_id": "835906848221974530",
    "date_logged": "1 Apr 2017",
    "url_set": [
      "http://kristofferc.github.io/post/tokenize/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StackOverflowR/status/818218384898736128",
    "tw_src_url_id": "818218384898736128",
    "date_logged": "1 Apr 2017",
    "url_set": [
      "http://bit.ly/2isDFZS"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SingularityApp/status/820306603719069696",
    "tw_src_url_id": "820306603719069696",
    "date_logged": "1 Apr 2017",
    "url_set": [
      "https://twitter.com/gmkurtzer/status/820306131788570624"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/peterfalkingham/status/846736544333475840",
    "tw_src_url_id": "846736544333475840",
    "date_logged": "1 Apr 2017",
    "url_set": [
      "http://archer.ac.uk/casestudies/ARCHER_casestudy_dinosaur.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/849087111189975040",
    "tw_src_url_id": "849087111189975040",
    "date_logged": "3 Apr 2017",
    "url_set": [
      "https://arxiv.org/abs/1704.00330"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Hal24k/status/848829119156584448",
    "tw_src_url_id": "848829119156584448",
    "date_logged": "3 Apr 2017",
    "url_set": [
      "https://smartcitiesworld.net/news/ibm-patents-cognitive-systems-for-self-driving-vehicles-1537"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RanjayKrishna/status/818199235896037376",
    "tw_src_url_id": "818199235896037376",
    "date_logged": "5 Apr 2017",
    "url_set": [
      "https://goo.gl/nP1bWA",
      "https://goo.gl/JRoc7x"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shakir_za/status/851327048027181056",
    "tw_src_url_id": "851327048027181056",
    "date_logged": "10 Apr 2017",
    "url_set": [
      "https://twitter.com/statmlpapers/status/851231703406399492"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rupspace/status/852138255747342342",
    "tw_src_url_id": "852138255747342342",
    "date_logged": "13 Apr 2017",
    "url_set": [
      "http://people.idsia.ch/~rupesh/files/INIETH_12042017.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bryan_johnson/status/824107779732439040",
    "tw_src_url_id": "824107779732439040",
    "date_logged": "13 Apr 2017",
    "url_set": [
      "https://www.bloomberg.com/news/articles/2017-01-16/ai-pioneer-wants-to-build-the-renaissance-machine-of-the-future"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Smerity/status/799388472683266048",
    "tw_src_url_id": "799388472683266048",
    "date_logged": "13 Apr 2017",
    "url_set": [
      "http://smerity.com/articles/2016/google_nmt_arch.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hypotext/status/850053866708238336",
    "tw_src_url_id": "850053866708238336",
    "date_logged": "17 Apr 2017",
    "url_set": [
      "http://www.aaai.org/ojs/index.php/aimagazine/article/view/2271"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/854222709953187840",
    "tw_src_url_id": "854222709953187840",
    "date_logged": "18 Apr 2017",
    "url_set": [
      "http://www.abigailsee.com/2017/04/16/taming-rnns-for-better-summarization.html",
      "https://twitter.com/hardmaru/status/854206431762948096"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yoavgo/status/854241146947633156",
    "tw_src_url_id": "854241146947633156",
    "date_logged": "18 Apr 2017",
    "url_set": [
      "https://twitter.com/roeeaharoni/status/854240238826291200"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gambsgambs/status/854337422909472768",
    "tw_src_url_id": "854337422909472768",
    "date_logged": "18 Apr 2017",
    "url_set": [
      "https://twitter.com/gneubig/status/854322466193387520"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KaiLashArul/status/855185323650940928",
    "tw_src_url_id": "855185323650940928",
    "date_logged": "22 Apr 2017",
    "url_set": [
      "http://djm.cc/library/Calculus_Made_Easy_Thompson.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/857400839295651840",
    "tw_src_url_id": "857400839295651840",
    "date_logged": "26 Apr 2017",
    "url_set": [
      "https://arxiv.org/abs/1704.08012"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/857392721299951620",
    "tw_src_url_id": "857392721299951620",
    "date_logged": "27 Apr 2017",
    "url_set": [
      "http://ift.tt/2psE85a"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/858035160931020801",
    "tw_src_url_id": "858035160931020801",
    "date_logged": "28 Apr 2017",
    "url_set": [
      "https://twitter.com/miles_brundage/status/857770813319258112"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/johnplattml/status/858088303412658176",
    "tw_src_url_id": "858088303412658176",
    "date_logged": "28 Apr 2017",
    "url_set": [
      "https://link.springer.com/journal/11263/123/1/page/1"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/858046929166622720",
    "tw_src_url_id": "858046929166622720",
    "date_logged": "28 Apr 2017",
    "url_set": [
      "https://drive.google.com/open?id=0B16RwCMQqrtdVno2b1lxM3E0UHc",
      "https://twitter.com/TerryUm_ML/status/858045180196384768"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/PJ_Muncaster/status/858199369081737216",
    "tw_src_url_id": "858199369081737216",
    "date_logged": "28 Apr 2017",
    "url_set": [
      "https://youtu.be/dTGthmNmrK4"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Pinboard/status/854839763127287809",
    "tw_src_url_id": "854839763127287809",
    "date_logged": "6 May 2017",
    "url_set": [
      "http://idlewords.com/talks/build_a_better_monster.htm"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/862020981979701248",
    "tw_src_url_id": "862020981979701248",
    "date_logged": "9 May 2017",
    "url_set": [
      "https://arxiv.org/abs/1705.01509"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/poolio/status/862127074676428800",
    "tw_src_url_id": "862127074676428800",
    "date_logged": "9 May 2017",
    "url_set": [
      "https://arxiv.org/abs/1705.03387"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/balajiln/status/867735603982594049",
    "tw_src_url_id": "867735603982594049",
    "date_logged": "25 May 2017",
    "url_set": [
      "https://twitter.com/scott_linderman/status/867484960462184449"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gneubig/status/867051056328519680",
    "tw_src_url_id": "867051056328519680",
    "date_logged": "27 May 2017",
    "url_set": [
      "https://arxiv.org/abs/1705.07860"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/868989572302209024",
    "tw_src_url_id": "868989572302209024",
    "date_logged": "29 May 2017",
    "url_set": [
      "http://ift.tt/2r2XjTb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kdnuggets/status/869584702516101124",
    "tw_src_url_id": "869584702516101124",
    "date_logged": "30 May 2017",
    "url_set": [
      "http://ow.ly/xr7030b80eE"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/echen/status/869954984716128256",
    "tw_src_url_id": "869954984716128256",
    "date_logged": "31 May 2017",
    "url_set": [
      "http://blog.echen.me/2017/05/30/exploring-lstms/",
      "http://blog.echen.me/lstm-explorer/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hmason/status/870091774731186176",
    "tw_src_url_id": "870091774731186176",
    "date_logged": "31 May 2017",
    "url_set": [
      "https://twitter.com/echen/status/869954984716128256"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bgoncalves/status/871062695780507648",
    "tw_src_url_id": "871062695780507648",
    "date_logged": "3 Jun 2017",
    "url_set": [
      "http://bit.ly/2qPuypv"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/876603426200834048",
    "tw_src_url_id": "876603426200834048",
    "date_logged": "19 Jun 2017",
    "url_set": [
      "https://arxiv.org/abs/1706.05137"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NandoDF/status/877441188697169920",
    "tw_src_url_id": "877441188697169920",
    "date_logged": "21 Jun 2017",
    "url_set": [
      "https://arxiv.org/abs/1703.05175"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/877012832033931265",
    "tw_src_url_id": "877012832033931265",
    "date_logged": "21 Jun 2017",
    "url_set": [
      "https://arxiv.org/abs/1706.05394"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxivml/status/854180621572288512",
    "tw_src_url_id": "854180621572288512",
    "date_logged": "21 Jun 2017",
    "url_set": [
      "https://arxiv.org/abs/1704.04861"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/masahiro_sakai/status/875921303886327808",
    "tw_src_url_id": "875921303886327808",
    "date_logged": "21 Jun 2017",
    "url_set": [
      "https://plus.google.com/+MasahiroSakai/posts/GXwdqBN9nqd"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/878335816682151936",
    "tw_src_url_id": "878335816682151936",
    "date_logged": "24 Jun 2017",
    "url_set": [
      "https://github.com/jaesik817/SequentialData-GAN"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/heiga_zen/status/876851012102959107",
    "tw_src_url_id": "876851012102959107",
    "date_logged": "24 Jun 2017",
    "url_set": [
      "http://www.dtic.upf.edu/~mblaauw/IS2017_NPSS/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/852436873251352576",
    "tw_src_url_id": "852436873251352576",
    "date_logged": "24 Jun 2017",
    "url_set": [
      "https://arxiv.org/pdf/1704.03809.pdf",
      "http://www.dtic.upf.edu/~mblaauw/IS2017_NPSS/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shinya7y/status/877135416398299136",
    "tw_src_url_id": "877135416398299136",
    "date_logged": "25 Jun 2017",
    "url_set": [
      "https://arxiv.org/abs/1612.08242",
      "https://twitter.com/hara_pets/status/877108372926906369"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dataandme/status/879718733383700480",
    "tw_src_url_id": "879718733383700480",
    "date_logged": "27 Jun 2017",
    "url_set": [
      "http://buff.ly/2sNlwxO",
      "http://linear.axler.net/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/884940631075954688",
    "tw_src_url_id": "884940631075954688",
    "date_logged": "12 Jul 2017",
    "url_set": [
      "https://arxiv.org/abs/1707.03141"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Kaplanyan/status/928125859378053120",
    "tw_src_url_id": "928125859378053120",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "http://openaccess.thecvf.com/content_iccv_2017/html/Palazzo_Generative_Adversarial_Networks_ICCV_2017_paper.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/somnirons/status/928201236570148864",
    "tw_src_url_id": "928201236570148864",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.02448"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pmddomingos/status/925567489483739136",
    "tw_src_url_id": "925567489483739136",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.11573"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SuryaGanguli/status/928343972531130369",
    "tw_src_url_id": "928343972531130369",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02282"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/volkuleshov/status/928437454364798976",
    "tw_src_url_id": "928437454364798976",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02679"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/riashatislam/status/910828077239894017",
    "tw_src_url_id": "910828077239894017",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1709.06560.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ToniCreswell/status/928567974386167808",
    "tw_src_url_id": "928567974386167808",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02879"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/evolvingstuff/status/928462179484893190",
    "tw_src_url_id": "928462179484893190",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02326"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/agibiansky/status/928668300627685376",
    "tw_src_url_id": "928668300627685376",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02782"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/917914709961125889",
    "tw_src_url_id": "917914709961125889",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.03667"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yasamanbb/status/925911202630213633",
    "tw_src_url_id": "925911202630213633",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00165"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dgolumbia/status/929004271235936256",
    "tw_src_url_id": "929004271235936256",
    "date_logged": "10 Nov 2017",
    "url_set": [
      "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3067737"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dgolumbia/status/929005858469634048",
    "tw_src_url_id": "929005858469634048",
    "date_logged": "10 Nov 2017",
    "url_set": [
      "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3067737"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/andrewgwils/status/928759089089441792",
    "tw_src_url_id": "928759089089441792",
    "date_logged": "11 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1705.09558",
      "https://github.com/andrewgordonwilson/bayesgan"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Numenta/status/929039085099827201",
    "tw_src_url_id": "929039085099827201",
    "date_logged": "11 Nov 2017",
    "url_set": [
      "https://numenta.com/assets/pdf/whitepapers/Hawkins1986.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DavidDuvenaud/status/929127377413836800",
    "tw_src_url_id": "929127377413836800",
    "date_logged": "12 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00123"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/etagust/status/927958640073551873",
    "tw_src_url_id": "927958640073551873",
    "date_logged": "12 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.01970"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeublanc/status/930065919249997824",
    "tw_src_url_id": "930065919249997824",
    "date_logged": "13 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03902"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deliprao/status/929905233882263552",
    "tw_src_url_id": "929905233882263552",
    "date_logged": "13 Nov 2017",
    "url_set": [
      "https://twitter.com/arxiv_cscl/status/929901869056569344"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/srchvrs/status/930414277097385985",
    "tw_src_url_id": "930414277097385985",
    "date_logged": "14 Nov 2017",
    "url_set": [
      "https://github.com/AdeDZY/K-NRM"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bgoncalves/status/930451508063334400",
    "tw_src_url_id": "930451508063334400",
    "date_logged": "14 Nov 2017",
    "url_set": [
      "http://bit.ly/2yz6vA2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/930647809707073536",
    "tw_src_url_id": "930647809707073536",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04837"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/930629503730245632",
    "tw_src_url_id": "930629503730245632",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05189"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/avdnoord/status/930796016860884992",
    "tw_src_url_id": "930796016860884992",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://avdnoord.github.io/homepage/slides/SANE2017.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/trustswz/status/930843795834404871",
    "tw_src_url_id": "930843795834404871",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1706.00388.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearning4j/status/930877495104167936",
    "tw_src_url_id": "930877495104167936",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1708.06832"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/930089129181896704",
    "tw_src_url_id": "930089129181896704",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://sites.google.com/view/deep-rl-bootcamp/lectures"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hugo_larochelle/status/930849474011787265",
    "tw_src_url_id": "930849474011787265",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04340",
      "https://arxiv.org/abs/1711.04043"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/930643330001784833",
    "tw_src_url_id": "930643330001784833",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "http://ift.tt/2zZWeRV"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SuryaGanguli/status/930878942679986177",
    "tw_src_url_id": "930878942679986177",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04735"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NicholasStrayer/status/930931803766116353",
    "tw_src_url_id": "930931803766116353",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00165"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/andrewgwils/status/930934702151753729",
    "tw_src_url_id": "930934702151753729",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03481",
      "https://github.com/kd383/GPML_SLD"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/930882103016910850",
    "tw_src_url_id": "930882103016910850",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00937",
      "https://avdnoord.github.io/homepage/vqvae/",
      "https://github.com/nakosung/VQ-VAE",
      "https://github.com/hiwonjoon/tf-vqvae"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/930976829644722176",
    "tw_src_url_id": "930976829644722176",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05408"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/930973207091404802",
    "tw_src_url_id": "930973207091404802",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05541"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/931188501256716288",
    "tw_src_url_id": "931188501256716288",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05717"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shakir_za/status/931286215235575808",
    "tw_src_url_id": "931286215235575808",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://youtu.be/JrO5fSskISY",
      "https://twitter.com/shakir_za/status/904767596528103425"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/930979884784111616",
    "tw_src_url_id": "930979884784111616",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05597"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Tim_Dettmers/status/931094001717075968",
    "tw_src_url_id": "931094001717075968",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://twitter.com/jeremyphoward/status/931003982574624768"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/931389227543117824",
    "tw_src_url_id": "931389227543117824",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://twitter.com/jesseengel/status/931333365386526721"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/santoroAI/status/931444474563256320",
    "tw_src_url_id": "931444474563256320",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05859"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DeepMindAI/status/930831745808830465",
    "tw_src_url_id": "930831745808830465",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04574"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ylecun/status/902862200074797057",
    "tw_src_url_id": "902862200074797057",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "http://fb.me/3VB7eFwYJ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/931337456208752640",
    "tw_src_url_id": "931337456208752640",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.06006"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chrisdonahuey/status/931606570734985216",
    "tw_src_url_id": "931606570734985216",
    "date_logged": "18 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05747"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ErmiaBivatan/status/931945320468176902",
    "tw_src_url_id": "931945320468176902",
    "date_logged": "18 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=EATWLTyLfmc&list=PLLHTzKZzVU9e37Jq7DPut8In7MYZZ7uan&sns=tw"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/iamtrask/status/924774330046787590",
    "tw_src_url_id": "924774330046787590",
    "date_logged": "18 Nov 2017",
    "url_set": [
      "https://openreview.net/pdf?id=r1ayG7WRZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xtimv/status/903631028601970692",
    "tw_src_url_id": "903631028601970692",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "http://www.cis.upenn.edu/~danroth/Teaching/CIS-700-006/papers.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/egrefen/status/930635955517739008",
    "tw_src_url_id": "930635955517739008",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04574"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/931365098924445697",
    "tw_src_url_id": "931365098924445697",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.06178"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/katsuhitosudoh/status/932425108542468096",
    "tw_src_url_id": "932425108542468096",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03688"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/857546489047941120",
    "tw_src_url_id": "857546489047941120",
    "date_logged": "20 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=rJqBEPcxe"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/markus_with_k/status/932188451176316928",
    "tw_src_url_id": "932188451176316928",
    "date_logged": "20 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=xfyK03MEZ9Q"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/932903241213448193",
    "tw_src_url_id": "932903241213448193",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.06788"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/fpedregosa/status/927980023750959104",
    "tw_src_url_id": "927980023750959104",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1707.06468.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/benhamner/status/932664335515766785",
    "tw_src_url_id": "932664335515766785",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.kaggle.com/annavictoria/ml-friendly-public-datasets/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gneubig/status/913532604447625216",
    "tw_src_url_id": "913532604447625216",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://youtu.be/MhTMgFvoaD8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jurafsky/status/902277943618965504",
    "tw_src_url_id": "902277943618965504",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "http://web.stanford.edu/~jurafsky/slp3/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chiheb_tr/status/933001078198751233",
    "tw_src_url_id": "933001078198751233",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://goo.gl/C7koAp"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KriegeskorteLab/status/933020715695132672",
    "tw_src_url_id": "933020715695132672",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.pathlms.com/ohbm/courses/5158/sections/7756/video_presentations/75726"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StephenPiment/status/933084403470708736",
    "tw_src_url_id": "933084403470708736",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.dropbox.com/s/s07cglx78ll3wlz/Skymind_Deep_Learning.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/seb_ruder/status/933109905854271488",
    "tw_src_url_id": "933109905854271488",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://pdfs.semanticscholar.org/c490/d69c58789e381c9a33771f506bddd3189bcd.pdf?_ga=2.12033906.793091057.1511294819-1298700977.1504975548"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml4a_/status/932983481172447233",
    "tw_src_url_id": "932983481172447233",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://ml4a.github.io/ml4a/neural_networks/",
      "https://ml4a.github.io/ml4a/looking_inside_neural_nets/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/lintool/status/930460130247921664",
    "tw_src_url_id": "930460130247921664",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=Mqt8fs6ZbHk",
      "https://twitter.com/lintool/status/928640633132212229"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/etzioni/status/933016315945558016",
    "tw_src_url_id": "933016315945558016",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.semanticscholar.org/paper/A-Berkeley-View-of-Systems-Challenges-for-AI-Stoica-Song/c490d69c58789e381c9a33771f506bddd3189bcd?tab=abstract"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/932798325748678656",
    "tw_src_url_id": "932798325748678656",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.07076"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TheAshenLight/status/932803780147580928",
    "tw_src_url_id": "932803780147580928",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05144v2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/932989676998230016",
    "tw_src_url_id": "932989676998230016",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02604"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/madebyollin/status/932732961211817985",
    "tw_src_url_id": "932732961211817985",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "http://goo.gl/ap6M2Q"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AndrewLBeam/status/933068292004163584",
    "tw_src_url_id": "933068292004163584",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.07274",
      "https://research.googleblog.com/2017/11/understanding-medical-conversations.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kdexd/status/927981459176013824",
    "tw_src_url_id": "927981459176013824",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=HJWLfGWRb&noteId=HJWLfGWRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thomaskipf/status/933247985479118850",
    "tw_src_url_id": "933247985479118850",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.07971"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/fhuszar/status/933345925753462784",
    "tw_src_url_id": "933345925753462784",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1412.1193"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/OriolVinyalsML/status/933435561326628865",
    "tw_src_url_id": "933435561326628865",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://deepmind.com/blog/high-fidelity-speech-synthesis-wavenet/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/933553181711204353",
    "tw_src_url_id": "933553181711204353",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "http://incompleteideas.net/sutton/book/bookdraft2017nov5.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SmithaMilli/status/925206956255481861",
    "tw_src_url_id": "925206956255481861",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1702.08892"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ajmooch/status/933695741914177536",
    "tw_src_url_id": "933695741914177536",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08141",
      "https://github.com/ajbrock/BoilerPlate/blob/master/Models/WRN_shift2.py"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/933745130795872256",
    "tw_src_url_id": "933745130795872256",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08014"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GaryMarcus/status/933722575456305152",
    "tw_src_url_id": "933722575456305152",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "http://www.jair.org/media/5339/live-5339-10113-jair.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hamadakoichi/status/682561308303032320",
    "tw_src_url_id": "682561308303032320",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "http://bit.ly/1OyWyID"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rndmcnlly/status/933046252094320641",
    "tw_src_url_id": "933046252094320641",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://adamsmith.as/papers/KEG-18_paper_4.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xbresson/status/933876005927731200",
    "tw_src_url_id": "933876005927731200",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://github.com/fmonti/mgcnn"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AdaptiveAgents/status/933017417869119489",
    "tw_src_url_id": "933017417869119489",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://buff.ly/2B3kvUb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/839199271085883394",
    "tw_src_url_id": "839199271085883394",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1703.01619"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dustinvtran/status/934154354587721728",
    "tw_src_url_id": "934154354587721728",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "http://approximateinference.org/accepted/",
      "http://approximateinference.org/program/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/934212109180788736",
    "tw_src_url_id": "934212109180788736",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=pPN8d0E3900",
      "https://www.slideshare.net/aureliengeron/introduction-to-capsule-networks-capsnets"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/933985221313142784",
    "tw_src_url_id": "933985221313142784",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1710.08717.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/933618138947641344",
    "tw_src_url_id": "933618138947641344",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.08037.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BrettIsraelsen/status/933803907360342016",
    "tw_src_url_id": "933803907360342016",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03846"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/933526955361579008",
    "tw_src_url_id": "933526955361579008",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08042"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearningldn/status/934433058375323648",
    "tw_src_url_id": "934433058375323648",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://github.com/oxford-cs-deepnlp-2017/lectures"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/934512024201113600",
    "tw_src_url_id": "934512024201113600",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "http://papers.nips.cc/paper/6985-learning-deep-structured-multi-scale-features-using-attention-gated-crfs-for-contour-prediction.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kikko_fr/status/934516655648067584",
    "tw_src_url_id": "934516655648067584",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1611.04849",
      "https://github.com/Joker316701882/Salience-Object-Detection"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/934708311332610048",
    "tw_src_url_id": "934708311332610048",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1710.01691.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/934787313967628288",
    "tw_src_url_id": "934787313967628288",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "http://openaccess.thecvf.com/content_cvpr_2017/papers/Soltani_Synthesizing_3D_Shapes_CVPR_2017_paper.pdf",
      "https://github.com/Amir-Arsalan/Synthesize3DviaDepthOrSil",
      "https://twitter.com/Amir_Arsalan_/status/934784831162118149"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/trustswz/status/934782347265871872",
    "tw_src_url_id": "934782347265871872",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "http://www.themtank.org/a-year-in-computer-vision"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/934590173752410113",
    "tw_src_url_id": "934590173752410113",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1402.3722.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/seb_ruder/status/934774910899118081",
    "tw_src_url_id": "934774910899118081",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://www.slideshare.net/SebastianRuder/optimization-for-deep-learning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/m__dehghani/status/934498688231231488",
    "tw_src_url_id": "934498688231231488",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00313"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/truyenoz/status/932570624072990721",
    "tw_src_url_id": "932570624072990721",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://truyentran.github.io/acml17-tute.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kcimc/status/934878673399721984",
    "tw_src_url_id": "934878673399721984",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "http://www.robots.ox.ac.uk/~vgg/data/facevalue/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/934966693763444736",
    "tw_src_url_id": "934966693763444736",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1704.03732"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RotekSong/status/931366535922253824",
    "tw_src_url_id": "931366535922253824",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.06025"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thomaskipf/status/931492966543380480",
    "tw_src_url_id": "931492966543380480",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=BJj6qGbRW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/santoroAI/status/931444474563256320",
    "tw_src_url_id": "931444474563256320",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05859"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thinkmariya/status/934982866064347137",
    "tw_src_url_id": "934982866064347137",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://www.youtube.com/user/neubig"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/935071064765468673",
    "tw_src_url_id": "935071064765468673",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08936"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Reza_Zadeh/status/935045205312413697",
    "tw_src_url_id": "935045205312413697",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.09020.pdf",
      "https://github.com/yunjey/StarGAN"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cscv/status/935081119791374337",
    "tw_src_url_id": "935081119791374337",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08875"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aeronlaffere/status/935176221100474368",
    "tw_src_url_id": "935176221100474368",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08856"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/934959435247525888",
    "tw_src_url_id": "934959435247525888",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08534"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/934959876467335168",
    "tw_src_url_id": "934959876467335168",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=S1EfylZ0Z",
      "https://openreview.net/forum?id=Hy7EPh10W"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/934965589633888256",
    "tw_src_url_id": "934965589633888256",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "http://ift.tt/2A7teV5"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jesseengel/status/931333365386526721",
    "tw_src_url_id": "931333365386526721",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.05772",
      "http://goo.gl/STGMGx"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/awnihannun/status/928130665568124928",
    "tw_src_url_id": "928130665568124928",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.00043.pdf",
      "https://arxiv.org/pdf/1711.02281.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/awnihannun/status/914177019813830656",
    "tw_src_url_id": "914177019813830656",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1709.07814.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KaiLashArul/status/935439263864410112",
    "tw_src_url_id": "935439263864410112",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09784"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/janleike/status/935541779428007936",
    "tw_src_url_id": "935541779428007936",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://deepmind.com/blog/specifying-ai-safety-problems/",
      "https://arxiv.org/pdf/1711.09883.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yoavgo/status/935412054667726849",
    "tw_src_url_id": "935412054667726849",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09576"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StefPac/status/935635620713680898",
    "tw_src_url_id": "935635620713680898",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09784",
      "https://twitter.com/yoavgo/status/935412054667726849"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ericjang11/status/932724125595865088",
    "tw_src_url_id": "932724125595865088",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "http://blog.evjang.com/2017/11/exp-train-gen.html?spref=tw"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jaschasd/status/935682712685260802",
    "tw_src_url_id": "935682712685260802",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09268"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Tom_Ringstrom/status/897105179228725250",
    "tw_src_url_id": "897105179228725250",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=bLqJHjXihK8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hannelita/status/935555046426726400",
    "tw_src_url_id": "935555046426726400",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=ZKrO71KQ9NY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeffclune/status/870686083742183426",
    "tw_src_url_id": "870686083742183426",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1705.07241"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/935808551058067456",
    "tw_src_url_id": "935808551058067456",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10337"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/awnihannun/status/935974282105995264",
    "tw_src_url_id": "935974282105995264",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09534"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bgoncalves/status/935994291402498049",
    "tw_src_url_id": "935994291402498049",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://bit.ly/2ngaAaY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GiorgioPatrini/status/935895122474086403",
    "tw_src_url_id": "935895122474086403",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1707.05589",
      "https://arxiv.org/abs/1709.06560",
      "https://arxiv.org/abs/1711.10337"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/helioRocha_/status/936038860076830720",
    "tw_src_url_id": "936038860076830720",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://j.mp/2Ag1S1e"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/PreferredNet/status/936044995542261760",
    "tw_src_url_id": "936044995542261760",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10168"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049077870981121",
    "tw_src_url_id": "936049077870981121",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2AgPNcu"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049083998859264",
    "tw_src_url_id": "936049083998859264",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2Ag3qZ6"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049086129758209",
    "tw_src_url_id": "936049086129758209",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2AhfYzB"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049041942700038",
    "tw_src_url_id": "936049041942700038",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2h7Ntdr"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/poolio/status/925952595134259200",
    "tw_src_url_id": "925952595134259200",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00464"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AMP_SV/status/935990039669903361",
    "tw_src_url_id": "935990039669903361",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1506.00019.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NicholasStrayer/status/936058216949190656",
    "tw_src_url_id": "936058216949190656",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1707.05589",
      "http://arxiv.org/abs/1711.00165"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/polynoamial/status/935876263402754048",
    "tw_src_url_id": "935876263402754048",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://www.cs.cmu.edu/~noamb/papers/17-NIPS-Safe.pdf",
      "https://www.youtube.com/watch?v=EbKmZLp5HvA"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/936082355395145728",
    "tw_src_url_id": "936082355395145728",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10712"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SashaVNovikov/status/935964067059109889",
    "tw_src_url_id": "935964067059109889",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00811"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shakir_za/status/932209055883583488",
    "tw_src_url_id": "932209055883583488",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://www.cs.cmu.edu/afs/cs/academic/class/15494-s12/readings/ullman-visual-routines.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/936185088114556929",
    "tw_src_url_id": "936185088114556929",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10683"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AdaptiveAgents/status/936188059061772288",
    "tw_src_url_id": "936188059061772288",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://buff.ly/2zGLMi4"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mark_riedl/status/936253089388122113",
    "tw_src_url_id": "936253089388122113",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05313"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ankesh_anand/status/936243127840583682",
    "tw_src_url_id": "936243127840583682",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.11017",
      "https://github.com/HoME-Platform/home-platform",
      "https://home-platform.github.io/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/795438961934143489",
    "tw_src_url_id": "795438961934143489",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "http://ift.tt/2fRSWpB"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dustinvtran/status/936304052035510273",
    "tw_src_url_id": "936304052035510273",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10604"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mblondel_ml/status/936303389960556545",
    "tw_src_url_id": "936303389960556545",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "http://qwone.com/~jason/writing/",
      "https://scholar.google.com/citations?user=TdYaW1cAAAAJ&hl=en"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/random_forests/status/936315222029225985",
    "tw_src_url_id": "936315222029225985",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://github.com/mozilla/DeepSpeech",
      "https://github.com/mozilla/DeepSpeech/releases/tag/v0.1.0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MarkGirolami/status/936462154617692160",
    "tw_src_url_id": "936462154617692160",
    "date_logged": "1 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.11280"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/naivelocus/status/936958415796043778",
    "tw_src_url_id": "936958415796043778",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.10907"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MikeTamir/status/937018726280507394",
    "tw_src_url_id": "937018726280507394",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "http://bit.ly/2mtBUlH"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/domyoriginal/status/937002339319283712",
    "tw_src_url_id": "937002339319283712",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1412.5567.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/baaadas/status/937084854373466112",
    "tw_src_url_id": "937084854373466112",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "https://twitter.com/ermonste/status/937075582046691328"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/erwincoumans/status/937171455703318528",
    "tw_src_url_id": "937171455703318528",
    "date_logged": "3 Dec 2017",
    "url_set": [
      "http://papers.nips.cc/paper/6620-learning-to-see-physics-via-visual-de-animation",
      "https://papers.nips.cc/paper/7040-visual-interaction-networks-learning-a-physics-simulator-from-video",
      "https://nips.cc/Conferences/2017/Schedule?showEvent=8764"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SashaVNovikov/status/935964067059109889",
    "tw_src_url_id": "935964067059109889",
    "date_logged": "3 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00811"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AlisonGopnik/status/933165182892642304",
    "tw_src_url_id": "933165182892642304",
    "date_logged": "3 Dec 2017",
    "url_set": [
      "http://alisongopnik.com/Papers_Alison/TheoryAndReviewPapers.htm"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shimon8282/status/935472668119392256",
    "tw_src_url_id": "935472668119392256",
    "date_logged": "3 Dec 2017",
    "url_set": [
      "http://www.cs.ox.ac.uk/publications/publication11393-abstract.html",
      "https://twitter.com/whi_rl/status/933648557239947264"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/937460704109572096",
    "tw_src_url_id": "937460704109572096",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.11280.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Johannes_Welbl/status/937707693363613696",
    "tw_src_url_id": "937707693363613696",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.06481",
      "http://qangaroo.cs.ucl.ac.uk"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SiddhaGanju/status/937775960895627264",
    "tw_src_url_id": "937775960895627264",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://dl4physicalsciences.github.io/files/nips_dlps_2017_23.pdf",
      "https://twitter.com/KyleCranmer/status/937510128512839680"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mmitchell_ai/status/937737599929663488",
    "tw_src_url_id": "937737599929663488",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.00193"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/lmthang/status/937868844135100416",
    "tw_src_url_id": "937868844135100416",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://www.facebook.com/nipsfoundation/videos/1552610871496813",
      "https://twitter.com/googleresearch/status/937867910525075456"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alexggmatthews/status/937770064450797568",
    "tw_src_url_id": "937770064450797568",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://github.com/GPflow/GPflow",
      "https://papers.nips.cc/paper/6877-convolutional-gaussian-processes.pdf",
      "https://papers.nips.cc/paper/6922-streaming-sparse-gaussian-process-approximations.pdf",
      "https://papers.nips.cc/paper/7045-doubly-stochastic-variational-inference-for-deep-gaussian-processes.pdf",
      "https://papers.nips.cc/paper/7115-identification-of-gaussian-process-state-space-models"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/furlanel/status/938150890912989184",
    "tw_src_url_id": "938150890912989184",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "http://metalearning.ml/papers/matelearn17_furlanello.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/korymath/status/938166908641144832",
    "tw_src_url_id": "938166908641144832",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1705.08947.pdf",
      "https://arxiv.org/pdf/1710.09829.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alexk_z/status/937977559832199169",
    "tw_src_url_id": "937977559832199169",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://www.dropbox.com/s/zdosxw3nc3f1p2r/NIPS-GDL.pdf?dl=0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/928075536341131264",
    "tw_src_url_id": "928075536341131264",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "http://ift.tt/2zrHNoA"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/938188706090856448",
    "tw_src_url_id": "938188706090856448",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://github.com/josipd/torch-submod",
      "http://papers.nips.cc/paper/6702-differentiable-learning-of-submodular-functions"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/938219461886197761",
    "tw_src_url_id": "938219461886197761",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://github.com/sxjscience/HKO-7"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hamadakoichi/status/938202165197148160",
    "tw_src_url_id": "938202165197148160",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://nips.cc/Conferences/2017/Schedule?showParentSession=10022",
      "https://www.facebook.com/nipsfoundation/videos/1553634558061111/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/micahstubbs/status/938433858445369344",
    "tw_src_url_id": "938433858445369344",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03678",
      "https://twitter.com/abursuc/status/938433145392676865"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/938245388858925062",
    "tw_src_url_id": "938245388858925062",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.01815"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gwern/status/938552020482523137",
    "tw_src_url_id": "938552020482523137",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1706.03741",
      "https://pastebin.com/zH2mv0Rx"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ajratner/status/938570589807063040",
    "tw_src_url_id": "938570589807063040",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "http://goo.gl/V2bSBd",
      "http://goo.gl/35ey8m"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ajratner/status/938570735445880832",
    "tw_src_url_id": "938570735445880832",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://goo.gl/Y9yUY3"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nmfeeds/status/938758502750699520",
    "tw_src_url_id": "938758502750699520",
    "date_logged": "7 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.01914"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/938611050794033152",
    "tw_src_url_id": "938611050794033152",
    "date_logged": "7 Dec 2017",
    "url_set": [
      "https://www.dropbox.com/s/fdw7q8mx3x4wr0c/2017_12_xx_NIPS-keynote-final.pdf?dl=0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/938864716486623232",
    "tw_src_url_id": "938864716486623232",
    "date_logged": "7 Dec 2017",
    "url_set": [
      "http://papers.nips.cc/paper/6919-language-modeling-with-recurrent-highway-hypernetworks"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/theophaneweber/status/938518775053279232",
    "tw_src_url_id": "938518775053279232",
    "date_logged": "7 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/lyeskhalil/status/938907443597209600",
    "tw_src_url_id": "938907443597209600",
    "date_logged": "7 Dec 2017",
    "url_set": null
  },
  {
    "tw_src_url": "https://twitter.com/paidicreed/status/939297769113579520",
    "tw_src_url_id": "939297769113579520",
    "date_logged": "8 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05900"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/939266690717646848",
    "tw_src_url_id": "939266690717646848",
    "date_logged": "8 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/anca_dmtrch/status/939223597129777152",
    "tw_src_url_id": "939223597129777152",
    "date_logged": "8 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1705.08039.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/FrankVanHarmele/status/939545836249337857",
    "tw_src_url_id": "939545836249337857",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "http://web.cs.ucla.edu/~kaoru/theoretical-impediments.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JeffDean/status/939533798865231872",
    "tw_src_url_id": "939533798865231872",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "http://learningsys.org/nips17/assets/slides/dean-nips17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jmtomczak/status/939483220474761217",
    "tw_src_url_id": "939483220474761217",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.01312.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jackrusher/status/939414063112736768",
    "tw_src_url_id": "939414063112736768",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://web.stanford.edu/~ngoodman/papers/churchUAI08_rev2.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/939276267077144582",
    "tw_src_url_id": "939276267077144582",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://sites.google.com/view/seq2seq-icml17"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_hylandSL/status/939264078152790017",
    "tw_src_url_id": "939264078152790017",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://github.com/ratschlab/RGAN/blob/master/presentations/nips_ml4h.pdf",
      "https://arxiv.org/abs/1706.02633"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Smerity/status/939612278835445760",
    "tw_src_url_id": "939612278835445760",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1706.04972"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BartWronsk/status/939190176647020544",
    "tw_src_url_id": "939190176647020544",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://research.googleblog.com/2016/11/enhance-raisr-sharp-images-with-machine.html",
      "https://arxiv.org/abs/1711.10700"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NalKalchbrenner/status/939644795894382592",
    "tw_src_url_id": "939644795894382592",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://goo.gl/SspV4Q"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/guyvdb/status/939631606460907520",
    "tw_src_url_id": "939631606460907520",
    "date_logged": "10 Dec 2017",
    "url_set": [
      "http://web.cs.ucla.edu/~guyvdb/papers/XuArxiv17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arshtvk/status/938847449421975552",
    "tw_src_url_id": "938847449421975552",
    "date_logged": "10 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08946",
      "http://arxiv.org/abs/1712.00378"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arshtvk/status/935112991858741248",
    "tw_src_url_id": "935112991858741248",
    "date_logged": "10 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08946"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MaksymDel/status/938925771590127618",
    "tw_src_url_id": "938925771590127618",
    "date_logged": "10 Dec 2017",
    "url_set": [
      "https://youtu.be/OyjXG44j-gs",
      "https://arxiv.org/abs/1705.09655",
      "https://github.com/shentianxiao/language-style-transfer"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SpaceAnubis/status/939805133524803585",
    "tw_src_url_id": "939805133524803585",
    "date_logged": "10 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/deborahhanus/status/939911194806181888",
    "tw_src_url_id": "939911194806181888",
    "date_logged": "10 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/bit_player/status/940047200662405121",
    "tw_src_url_id": "940047200662405121",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://web.cs.ucla.edu/~kaoru/theoretical-impediments.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/940052399665774592",
    "tw_src_url_id": "940052399665774592",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://learningsys.org/nips17/assets/slides/dean-nips17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ankurhandos/status/940202181088677888",
    "tw_src_url_id": "940202181088677888",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.00559.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940404157818785792",
    "tw_src_url_id": "940404157818785792",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2z2tCWq"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940404169235664896",
    "tw_src_url_id": "940404169235664896",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2z2j3mh"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940032751423467520",
    "tw_src_url_id": "940032751423467520",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2yXMcPr"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940032729164406784",
    "tw_src_url_id": "940032729164406784",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2j247O5"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940032723141378049",
    "tw_src_url_id": "940032723141378049",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2zC6aQv"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/940434527033335808",
    "tw_src_url_id": "940434527033335808",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.03779"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mat_kelcey/status/940527181561602048",
    "tw_src_url_id": "940527181561602048",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=A3ekFcZ3KNw"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RDBinns/status/940555511547691010",
    "tw_src_url_id": "940555511547691010",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3086546"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxivml/status/915066805089132544",
    "tw_src_url_id": "915066805089132544",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.00459"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/940231137082925056",
    "tw_src_url_id": "940231137082925056",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://www.facebook.com/nipsfoundation/videos/1554402331317667",
      "https://rockt.github.com/pdf/rocktaschel2017end-slides.pdf",
      "https://rockt.github.io/pdf/rocktaschel2017end-poster.pdf",
      "https://arxiv.org/abs/1705.11040",
      "https://twitter.com/_rockt/status/940229789159436289"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/940627182539358208",
    "tw_src_url_id": "940627182539358208",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "http://bit.ly/2BFVpyg",
      "http://bit.ly/2yiunXz",
      "http://bit.ly/2AMsPYB",
      "http://bit.ly/2yieBfn",
      "http://bit.ly/2AxFtOE"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ankurhandos/status/940548439066243073",
    "tw_src_url_id": "940548439066243073",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.03351.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/adamianou/status/940660587964588033",
    "tw_src_url_id": "940660587964588033",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "http://adamian.github.io/talks/Damianou_NIPS17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kmdouglass/status/940890304382631936",
    "tw_src_url_id": "940890304382631936",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "https://www.osapublishing.org/optica/abstract.cfm?URI=optica-4-11-1437"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/941101760017399808",
    "tw_src_url_id": "941101760017399808",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "http://metalearning.ml/papers/metalearn17_furlanello.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/CSProfKGD/status/941128239182835712",
    "tw_src_url_id": "941128239182835712",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04741"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jekbradbury/status/941145323526791168",
    "tw_src_url_id": "941145323526791168",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04912"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/stanfordnlp/status/941338772569915392",
    "tw_src_url_id": "941338772569915392",
    "date_logged": "14 Dec 2017",
    "url_set": [
      "https://video.ias.edu/machinelearning/2017/1115-ChristopherManning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/941424225046458369",
    "tw_src_url_id": "941424225046458369",
    "date_logged": "14 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.00409"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StrongDuality/status/941401247923318784",
    "tw_src_url_id": "941401247923318784",
    "date_logged": "14 Dec 2017",
    "url_set": [
      "http://supercomputersfordl2017.github.io"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/celiaricoperez/status/941599871697502208",
    "tw_src_url_id": "941599871697502208",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://benjamins.com/#catalog/journals/ts.6.2.06for/details"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arankhanna/status/941418019246497794",
    "tw_src_url_id": "941418019246497794",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://buff.ly/2nWAWiE"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/941386145316745216",
    "tw_src_url_id": "941386145316745216",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04577"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/colinraffel/status/941493451509587969",
    "tw_src_url_id": "941493451509587969",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.05382"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/941487978656010240",
    "tw_src_url_id": "941487978656010240",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.05016"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/934959435247525888",
    "tw_src_url_id": "934959435247525888",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08534"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/941489837399592960",
    "tw_src_url_id": "941489837399592960",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.05055"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DataScienceToni/status/941758118060376064",
    "tw_src_url_id": "941758118060376064",
    "date_logged": "16 Dec 2017",
    "url_set": [
      "https://nlp.stanford.edu/projects/histwords/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/no_identd/status/942086731578396673",
    "tw_src_url_id": "942086731578396673",
    "date_logged": "16 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.07729",
      "https://twitter.com/daniel_bilar/status/922631542526087168"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/941926366924234752",
    "tw_src_url_id": "941926366924234752",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04741"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/942069263376044035",
    "tw_src_url_id": "942069263376044035",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "http://www.cs.cmu.edu/~rsalakhu/NIPS2017_StructureMemoryForDeepRL.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/benbendc/status/869897565936001024",
    "tw_src_url_id": "869897565936001024",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "https://youtu.be/UWuDgY8aHmU"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DeepSpiker/status/942465201147916290",
    "tw_src_url_id": "942465201147916290",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1701.05217.pdf",
      "https://arxiv.org/pdf/1601.04920.pdf",
      "https://arxiv.org/pdf/1512.06293.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/942573586639982592",
    "tw_src_url_id": "942573586639982592",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.05526"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mrdrozdov/status/942816917362040834",
    "tw_src_url_id": "942816917362040834",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://research.fb.com/publications/applied-machine-learning-at-facebook-a-datacenter-infrastructure-perspective/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeffclune/status/942831412364718081",
    "tw_src_url_id": "942831412364718081",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://eng.uber.com/deep-neuroevolution/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/942888880331771904",
    "tw_src_url_id": "942888880331771904",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.02298"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/WilliamWangNLP/status/942917098971414530",
    "tw_src_url_id": "942917098971414530",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "http://www.cs.ucsb.edu/~william/papers/ijcnlp2017.pdf",
      "https://twitter.com/WilliamWangNLP/status/903708618905665536"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hillbig/status/942700314339164161",
    "tw_src_url_id": "942700314339164161",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.07457"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_CV/status/942955359957803008",
    "tw_src_url_id": "942955359957803008",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1703.04332v4"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hamadakoichi/status/942637490002845696",
    "tw_src_url_id": "942637490002845696",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "http://www.iangoodfellow.com/slides/2017-12-09-label.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/943058843994484736",
    "tw_src_url_id": "943058843994484736",
    "date_logged": "19 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.05695"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SethLargo/status/942799426212556800",
    "tw_src_url_id": "942799426212556800",
    "date_logged": "19 Dec 2017",
    "url_set": [
      "http://people.csail.mit.edu/belinkov/assets/pdf/ijcnlp2017-semantics.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/943320739788328960",
    "tw_src_url_id": "943320739788328960",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.07107"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mat_kelcey/status/574590702157369345",
    "tw_src_url_id": "574590702157369345",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1503.00075"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KaiLashArul/status/938597209284730880",
    "tw_src_url_id": "938597209284730880",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.01897"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/943676469775163393",
    "tw_src_url_id": "943676469775163393",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.07576"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Smerity/status/943966738529402880",
    "tw_src_url_id": "943966738529402880",
    "date_logged": "21 Dec 2017",
    "url_set": [
      "https://einstein.ai/research/domain-specific-language-for-automated-rnn-architecture-search",
      "https://arxiv.org/abs/1712.07316"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aeronlaffere/status/943999574976487424",
    "tw_src_url_id": "943999574976487424",
    "date_logged": "21 Dec 2017",
    "url_set": [
      "https://www.sciencedirect.com/science/article/pii/S1053811917310686"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/943676209816395777",
    "tw_src_url_id": "943676209816395777",
    "date_logged": "21 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.07195"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aeronlaffere/status/944402440400588800",
    "tw_src_url_id": "944402440400588800",
    "date_logged": "22 Dec 2017",
    "url_set": [
      "http://www.sciencedirect.com/science/article/pii/0010027781900469"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gabrielpeyre/status/944504901459218432",
    "tw_src_url_id": "944504901459218432",
    "date_logged": "23 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1503.01243"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/944568285726511104",
    "tw_src_url_id": "944568285726511104",
    "date_logged": "23 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.07107.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ericjang11/status/945015672291041280",
    "tw_src_url_id": "945015672291041280",
    "date_logged": "24 Dec 2017",
    "url_set": [
      "http://www.shakirm.com/slides/DeepGenModelsTutorial.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ylecun/status/944426558772727808",
    "tw_src_url_id": "944426558772727808",
    "date_logged": "24 Dec 2017",
    "url_set": [
      "https://fb.me/5PuxFxBh0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/946109795605663745",
    "tw_src_url_id": "946109795605663745",
    "date_logged": "27 Dec 2017",
    "url_set": [
      "https://thecuriousaicompany.com/mean-teacher/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/946571747196915712",
    "tw_src_url_id": "946571747196915712",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09662"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/evolvingstuff/status/946577273984913409",
    "tw_src_url_id": "946577273984913409",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09913"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/946675096302903296",
    "tw_src_url_id": "946675096302903296",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09763",
      "https://github.com/neocxi/pixelsnail-public"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deliprao/status/946669493555564544",
    "tw_src_url_id": "946669493555564544",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://github.com/zeyiwen/thundersvm/blob/master/README.md"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RogerGrosse/status/946790370578501637",
    "tw_src_url_id": "946790370578501637",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.04087",
      "https://arxiv.org/abs/1710.11041",
      "https://arxiv.org/abs/1711.00043"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ogrisel/status/946804929972367360",
    "tw_src_url_id": "946804929972367360",
    "date_logged": "30 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09913"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearning4j/status/946900658141220864",
    "tw_src_url_id": "946900658141220864",
    "date_logged": "31 Dec 2017",
    "url_set": [
      "https://web.stanford.edu/class/cs224n/reports/2761006.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nick_rhinehart/status/947860716849156096",
    "tw_src_url_id": "947860716849156096",
    "date_logged": "Jan 1",
    "url_set": [
      "https://arxiv.org/pdf/1703.06114.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/stochastician/status/948028502812508160",
    "tw_src_url_id": "948028502812508160",
    "date_logged": "Jan 1",
    "url_set": [
      "https://www.nae.edu/Publications/Bridge/176887/176976.aspx"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GaryMarcus/status/948364570120335363",
    "tw_src_url_id": "948364570120335363",
    "date_logged": "Jan 2",
    "url_set": [
      "https://arxiv.org/abs/1801.00631"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/948490336275456000",
    "tw_src_url_id": "948490336275456000",
    "date_logged": "Jan 3",
    "url_set": [
      "https://arxiv.org/abs/1801.00632"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/948599843596812288",
    "tw_src_url_id": "948599843596812288",
    "date_logged": "Jan 3",
    "url_set": [
      "https://arxiv.org/pdf/1712.09344.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ylecun/status/921409820825178114",
    "tw_src_url_id": "921409820825178114",
    "date_logged": "Jan 4",
    "url_set": [
      "http://fb.me/1lQWTLuCY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mircomusolesi/status/948881707880640512",
    "tw_src_url_id": "948881707880640512",
    "date_logged": "Jan 4",
    "url_set": [
      "http://arxiv.org/abs/1711.10171"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mmsltn/status/948369947826114560",
    "tw_src_url_id": "948369947826114560",
    "date_logged": "Jan 4",
    "url_set": [
      "https://arxiv.org/abs/1801.00636"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rishi_raj/status/948223377893941249",
    "tw_src_url_id": "948223377893941249",
    "date_logged": "Jan 5",
    "url_set": [
      "https://www.biorxiv.org/content/early/2018/01/01/240614"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/keunwoochoi/status/949841500690681856",
    "tw_src_url_id": "949841500690681856",
    "date_logged": "Jan 7",
    "url_set": [
      "https://arxiv.org/abs/1712.05577"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/949607721464160258",
    "tw_src_url_id": "949607721464160258",
    "date_logged": "Jan 7",
    "url_set": [
      "https://arxiv.org/abs/1711.02085"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MelodyGuan/status/950283661399617536",
    "tw_src_url_id": "950283661399617536",
    "date_logged": "Jan 8",
    "url_set": [
      "https://arxiv.org/abs/1801.01750"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/950532905863929857",
    "tw_src_url_id": "950532905863929857",
    "date_logged": "Jan 9",
    "url_set": [
      "https://arxiv.org/abs/1801.01586"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_onionesque/status/950604007277498368",
    "tw_src_url_id": "950604007277498368",
    "date_logged": "Jan 9",
    "url_set": [
      "https://arxiv.org/pdf/1801.02144.pdf",
      "https://twitter.com/_onionesque/status/727709668722806784"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_onionesque/status/728004796997832710",
    "tw_src_url_id": "728004796997832710",
    "date_logged": "Jan 9",
    "url_set": [
      "http://colah.github.io/posts/2014-07-Understanding-Convolutions/",
      "http://colah.github.io/posts/2014-12-Groups-Convolution/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/seb_ruder/status/950607053835259904",
    "tw_src_url_id": "950607053835259904",
    "date_logged": "Jan 9",
    "url_set": [
      "http://www.akbc.ws/2017/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nlpmattg/status/950643739734638593",
    "tw_src_url_id": "950643739734638593",
    "date_logged": "Jan 9",
    "url_set": [
      "https://openreview.net/forum?id=S1p31z-Ab",
      "https://arxiv.org/abs/1705.00108"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jmtomczak/status/950859312527798272",
    "tw_src_url_id": "950859312527798272",
    "date_logged": "Jan 9",
    "url_set": [
      "https://arxiv.org/abs/1706.04008"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/katchwreck/status/818312339623555072",
    "tw_src_url_id": "818312339623555072",
    "date_logged": "Jan 9",
    "url_set": [
      "http://www.mitpressjournals.org/doi/abs/10.1162/neco.1995.7.5.889#.WHMPvBsrJEY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/michaelbrundage/status/769044872204587010",
    "tw_src_url_id": "769044872204587010",
    "date_logged": "Jan 10",
    "url_set": [
      "http://arxiv.org/abs/1604.06737"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chibisi/status/951096382886170624",
    "tw_src_url_id": "951096382886170624",
    "date_logged": "Jan 10",
    "url_set": [
      "https://arxiv.org/abs/1609.04747"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Maciej_Kula/status/951183746052644864",
    "tw_src_url_id": "951183746052644864",
    "date_logged": "Jan 10",
    "url_set": [
      "https://openreview.net/pdf?id=BJJsrmfCZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ToniCreswell/status/951451086698811393",
    "tw_src_url_id": "951451086698811393",
    "date_logged": "Jan 11",
    "url_set": [
      "http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8253599"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/951178244757233664",
    "tw_src_url_id": "951178244757233664",
    "date_logged": "Jan 11",
    "url_set": [
      "https://arxiv.org/abs/1801.02774"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/951773636884647938",
    "tw_src_url_id": "951773636884647938",
    "date_logged": "Jan 12",
    "url_set": [
      "https://arxiv.org/abs/1801.03526"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeremyphoward/status/951311463125155841",
    "tw_src_url_id": "951311463125155841",
    "date_logged": "Jan 12",
    "url_set": [
      "https://arxiv.org/abs/1707.09627"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/951748908329439234",
    "tw_src_url_id": "951748908329439234",
    "date_logged": "Jan 12",
    "url_set": [
      "https://arxiv.org/abs/1707.04061v2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SussilloDavid/status/951865882677977088",
    "tw_src_url_id": "951865882677977088",
    "date_logged": "Jan 12",
    "url_set": [
      "https://www.mitpressjournals.org/doi/abs/10.1162/NECO_a_00409"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RichardSocher/status/943974658767859713",
    "tw_src_url_id": "943974658767859713",
    "date_logged": "Jan 14",
    "url_set": [
      "https://einstein.ai/research/domain-specific-language-for-automated-rnn-architecture-search",
      "https://arxiv.org/abs/1712.07316"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/A_Aspuru_Guzik/status/952561702272462848",
    "tw_src_url_id": "952561702272462848",
    "date_logged": "Jan 14",
    "url_set": [
      "http://pubs.acs.org/doi/full/10.1021/acscentsci.7b00572"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Reza_Zadeh/status/952081718365773824",
    "tw_src_url_id": "952081718365773824",
    "date_logged": "Jan 14",
    "url_set": [
      "https://arxiv.org/abs/1711.00740"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dustinvtran/status/952798779576541184",
    "tw_src_url_id": "952798779576541184",
    "date_logged": "Jan 15",
    "url_set": [
      "https://arxiv.org/abs/1801.04016"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NAACLHLT/status/952713880857276416",
    "tw_src_url_id": "952713880857276416",
    "date_logged": "Jan 15",
    "url_set": [
      "https://naacl2018.wordpress.com/2018/01/14/test-of-time-paper-nominations-or-classic-computational-linguistics-papers/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/naivelocus/status/952970860901617667",
    "tw_src_url_id": "952970860901617667",
    "date_logged": "Jan 15",
    "url_set": [
      "http://biorxiv.org/cgi/content/short/247577v1?rss=1"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/peterxichen/status/952831284497211392",
    "tw_src_url_id": "952831284497211392",
    "date_logged": "Jan 15",
    "url_set": [
      "https://arxiv.org/abs/1712.01897"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BigDataMetrics/status/953012124002889728",
    "tw_src_url_id": "953012124002889728",
    "date_logged": "Jan 15",
    "url_set": [
      "http://arxiv.org/abs/1801.04211"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/953089010519375872",
    "tw_src_url_id": "953089010519375872",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1801.04380"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/francoisfleuret/status/953026946291650560",
    "tw_src_url_id": "953026946291650560",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1801.04062"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/953106011312852992",
    "tw_src_url_id": "953106011312852992",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1711.11561",
      "https://fb.me/1QjLyTPi8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hillbig/status/953169767325560833",
    "tw_src_url_id": "953169767325560833",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1801.04540"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/953543590927634433",
    "tw_src_url_id": "953543590927634433",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1801.05394"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/953560317044310016",
    "tw_src_url_id": "953560317044310016",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1711.09268",
      "https://github.com/brain-research/l2hmc"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/adamhrv/status/953628319467102209",
    "tw_src_url_id": "953628319467102209",
    "date_logged": "Jan 17",
    "url_set": [
      "https://github.com/KupynOrest/DeblurGAN",
      "https://arxiv.org/pdf/1711.07064.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/harvey_slash/status/953131292912123904",
    "tw_src_url_id": "953131292912123904",
    "date_logged": "Jan 17",
    "url_set": [
      "https://github.com/harveyslash/Deep-Steganography",
      "http://www.esprockets.com/papers/nips2017.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/953500117851500544",
    "tw_src_url_id": "953500117851500544",
    "date_logged": "Jan 17",
    "url_set": [
      "https://hal.inria.fr/inria-00112631/document"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jmtomczak/status/953750827210076160",
    "tw_src_url_id": "953750827210076160",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1711.00464"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ethancaballero/status/953780840541995008",
    "tw_src_url_id": "953780840541995008",
    "date_logged": "Jan 17",
    "url_set": [
      "https://openreview.net/forum?id=rkQkBnJAb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pfau/status/953775970242187264",
    "tw_src_url_id": "953775970242187264",
    "date_logged": "Jan 17",
    "url_set": [
      "http://papers.nips.cc/paper/4927-sinkhorn-distances-lightspeed-computation-of-optimal-transport"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/peterxichen/status/952831284497211392",
    "tw_src_url_id": "952831284497211392",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1712.01897"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/summerfieldlab/status/952837912084742145",
    "tw_src_url_id": "952837912084742145",
    "date_logged": "Jan 17",
    "url_set": [
      "https://www.biorxiv.org/content/early/2018/01/12/247460"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/whi_rl/status/952871176916881409",
    "tw_src_url_id": "952871176916881409",
    "date_logged": "Jan 17",
    "url_set": [
      "https://twitter.com/whi_rl/status/933647954711404544"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/iyildirim_/status/952733413739581444",
    "tw_src_url_id": "952733413739581444",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/pdf/1801.04016.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/unsorsodicorda/status/951835943534825472",
    "tw_src_url_id": "951835943534825472",
    "date_logged": "Jan 17",
    "url_set": [
      "https://buff.ly/2ASLpgo",
      "https://twitter.com/ToniCreswell/status/951724272275329024"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_erincon/status/953407147001466880",
    "tw_src_url_id": "953407147001466880",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/pdf/1711.11561.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/unsorsodicorda/status/953747235858190336",
    "tw_src_url_id": "953747235858190336",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1712.04741",
      "https://arxiv.org/abs/1801.04540"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/951627936150556672",
    "tw_src_url_id": "951627936150556672",
    "date_logged": "Jan 17",
    "url_set": [
      "http://ift.tt/2FvGcP9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bgoncalves/status/953824281510793216",
    "tw_src_url_id": "953824281510793216",
    "date_logged": "Jan 17",
    "url_set": [
      "http://bit.ly/2DdKqJn"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JamieMurdoch2/status/953823357094412288",
    "tw_src_url_id": "953823357094412288",
    "date_logged": "Jan 18",
    "url_set": [
      "https://arxiv.org/abs/1801.05453"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/954044375230795776",
    "tw_src_url_id": "954044375230795776",
    "date_logged": "Jan 18",
    "url_set": [
      "https://arxiv.org/abs/1801.05746",
      "https://github.com/ternaus/TernausNet"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/954273650315812864",
    "tw_src_url_id": "954273650315812864",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.05895"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeremyphoward/status/954165638989152256",
    "tw_src_url_id": "954165638989152256",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.06146"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xbresson/status/954267103908937728",
    "tw_src_url_id": "954267103908937728",
    "date_logged": "Jan 19",
    "url_set": [
      "https://nips.cc/Conferences/2017/Schedule?showEvent=8735",
      "http://geometricdeeplearning.com/slides/NIPS-GDL.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/evolvingstuff/status/954203397162348546",
    "tw_src_url_id": "954203397162348546",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.06105"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/EmmanuelAmeisen/status/954384341190062086",
    "tw_src_url_id": "954384341190062086",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.06146"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/timnitGebru/status/954905301408415746",
    "tw_src_url_id": "954905301408415746",
    "date_logged": "Jan 20",
    "url_set": [
      "https://openreview.net/pdf?id=ByuP8yZRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ankurhandos/status/955424263288360961",
    "tw_src_url_id": "955424263288360961",
    "date_logged": "Jan 22",
    "url_set": [
      "https://arxiv.org/pdf/1801.06397.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/trustswz/status/955465615858335745",
    "tw_src_url_id": "955465615858335745",
    "date_logged": "Jan 22",
    "url_set": [
      "https://arxiv.org/pdf/1606.09282.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gabrielpeyre/status/955720641461784579",
    "tw_src_url_id": "955720641461784579",
    "date_logged": "Jan 23",
    "url_set": [
      "https://www.youtube.com/watch?v=tDQw21ntR64",
      "http://cvgmt.sns.it/paper/3728/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/955729407045488640",
    "tw_src_url_id": "955729407045488640",
    "date_logged": "Jan 23",
    "url_set": [
      "https://arxiv.org/abs/1801.06700"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Maciej_Kula/status/955841200573075457",
    "tw_src_url_id": "955841200573075457",
    "date_logged": "Jan 23",
    "url_set": [
      "https://arxiv.org/abs/1706.03993",
      "https://github.com/maciejkula/spotlight/tree/master/examples/bloom_embeddings"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xor/status/955864577090244608",
    "tw_src_url_id": "955864577090244608",
    "date_logged": "Jan 23",
    "url_set": [
      "https://arxiv.org/abs/1801.01944"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/honnibal/status/955889497077624833",
    "tw_src_url_id": "955889497077624833",
    "date_logged": "Jan 23",
    "url_set": [
      "https://www.semanticscholar.org/paper/Hash-Kernels-for-Structured-Data-Shi-Petterson/43afc11883fb147ac37b4dc40bf6e7fa5fccf341"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ZehanWang/status/956228296034963456",
    "tw_src_url_id": "956228296034963456",
    "date_logged": "Jan 24",
    "url_set": [
      "https://arxiv.org/abs/1801.05787",
      "https://twitter.com/TwitterEng/status/956225594605289472"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/955978195601362946",
    "tw_src_url_id": "955978195601362946",
    "date_logged": "Jan 24",
    "url_set": [
      "https://arxiv.org/abs/1801.07632"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/955880792365944832",
    "tw_src_url_id": "955880792365944832",
    "date_logged": "Jan 24",
    "url_set": [
      "https://jacobgil.github.io/deeplearning/tensor-decompositions-deep-learning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/761359316502872064",
    "tw_src_url_id": "761359316502872064",
    "date_logged": "Jan 24",
    "url_set": [
      "http://ift.tt/2axGRk9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mmitchell_ai/status/956235654492377088",
    "tw_src_url_id": "956235654492377088",
    "date_logged": "Jan 24",
    "url_set": [
      "https://arxiv.org/abs/1801.07593"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alirahimi0/status/956242762772262912",
    "tw_src_url_id": "956242762772262912",
    "date_logged": "Jan 24",
    "url_set": [
      "http://www.mit.edu/~rakhlin/papers/myths.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/matthen2/status/859573510179401732",
    "tw_src_url_id": "859573510179401732",
    "date_logged": "Jan 25",
    "url_set": [
      "https://arxiv.org/abs/1705.00652"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/davsca1/status/955873631413919744",
    "tw_src_url_id": "955873631413919744",
    "date_logged": "Jan 25",
    "url_set": [
      "https://youtu.be/ow7aw9H4BcA"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/956471612097916929",
    "tw_src_url_id": "956471612097916929",
    "date_logged": "Jan 25",
    "url_set": [
      "http://bit.ly/2GfdDFL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/954227527156772864",
    "tw_src_url_id": "954227527156772864",
    "date_logged": "Jan 25",
    "url_set": [
      "http://www.marekrei.com/blog/paper-summaries/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/936072358636371968",
    "tw_src_url_id": "936072358636371968",
    "date_logged": "Jan 25",
    "url_set": [
      "http://aclweb.org/anthology/I17-1084"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/925211010167910401",
    "tw_src_url_id": "925211010167910401",
    "date_logged": "Jan 25",
    "url_set": [
      "https://goo.gl/evbzZU"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/912149090288521216",
    "tw_src_url_id": "912149090288521216",
    "date_logged": "Jan 25",
    "url_set": [
      "http://arxiv.org/abs/1709.07809"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/871525274533408769",
    "tw_src_url_id": "871525274533408769",
    "date_logged": "Jan 25",
    "url_set": [
      "http://ift.tt/2fx4BdV"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/davsca1/status/955888688357142529",
    "tw_src_url_id": "955888688357142529",
    "date_logged": "Jan 25",
    "url_set": [
      "http://rpg.ifi.uzh.ch/dronet.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/956340722277502981",
    "tw_src_url_id": "956340722277502981",
    "date_logged": "Jan 25",
    "url_set": [
      "http://ift.tt/2DALQ5b",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/theAlexLavin/status/956602814020534272",
    "tw_src_url_id": "956602814020534272",
    "date_logged": "Jan 25",
    "url_set": [
      "http://redwood.berkeley.edu/seminar-info.php?id=369"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AndrewLBeam/status/956604245922467841",
    "tw_src_url_id": "956604245922467841",
    "date_logged": "Jan 25",
    "url_set": [
      "https://arxiv.org/abs/1801.07860"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/daniel_bilar/status/956697884984045571",
    "tw_src_url_id": "956697884984045571",
    "date_logged": "Jan 25",
    "url_set": [
      "http://www.argmin.net/2018/01/25/optics/",
      "https://ml4a.github.io/ml4a/how_neural_networks_are_trained/",
      "http://www.mit.edu/~rakhlin/papers/myths.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ABelopolsky/status/954277236953305088",
    "tw_src_url_id": "954277236953305088",
    "date_logged": "Jan 26",
    "url_set": [
      "https://www.nature.com/articles/s41598-017-18779-9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/uranus_2/status/946628744193523712",
    "tw_src_url_id": "946628744193523712",
    "date_logged": "Jan 26",
    "url_set": [
      "http://jov.arvojournals.org/article.aspx?articleid=2665187"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ARVOJOV/status/953375005433311238",
    "tw_src_url_id": "953375005433311238",
    "date_logged": "Jan 26",
    "url_set": [
      "http://bit.ly/2D9JjL2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ARVOJOV/status/953373058902974466",
    "tw_src_url_id": "953373058902974466",
    "date_logged": "Jan 26",
    "url_set": [
      "http://bit.ly/2DnAEYs"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/doellerlab/status/948153469663350784",
    "tw_src_url_id": "948153469663350784",
    "date_logged": "Jan 26",
    "url_set": [
      "http://www.jneurosci.org/content/early/2017/12/20/JNEUROSCI.0854-17.2017"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/956826992560676868",
    "tw_src_url_id": "956826992560676868",
    "date_logged": "Jan 26",
    "url_set": [
      "https://arxiv.org/abs/1801.08230"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/956985891540688899",
    "tw_src_url_id": "956985891540688899",
    "date_logged": "Jan 26",
    "url_set": [
      "http://www.dougengelbart.org/pubs/augment-3906.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/culurciello/status/957060032578891776",
    "tw_src_url_id": "957060032578891776",
    "date_logged": "Jan 26",
    "url_set": [
      "https://arxiv.org/abs/1801.07365"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kdexd/status/957118418397704192",
    "tw_src_url_id": "957118418397704192",
    "date_logged": "Jan 26",
    "url_set": [
      "https://openreview.net/forum?id=rJqFGTslg"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pfau/status/949738238306025472",
    "tw_src_url_id": "949738238306025472",
    "date_logged": "Jan 27",
    "url_set": [
      "http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.88.3781&rep=rep1&type=pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/timshi_ai/status/957332017401614336",
    "tw_src_url_id": "957332017401614336",
    "date_logged": "Jan 27",
    "url_set": [
      "https://www.slideshare.net/moustaki/deep-learning-for-recommender-systems-86752234"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/teoliphant/status/957137048862945281",
    "tw_src_url_id": "957137048862945281",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/pdf/1712.07897.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SymbolicSound/status/957283756221616128",
    "tw_src_url_id": "957283756221616128",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/pdf/1801.00554.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearning4j/status/942125972526116864",
    "tw_src_url_id": "942125972526116864",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/abs/1712.04741#deeplearning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/risi1979/status/955727283704270848",
    "tw_src_url_id": "955727283704270848",
    "date_logged": "Jan 27",
    "url_set": [
      "http://sebastianrisi.com/wp-content/uploads/merrild_evoapps18.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alexip/status/957360823718088704",
    "tw_src_url_id": "957360823718088704",
    "date_logged": "Jan 27",
    "url_set": [
      "https://buff.ly/2ngwg3J"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Licheng_Yu/status/956991416122728451",
    "tw_src_url_id": "956991416122728451",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/pdf/1801.08186.pdf",
      "http://gpuvision.cs.unc.edu/refer/comprehension"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bobpoekert/status/957780808034496512",
    "tw_src_url_id": "957780808034496512",
    "date_logged": "Jan 28",
    "url_set": [
      "http://proceedings.mlr.press/v70/graves17a/graves17a.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/957899626958344192",
    "tw_src_url_id": "957899626958344192",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.05091"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/davegershgorn/status/958062743004811264",
    "tw_src_url_id": "958062743004811264",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08926v1.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/egrefen/status/958106007254822912",
    "tw_src_url_id": "958106007254822912",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/pdf?id=SkZxCk-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/m__dehghani/status/958094569748525056",
    "tw_src_url_id": "958094569748525056",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=B1X0mzZCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sidfix/status/958101136673857541",
    "tw_src_url_id": "958101136673857541",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=rkfOvGbCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Skiminok/status/958115117228466176",
    "tw_src_url_id": "958115117228466176",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/pdf?id=rywDjg-RW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chriskanan/status/958106488979034112",
    "tw_src_url_id": "958106488979034112",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1711.10563"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dchaplot/status/958111238189469696",
    "tw_src_url_id": "958111238189469696",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08214"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kastnerkyle/status/958009433191256065",
    "tw_src_url_id": "958009433191256065",
    "date_logged": "Jan 29",
    "url_set": [
      "https://www.youtube.com/watch?v=13NVgk3N6Uo#t=27m17s"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/LudovicDenoyer/status/958093507666894848",
    "tw_src_url_id": "958093507666894848",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/pdf?id=rkYTTf-AZ",
      "https://openreview.net/pdf?id=H196sainb",
      "https://openreview.net/pdf?id=ryRh0bb0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958093794355720192",
    "tw_src_url_id": "958093794355720192",
    "date_logged": "Jan 29",
    "url_set": [
      "https://goo.gl/CxgC6k"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alanyttian/status/958099058765201409",
    "tw_src_url_id": "958099058765201409",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=SyqShMZRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/958013753739612160",
    "tw_src_url_id": "958013753739612160",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08570"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/beenwrekt/status/958006582884913152",
    "tw_src_url_id": "958006582884913152",
    "date_logged": "Jan 29",
    "url_set": [
      "https://buff.ly/2nrx1XR"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958099413062230016",
    "tw_src_url_id": "958099413062230016",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=SyUkxxZ0b"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/fchollet/status/958098067001024512",
    "tw_src_url_id": "958098067001024512",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1706.03059"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958095862042828800",
    "tw_src_url_id": "958095862042828800",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=ByOExmWAb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958095620698288128",
    "tw_src_url_id": "958095620698288128",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=S18Su--CW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958094528136663040",
    "tw_src_url_id": "958094528136663040",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=rkZvSe-RZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/moustaki/status/957028437184557056",
    "tw_src_url_id": "957028437184557056",
    "date_logged": "Jan 29",
    "url_set": [
      "https://www.slideshare.net/moustaki/deep-learning-for-recommender-systems-86752234"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jacquesdurden/status/957867345959145472",
    "tw_src_url_id": "957867345959145472",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08639"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_brohrer_/status/957618120935567360",
    "tw_src_url_id": "957618120935567360",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/ftp/arxiv/papers/1708/1708.02122.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/d_serdyuk/status/958102164840288256",
    "tw_src_url_id": "958102164840288256",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1708.06742"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/tdietterich/status/957789798223069184",
    "tw_src_url_id": "957789798223069184",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1711.11561"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JeffDean/status/954860625343098880",
    "tw_src_url_id": "954860625343098880",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1707.07012"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/louisdorard/status/957894334908682240",
    "tw_src_url_id": "957894334908682240",
    "date_logged": "Jan 29",
    "url_set": [
      "https://buff.ly/2Gk1Ki4"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/957788904790413312",
    "tw_src_url_id": "957788904790413312",
    "date_logged": "Jan 29",
    "url_set": [
      "http://ift.tt/2mAG9c2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/957806534783729664",
    "tw_src_url_id": "957806534783729664",
    "date_logged": "Jan 29",
    "url_set": [
      "http://arxiv.org/abs/1801.08898"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dkaushik96/status/957805800554156032",
    "tw_src_url_id": "957805800554156032",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1711.08037"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/957789922592620544",
    "tw_src_url_id": "957789922592620544",
    "date_logged": "Jan 29",
    "url_set": [
      "http://arxiv.org/abs/1801.08577"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/plusepsilon/status/958121466465103873",
    "tw_src_url_id": "958121466465103873",
    "date_logged": "Jan 29",
    "url_set": [
      "https://drive.google.com/file/d/1h8csVOpOaszq89XQtetpEOnVegKy03KN/view"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/drhyrum/status/958068583157743616",
    "tw_src_url_id": "958068583157743616",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08917",
      "https://github.com/endgameinc/gym-malware"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/colinraffel/status/958145224999501824",
    "tw_src_url_id": "958145224999501824",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=S18Su--CW",
      "https://openreview.net/forum?id=Hko85plCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/958145718623113223",
    "tw_src_url_id": "958145718623113223",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1702.08360",
      "http://www.cs.cmu.edu/~rsalakhu/NIPS2017_StructureMemoryForDeepRL.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rao2z/status/957788580436258816",
    "tw_src_url_id": "957788580436258816",
    "date_logged": "Jan 29",
    "url_set": [
      "https://goo.gl/dR8qMK"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aosokin_ml/status/958097360923578369",
    "tw_src_url_id": "958097360923578369",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=HkUR_y-RZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958153598147416064",
    "tw_src_url_id": "958153598147416064",
    "date_logged": "Jan 29",
    "url_set": [
      "http://ift.tt/2nqh0RH",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958153584016871424",
    "tw_src_url_id": "958153584016871424",
    "date_logged": "Jan 29",
    "url_set": [
      "http://ift.tt/2DLXFFv",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/daniellevy__/status/958153443595632640",
    "tw_src_url_id": "958153443595632640",
    "date_logged": "Jan 29",
    "url_set": [
      "https://goo.gl/afzwVr",
      "https://goo.gl/jCruwW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/LiamFedus/status/958155946399854592",
    "tw_src_url_id": "958155946399854592",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=ByOExmWAb&noteId=ByOExmWAb",
      "https://openreview.net/forum?id=ByQpn1ZA-&noteId=ByQpn1ZA-"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/958126226740097024",
    "tw_src_url_id": "958126226740097024",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=Hy6GHpkCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jesseengel/status/958160656821137408",
    "tw_src_url_id": "958160656821137408",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=Sy8XvGb0-"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/958121152441876481",
    "tw_src_url_id": "958121152441876481",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08214",
      "https://twitter.com/dchaplot/status/958111238189469696"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ozansener/status/958169876094369792",
    "tw_src_url_id": "958169876094369792",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=H1aIuk-RW&noteId=H11TdQ44z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/cholodovskis/status/958108677029863424",
    "tw_src_url_id": "958108677029863424",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1710.11089"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/peterjliu/status/958125004989673473",
    "tw_src_url_id": "958125004989673473",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=Hyg0vbWC-",
      "https://openreview.net/forum?id=rkRwGg-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nick_rhinehart/status/958148305996873729",
    "tw_src_url_id": "958148305996873729",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/pdf?id=B1hcZZ-AW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yuqirose/status/958127062656589824",
    "tw_src_url_id": "958127062656589824",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/pdf/1707.01926.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958156435602530304",
    "tw_src_url_id": "958156435602530304",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.09097"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/958196660886298624",
    "tw_src_url_id": "958196660886298624",
    "date_logged": "Jan 30",
    "url_set": [
      "https://www.facebook.com/zacharylipton/posts/10103703142544452"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SashaVNovikov/status/958237309345902592",
    "tw_src_url_id": "958237309345902592",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1711.00811"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chelseabfinn/status/958189515906064384",
    "tw_src_url_id": "958189515906064384",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=HyjC5yWCW",
      "https://openreview.net/forum?id=BJ_UL-k0b",
      "https://openreview.net/forum?id=rk49Mg-CW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/EthanFetaya/status/958179601745960962",
    "tw_src_url_id": "958179601745960962",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1710.07739"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/etagust/status/958277481945018368",
    "tw_src_url_id": "958277481945018368",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=HkXWCMbRW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thoma_gu/status/958178174516396032",
    "tw_src_url_id": "958178174516396032",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=B1l8BtlCb&noteId=HJY-NJ6Hf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mena_gonzalo/status/958109791188078592",
    "tw_src_url_id": "958109791188078592",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=Byt3oJ-0W"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rajarshi_nitc/status/958176073270915072",
    "tw_src_url_id": "958176073270915072",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1711.05851"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/egrefen/status/958106007254822912",
    "tw_src_url_id": "958106007254822912",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/pdf?id=SkZxCk-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/faroit/status/941299988067430400",
    "tw_src_url_id": "941299988067430400",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1712.04555",
      "https://www.audiolabs-erlangen.de/resources/2017-CountNet",
      "https://github.com/faroit/CountNet"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ebetica/status/958102435775631360",
    "tw_src_url_id": "958102435775631360",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=SkT5Yg-RZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GuillaumeLample/status/958265247055433728",
    "tw_src_url_id": "958265247055433728",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=H196sainb",
      "https://openreview.net/forum?id=rkYTTf-AZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/958179044708831232",
    "tw_src_url_id": "958179044708831232",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=ByJHuTgA-&"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chiheb_tr/status/958333719420592129",
    "tw_src_url_id": "958333719420592129",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=H1T2hmZAb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KloudStrife/status/958321189331628033",
    "tw_src_url_id": "958321189331628033",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1602.06725"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BecomingDataSci/status/957665123036028934",
    "tw_src_url_id": "957665123036028934",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1712.04741"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pmddomingos/status/954172808640131072",
    "tw_src_url_id": "954172808640131072",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1711.11561.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MonaJalal_/status/958213523309518849",
    "tw_src_url_id": "958213523309518849",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/pdf?id=Syg-YfWCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MateuszOnAI/status/944241653715472384",
    "tw_src_url_id": "944241653715472384",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1705.08292"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ArthurGretton/status/952902707840462850",
    "tw_src_url_id": "952902707840462850",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.01401"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/oizumim/status/914657170792243201",
    "tw_src_url_id": "914657170792243201",
    "date_logged": "Jan 30",
    "url_set": [
      "https://goo.gl/JJtqa9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/francoisfleuret/status/953026946291650560",
    "tw_src_url_id": "953026946291650560",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.04062"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/954044375230795776",
    "tw_src_url_id": "954044375230795776",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.05746",
      "https://github.com/ternaus/TernausNet"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mjntendency/status/958462698131476483",
    "tw_src_url_id": "958462698131476483",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=SyUkxxZ0b"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dlowd/status/958385570274623488",
    "tw_src_url_id": "958385570274623488",
    "date_logged": "Jan 30",
    "url_set": [
      "http://www.cs.huji.ac.il/~shais/papers/SSSICML08.pdf",
      "https://twitter.com/jackclarksf/status/958321401877925888"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aggielaz/status/958406272138833920",
    "tw_src_url_id": "958406272138833920",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=Hk6WhagRW",
      "https://twitter.com/kroscoo/status/958400549069697025"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/958393881586012160",
    "tw_src_url_id": "958393881586012160",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1711.03953",
      "https://github.com/zihangdai/mos",
      "http://smerity.com/articles/2017/mixture_of_softmaxes.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/957509078984642560",
    "tw_src_url_id": "957509078984642560",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1705.00652"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KordingLab/status/956611779441889280",
    "tw_src_url_id": "956611779441889280",
    "date_logged": "Jan 30",
    "url_set": [
      "https://buff.ly/2EaEOB8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/petewarden/status/951634070911442945",
    "tw_src_url_id": "951634070911442945",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1707.01083.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958153598147416064",
    "tw_src_url_id": "958153598147416064",
    "date_logged": "Jan 30",
    "url_set": [
      "http://ift.tt/2nqh0RH",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/958177288113328129",
    "tw_src_url_id": "958177288113328129",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=S1p31z-Ab&noteId=HkFWLaMrM"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958154084388954114",
    "tw_src_url_id": "958154084388954114",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.09624"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DocXavi/status/958414700643045376",
    "tw_src_url_id": "958414700643045376",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=HkwVAXyCW",
      "https://openreview.net/forum?id=BJj6qGbRW",
      "https://openreview.net/forum?id=B1jscMbAW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/LittleBimble/status/958261337171341312",
    "tw_src_url_id": "958261337171341312",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/pdf?id=SkZxCk-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/LittleBimble/status/930836058555772929",
    "tw_src_url_id": "930836058555772929",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1711.04574"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/liyzhen2/status/958262399815028736",
    "tw_src_url_id": "958262399815028736",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=BkQqq0gRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/liyzhen2/status/958264351382822912",
    "tw_src_url_id": "958264351382822912",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=SJi9WOeRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NeuroAILab/status/958470085655478272",
    "tw_src_url_id": "958470085655478272",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=rkPLzgZAZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nsaphra/status/958342293332811779",
    "tw_src_url_id": "958342293332811779",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1801.09466.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/delliott/status/941316479693262849",
    "tw_src_url_id": "941316479693262849",
    "date_logged": "Jan 30",
    "url_set": [
      "https://github.com/MultimodalNLP/MultimodalNLP.github.io/raw/master/mlr_tutorial.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/vnfrombucharest/status/927720281132630016",
    "tw_src_url_id": "927720281132630016",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1705.07704"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nik0spapp/status/936437662210146305",
    "tw_src_url_id": "936437662210146305",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1707.00896.pdf",
      "https://github.com/idiap/mhan"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958513472286883841",
    "tw_src_url_id": "958513472286883841",
    "date_logged": "Jan 30",
    "url_set": [
      "http://ift.tt/2noWm5v",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/958546179452792832",
    "tw_src_url_id": "958546179452792832",
    "date_logged": "Jan 31",
    "url_set": [
      "https://openreview.net/pdf?id=Hy7fDog0b"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xamat/status/958594542768410625",
    "tw_src_url_id": "958594542768410625",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.07860"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/muellermartin_/status/958532221752655872",
    "tw_src_url_id": "958532221752655872",
    "date_logged": "Jan 31",
    "url_set": null
  },
  {
    "tw_src_url": "https://twitter.com/ankurhandos/status/958686078675931136",
    "tw_src_url_id": "958686078675931136",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1606.03476"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/HrSaghir/status/958604452524711936",
    "tw_src_url_id": "958604452524711936",
    "date_logged": "Jan 31",
    "url_set": [
      "https://openreview.net/forum?id=BJRZzFlRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/958645021288300544",
    "tw_src_url_id": "958645021288300544",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.09710"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958527847169183745",
    "tw_src_url_id": "958527847169183745",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.09859"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958523632061419522",
    "tw_src_url_id": "958523632061419522",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.10112"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dbamman/status/888442413601009664",
    "tw_src_url_id": "888442413601009664",
    "date_logged": "Jan 31",
    "url_set": [
      "http://people.ischool.berkeley.edu/~dbamman/pubs/pdf/emnlp2017_book_segmentation.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/A_Aspuru_Guzik/status/958447824785506304",
    "tw_src_url_id": "958447824785506304",
    "date_logged": "Jan 31",
    "url_set": [
      "http://bit.ly/2DMxnil"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/balajiln/status/958786564733087745",
    "tw_src_url_id": "958786564733087745",
    "date_logged": "Jan 31",
    "url_set": [
      "http://www.gatsby.ucl.ac.uk/~balaji/Understanding-GANs.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/958810123782193152",
    "tw_src_url_id": "958810123782193152",
    "date_logged": "Jan 31",
    "url_set": [
      "http://papers.nips.cc/paper/5899-gradient-estimation-using-stochastic-computation-graphs.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dpkingma/status/958851218205323264",
    "tw_src_url_id": "958851218205323264",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1712.01312"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nickfrosst/status/958836269714497536",
    "tw_src_url_id": "958836269714497536",
    "date_logged": "Jan 31",
    "url_set": [
      "https://github.com/Sarasra/models/tree/master/research/capsules"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/957911957713051648",
    "tw_src_url_id": "957911957713051648",
    "date_logged": "Jan 31",
    "url_set": [
      "http://arxiv.org/abs/1801.08535"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/takeru_miyato/status/958152250135687168",
    "tw_src_url_id": "958152250135687168",
    "date_logged": "Jan 31",
    "url_set": [
      "https://openreview.net/forum?id=B1QRgziT-"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958885508591095808",
    "tw_src_url_id": "958885508591095808",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10198"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958878899919818753",
    "tw_src_url_id": "958878899919818753",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10467"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alex_conneau/status/959104794458718208",
    "tw_src_url_id": "959104794458718208",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1710.04087"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/959148474158600192",
    "tw_src_url_id": "959148474158600192",
    "date_logged": "Feb 1",
    "url_set": [
      "https://openreview.net/pdf?id=H1cWzoxA-&"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958878781812432897",
    "tw_src_url_id": "958878781812432897",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10459"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/santty128/status/959001119480573952",
    "tw_src_url_id": "959001119480573952",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1712.06340"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alex_conneau/status/959102951510994944",
    "tw_src_url_id": "959102951510994944",
    "date_logged": "Feb 1",
    "url_set": [
      "https://openreview.net/pdf?id=B18WgG-CZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kysucix/status/958974809114804225",
    "tw_src_url_id": "958974809114804225",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10585"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kysucix/status/958974809114804225",
    "tw_src_url_id": "958974809114804225",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10585"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alex_conneau/status/959102951510994944",
    "tw_src_url_id": "959102951510994944",
    "date_logged": "Feb 1",
    "url_set": [
      "https://openreview.net/pdf?id=B18WgG-CZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yoavgo/status/959189171872124928",
    "tw_src_url_id": "959189171872124928",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1711.05408"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/959261209001263105",
    "tw_src_url_id": "959261209001263105",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1802.00243"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hillbig/status/959266618638348289",
    "tw_src_url_id": "959266618638348289",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1704.02304"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/959351894551420928",
    "tw_src_url_id": "959351894551420928",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1704.04368"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chriswolfvision/status/959322982349815808",
    "tw_src_url_id": "959322982349815808",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1802.00434",
      "http://densepose.org/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/959214802810822656",
    "tw_src_url_id": "959214802810822656",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1801.10247"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nsaphra/status/959418036045406214",
    "tw_src_url_id": "959418036045406214",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/pdf/1801.07772.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/959428246650720256",
    "tw_src_url_id": "959428246650720256",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1802.00273"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/marcgbellemare/status/959463090738925572",
    "tw_src_url_id": "959463090738925572",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1801.03354"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/959214802810822656",
    "tw_src_url_id": "959214802810822656",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1801.10247"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/959455823817822210",
    "tw_src_url_id": "959455823817822210",
    "date_logged": "Feb 2",
    "url_set": [
      "https://github.com/Mrgemy95/visual-interaction-networks-pytorch",
      "https://deepmind.com/blog/neural-approach-relational-reasoning/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/959526222513561600",
    "tw_src_url_id": "959526222513561600",
    "date_logged": "Feb 2",
    "url_set": [
      "https://openreview.net/forum?id=rkTS8lZAb",
      "https://arxiv.org/abs/1702.08431"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NataliaNeverova/status/959530358613176320",
    "tw_src_url_id": "959530358613176320",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1802.00434",
      "http://densepose.org"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/959654587354550273",
    "tw_src_url_id": "959654587354550273",
    "date_logged": "Feb 3",
    "url_set": [
      "https://github.com/hannw/nlstm",
      "https://twitter.com/evolvingstuff/status/958910029700222978"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GlockerBen/status/959701610640396288",
    "tw_src_url_id": "959701610640396288",
    "date_logged": "Feb 3",
    "url_set": [
      "http://ieeexplore.ieee.org/document/8051114",
      "https://twitter.com/ozanoktay_/status/867419829300600832"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/960153815591915520",
    "tw_src_url_id": "960153815591915520",
    "date_logged": "7h",
    "url_set": [
      "https://arxiv.org/abs/1709.01121"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/951627913190957061",
    "tw_src_url_id": "951627913190957061",
    "date_logged": "5h",
    "url_set": [
      "http://ift.tt/1SinXNz"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dchaplot/status/960221697461932032",
    "tw_src_url_id": "960221697461932032",
    "date_logged": "3h",
    "url_set": [
      "https://arxiv.org/abs/1801.01900"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/b_niranjan/status/959819885063831554",
    "tw_src_url_id": "959819885063831554",
    "date_logged": "3h",
    "url_set": [
      "https://arxiv.org/abs/1711.07611"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JAIR_Editor/status/800537538431778816",
    "tw_src_url_id": "800537538431778816",
    "date_logged": "2h",
    "url_set": [
      "http://bit.ly/2gtxiIz"
    ]
  }
]
```