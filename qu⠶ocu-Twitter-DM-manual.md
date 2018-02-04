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
|`tw_src_url`|`(li div.QuoteTweet-container a.QuoteTweet-link).href`|
|`tw_src_url_id`|`(li div.QuoteTweet-container a.QuoteTweet-link).data-item-id`|
|`tw_src_auth`|`(li div.QuoteTweet-container a.QuoteTweet-link).data-screen-name`|
|`tw_text`|`(li div.QuoteTweet-innerContainer div.tweet-content div.QuoteTweet-text).textContent|
|`date_logged`|`(li div.DirectMessage-footer span.DirectMessage-footerItem span._timestamp).textContent`|
|`url_set`|`map: [(li div.QuoteTweet-container div.QuoteTweet-text span.twitter-timeline-link)], getAttribute('data-expanded-url')`|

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
    tw_src_auth = li.querySelector('div.QuoteTweet-innerContainer').getAttribute('data-screen-name')
    tw_text = li.querySelector('div.QuoteTweet-innerContainer div.tweet-content div.QuoteTweet-text').textContent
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
    tw.push({tw_src_url: tw_src_url, tw_src_url_id: tw_src_url_id, tw_src_auth: tw_src_auth, tw_text: tw_text, date_logged: date_logged, url_set: url_set})
  }
}

copy(tw)
```

## Output

(oops the time check failed, just deleted manually)

- create time - 21:50, Sunday 4 February 2018

```json
[
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/884940631075954688",
    "tw_src_url_id": "884940631075954688",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Meta-Learning with Temporal Convolutions,\" Mishra and Rohaninejad et al., Berkeley/OpenAI: https://arxiv.org/abs/1707.03141 ",
    "date_logged": "12 Jul 2017",
    "url_set": [
      "https://arxiv.org/abs/1707.03141"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Kaplanyan/status/928125859378053120",
    "tw_src_url_id": "928125859378053120",
    "tw_src_auth": "Kaplanyan",
    "tw_text": "Neural networks can be used to infer our thoughts and visualize the category based on EEG input, so far for a predefined set of categories: http://openaccess.thecvf.com/content_iccv_2017/html/Palazzo_Generative_Adversarial_Networks_ICCV_2017_paper.html …",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "http://openaccess.thecvf.com/content_iccv_2017/html/Palazzo_Generative_Adversarial_Networks_ICCV_2017_paper.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/somnirons/status/928201236570148864",
    "tw_src_url_id": "928201236570148864",
    "tw_src_auth": "somnirons",
    "tw_text": "New paper on cortical microcircuits as gated-recurrent neural networks (LSTMs) @iassael @NandoDF  @TPVogels http://arxiv.org/abs/1711.02448  #NIPS17 pic.twitter.com/FCA1BxpKQV",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.02448"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pmddomingos/status/925567489483739136",
    "tw_src_url_id": "925567489483739136",
    "tw_src_auth": "pmddomingos",
    "tw_text": "A new way to do deep learning, using discrete optimization instead of backpropagation: https://arxiv.org/abs/1710.11573 ",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.11573"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SuryaGanguli/status/928343972531130369",
    "tw_src_url_id": "928343972531130369",
    "tw_src_auth": "SuryaGanguli",
    "tw_text": "Our new paper! Learning asymmetric recurrent neural networks thru variational inference https://arxiv.org/abs/1711.02282  w/Yoshua Bengio's group.  #ML #AI",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02282"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/volkuleshov/status/928437454364798976",
    "tw_src_url_id": "928437454364798976",
    "tw_src_auth": "volkuleshov",
    "tw_text": "New paper on black-box learning of undirected models using neural variational inference. Also speeds up sampling and helps estimate the partition function. Our #nips2017 paper is online here: https://arxiv.org/abs/1711.02679  pic.twitter.com/EgrYNKdAoq",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02679"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/riashatislam/status/910828077239894017",
    "tw_src_url_id": "910828077239894017",
    "tw_src_auth": "riashatislam",
    "tw_text": "Excited about our new paper \"Deep Reinforcement Learning that Matters\" with \n@rllabmcgill @MaluubaInc \nhttps://arxiv.org/pdf/1709.06560.pdf …",
    "date_logged": "8 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1709.06560.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ToniCreswell/status/928567974386167808",
    "tw_src_url_id": "928567974386167808",
    "tw_src_auth": "ToniCreswell",
    "tw_text": "LatentPoison - Adversarial Attacks On The Latent Space  https://arxiv.org/abs/1711.02879 ",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02879"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/evolvingstuff/status/928462179484893190",
    "tw_src_url_id": "928462179484893190",
    "tw_src_auth": "evolvingstuff",
    "tw_text": "Sparse Attentive Backtracking: Long-Range Credit Assignment in Recurrent  Networks\n\n\"Sparse Attentive Backtracking learns an attention mechanism over the hidden states of the past and selectively backpropagates through paths with high attention weights.\"\n\nhttps://arxiv.org/abs/1711.02326  pic.twitter.com/tHxjJQZTT1",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02326"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/agibiansky/status/928668300627685376",
    "tw_src_url_id": "928668300627685376",
    "tw_src_auth": "agibiansky",
    "tw_text": "Block sparsity – sparsity but with more regular compute. Awesome paper from folks at Baidu Research! https://arxiv.org/abs/1711.02782 ",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02782"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/917914709961125889",
    "tw_src_url_id": "917914709961125889",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"High-dimensional dynamics of generalization error in neural networks,\" Advani and Saxe: https://arxiv.org/abs/1710.03667 ",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.03667"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yasamanbb/status/925911202630213633",
    "tw_src_url_id": "925911202630213633",
    "tw_src_auth": "yasamanbb",
    "tw_text": "We recently finished a paper, \"Deep Neural Networks as Gaussian Processes,\" https://arxiv.org/abs/1711.00165 . Training without \"training\"! :)",
    "date_logged": "9 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00165"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dgolumbia/status/929004271235936256",
    "tw_src_url_id": "929004271235936256",
    "tw_src_auth": "dgolumbia",
    "tw_text": "\"applying Machine Learning to legal cases should be marked as a jarring imperialism of ML methods into domains associated with a rich history of meaning\" @FrankPasquale Glyn Cashwell https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3067737 …",
    "date_logged": "10 Nov 2017",
    "url_set": [
      "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3067737"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dgolumbia/status/929005858469634048",
    "tw_src_url_id": "929005858469634048",
    "tw_src_auth": "dgolumbia",
    "tw_text": "\"it is a foundational principle of both administrative and evidence law that irrelevant factors should not factor into a decision\" @FrankPasquale Glyn Cashwell https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3067737 …",
    "date_logged": "10 Nov 2017",
    "url_set": [
      "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3067737"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/andrewgwils/status/928759089089441792",
    "tw_src_url_id": "928759089089441792",
    "tw_src_auth": "andrewgwils",
    "tw_text": "Our paper, the Bayesian GAN, is appearing as a spotlight at #nips2017! \nhttps://arxiv.org/abs/1705.09558 \n+code!\nhttps://github.com/andrewgordonwilson/bayesgan …",
    "date_logged": "11 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1705.09558",
      "https://github.com/andrewgordonwilson/bayesgan"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Numenta/status/929039085099827201",
    "tw_src_url_id": "929039085099827201",
    "tw_src_auth": "Numenta",
    "tw_text": "If you are interested in a historical perspective underlying Numenta’s goals, you might enjoy reading this paper @JeffCHawkins wrote thirty years ago. https://numenta.com/assets/pdf/whitepapers/Hawkins1986.pdf … pic.twitter.com/R9bJKsDhTP",
    "date_logged": "11 Nov 2017",
    "url_set": [
      "https://numenta.com/assets/pdf/whitepapers/Hawkins1986.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DavidDuvenaud/status/929127377413836800",
    "tw_src_url_id": "929127377413836800",
    "tw_src_auth": "DavidDuvenaud",
    "tw_text": "RELAX!  Our new gradient estimator handles discrete variables and black-box functions.  Now going to try hard attention, latent graphs, and more RL problems.  https://arxiv.org/abs/1711.00123  by amazing students @wgrathwohl @chlekadl @Yuhu_ai_ @geoffroeder pic.twitter.com/S7cgrbjXQu",
    "date_logged": "12 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00123"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/etagust/status/927958640073551873",
    "tw_src_url_id": "927958640073551873",
    "tw_src_auth": "etagust",
    "tw_text": "Check out our paper on distribution preserving operations for GANs and why we shouldn't use linear interpolation: https://arxiv.org/abs/1711.01970  pic.twitter.com/4J33f2Ynjp",
    "date_logged": "12 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.01970"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeublanc/status/930065919249997824",
    "tw_src_url_id": "930065919249997824",
    "tw_src_auth": "jeublanc",
    "tw_text": "Neural-Symbolic Learning and Reasoning: A Survey & Interpretation. Work in progress, current version @ https://arxiv.org/abs/1711.03902  #ML #AI #AAAI",
    "date_logged": "13 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03902"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deliprao/status/929905233882263552",
    "tw_src_url_id": "929905233882263552",
    "tw_src_auth": "deliprao",
    "tw_text": "Nice! Pushes down perplexities on Penn Treebank and WikiText-2 to 47.69 and 40.68 respectively. https://twitter.com/arxiv_cscl/status/929901869056569344 …",
    "date_logged": "13 Nov 2017",
    "url_set": [
      "https://twitter.com/arxiv_cscl/status/929901869056569344"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/srchvrs/status/930414277097385985",
    "tw_src_url_id": "930414277097385985",
    "tw_src_auth": "srchvrs",
    "tw_text": "Kernel-based Neural Ranking Model (K-NRM) model : a very neat idea with strong results, now with tensorflow implementation https://github.com/AdeDZY/K-NRM ",
    "date_logged": "14 Nov 2017",
    "url_set": [
      "https://github.com/AdeDZY/K-NRM"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bgoncalves/status/930451508063334400",
    "tw_src_url_id": "930451508063334400",
    "tw_src_auth": "bgoncalves",
    "tw_text": "[1711.03946] Bayesian Paragraph Vectors http://bit.ly/2yz6vA2 ",
    "date_logged": "14 Nov 2017",
    "url_set": [
      "http://bit.ly/2yz6vA2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/930647809707073536",
    "tw_src_url_id": "930647809707073536",
    "tw_src_auth": "zacharylipton",
    "tw_text": "New paper on deep learning for forecasting stock prices & company fundamentals w @JohnAlberg accepted at NIPS Time Series Workshop!\nhttps://arxiv.org/abs/1711.04837 \n\nStrangely, appears to be first *public* *academic* *paper* applying deep learning to *large-scale* stock market data",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04837"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/930629503730245632",
    "tw_src_url_id": "930629503730245632",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "Good to see more work on encrypted AI - could grow the space of possible business/governance models...\n\n\"CryptoDL: Deep Neural Networks over Encrypted Data,\" Hesamifard et al.: https://arxiv.org/abs/1711.05189 ",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05189"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/avdnoord/status/930796016860884992",
    "tw_src_url_id": "930796016860884992",
    "tw_src_auth": "avdnoord",
    "tw_text": "Slides from my SANE 2017 talk \"Neural Discrete Representation Learning\". https://avdnoord.github.io/homepage/slides/SANE2017.pdf … pic.twitter.com/GbRWlIA7Ba",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://avdnoord.github.io/homepage/slides/SANE2017.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/trustswz/status/930843795834404871",
    "tw_src_url_id": "930843795834404871",
    "tw_src_auth": "trustswz",
    "tw_text": "DiracNets: Proposes a Dirac weight parameterization, which\nallows training very deep plain networks without skip-connections, and achieve, for the same number of parameters, nearly the same (sadly not better) performance. Code and models are available. https://arxiv.org/pdf/1706.00388.pdf … pic.twitter.com/koNjmfcfuC",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1706.00388.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearning4j/status/930877495104167936",
    "tw_src_url_id": "930877495104167936",
    "tw_src_auth": "deeplearning4j",
    "tw_text": "Anytime Neural Network: a Versatile Trade-off Between Computation and Accuracy https://arxiv.org/abs/1708.06832  #deeplearning",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1708.06832"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/930089129181896704",
    "tw_src_url_id": "930089129181896704",
    "tw_src_auth": "ml_review",
    "tw_text": "\"Deep RL Bootcamp\" Video Lectures\n\nBy @karpathy, @pabbeel, @VladMnih and more\n\nhttps://sites.google.com/view/deep-rl-bootcamp/lectures … #DeepLearning pic.twitter.com/09gjPzWnEl",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://sites.google.com/view/deep-rl-bootcamp/lectures"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hugo_larochelle/status/930849474011787265",
    "tw_src_url_id": "930849474011787265",
    "tw_src_auth": "hugo_larochelle",
    "tw_text": "Two very interesting papers related to few-shot learning on arXiv today:\n- https://arxiv.org/abs/1711.04340 \n- https://arxiv.org/abs/1711.04043 \nUnfortunately harmfully close to my current work... so I'm also having a rough morning :-)",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04340",
      "https://arxiv.org/abs/1711.04043"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/930643330001784833",
    "tw_src_url_id": "930643330001784833",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "http://ift.tt/2zZWeRV  Classical Structured Prediction Losses for Sequence to Sequence Learning. (arXiv:1711.04956v1 [cs.CL]) #NLProc",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "http://ift.tt/2zZWeRV"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SuryaGanguli/status/930878942679986177",
    "tw_src_url_id": "930878942679986177",
    "tw_src_auth": "SuryaGanguli",
    "tw_text": "New paper on resurrecting sigmoids in #deeplearning: https://arxiv.org/abs/1711.04735  We use free probability theory to find initializations that make very deep sigmoidal networks learn orders of magnitude faster than ReLUs. Fun collab w/ Jeffrey Pennington & Sam Schoenholz @GoogleBrain",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04735"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NicholasStrayer/status/930931803766116353",
    "tw_src_url_id": "930931803766116353",
    "tw_src_auth": "NicholasStrayer",
    "tw_text": "This equation from @yasamanbb et al's deep bayesian neural nets are GPs paper is oddly satisfying in its simplicity but also its intuitiveness. A fantastic read in general. #DeepLearning #bayesian \nhttps://arxiv.org/abs/1711.00165  pic.twitter.com/u9pP9u0txa",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00165"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/andrewgwils/status/930934702151753729",
    "tw_src_url_id": "930934702151753729",
    "tw_src_auth": "andrewgwils",
    "tw_text": "Excited about our new #nips2017 paper, for scalable log determinants & derivatives.\nhttps://arxiv.org/abs/1711.03481 \n+code!\nhttps://github.com/kd383/GPML_SLD ",
    "date_logged": "15 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03481",
      "https://github.com/kd383/GPML_SLD"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/930882103016910850",
    "tw_src_url_id": "930882103016910850",
    "tw_src_auth": "samim",
    "tw_text": "\"Neural Discrete Representation Learning\" - by @avdnoord et.al: https://arxiv.org/abs/1711.00937  https://avdnoord.github.io/homepage/vqvae/   \nImplementations: pytorch: https://github.com/nakosung/VQ-VAE  Tensorflow: https://github.com/hiwonjoon/tf-vqvae … pic.twitter.com/IeU0eTtwja",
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
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "Interesting stuff on the comp. complexity of RNNs - \"Recurrent Neural Networks as Weighted Language Recognizers,\" Chen et al.: https://arxiv.org/abs/1711.05408  \n\n\"Testing equivalence of RNNs + minimizing the number of neurons in an RNN are both undecidable,\" approximations needed",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05408"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/930973207091404802",
    "tw_src_url_id": "930973207091404802",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "One intuitive idea for making a superintelligent AI safe is to have it just answer questions, but actually you could be manipulated by the answers. \n\nNew paper by my colleague, Stuart Armstrong, suggests two ways to salvage the oracle AI concept: https://arxiv.org/abs/1711.05541 ",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05541"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/931188501256716288",
    "tw_src_url_id": "931188501256716288",
    "tw_src_auth": "hardmaru",
    "tw_text": "Variational Bi-LSTMs. They create a channel between forward and backward paths and optimise the two paths jointly during training. https://arxiv.org/abs/1711.05717  pic.twitter.com/bHudWI86aN",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05717"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shakir_za/status/931286215235575808",
    "tw_src_url_id": "931286215235575808",
    "tw_src_auth": "shakir_za",
    "tw_text": "The video of our UAI 2017 tutorial on Deep Generative Models is now online . https://youtu.be/JrO5fSskISY  https://twitter.com/shakir_za/status/904767596528103425 …",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://youtu.be/JrO5fSskISY",
      "https://twitter.com/shakir_za/status/904767596528103425"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/930979884784111616",
    "tw_src_url_id": "930979884784111616",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "Looks like a helpful review - \"Advances in Variational Inference,\" Zhang et al.: https://arxiv.org/abs/1711.05597 ",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05597"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Tim_Dettmers/status/931094001717075968",
    "tw_src_url_id": "931094001717075968",
    "tw_src_auth": "Tim_Dettmers",
    "tw_text": "This is really good work. Use mean channel statistics, broadcast them via MLP apply logistic sigmoid to get gates. Output of gates to reweight the convolution similar to highway connections. #dlearn https://twitter.com/jeremyphoward/status/931003982574624768 …",
    "date_logged": "16 Nov 2017",
    "url_set": [
      "https://twitter.com/jeremyphoward/status/931003982574624768"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/931389227543117824",
    "tw_src_url_id": "931389227543117824",
    "tw_src_auth": "hardmaru",
    "tw_text": "The “code” for this awesome VAE paper is actually a nicely done self-contained colab notebook that can run on the cloud inside a browser session. https://twitter.com/jesseengel/status/931333365386526721 …",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://twitter.com/jesseengel/status/931333365386526721"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/santoroAI/status/931444474563256320",
    "tw_src_url_id": "931444474563256320",
    "tw_src_auth": "santoroAI",
    "tw_text": "Cool integration of Relation Networks with Graph Convolutional Networks. Nice bump in accuracy on the PAM50 breast cancer subtype classification task.\n\nhttps://arxiv.org/abs/1711.05859 ",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05859"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DeepMindAI/status/930831745808830465",
    "tw_src_url_id": "930831745808830465",
    "tw_src_auth": "DeepMindAI",
    "tw_text": "New paper: a framework for learning interpretable first-order rules from noisy or ambiguous data. https://arxiv.org/abs/1711.04574  @egrefen @LittleBimble",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04574"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ylecun/status/902862200074797057",
    "tw_src_url_id": "902862200074797057",
    "tw_src_auth": "ylecun",
    "tw_text": "Videos of the 2017 DL and RL summer schools in Montreal are available. http://fb.me/3VB7eFwYJ ",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "http://fb.me/3VB7eFwYJ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/931337456208752640",
    "tw_src_url_id": "931337456208752640",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Hindsight policy gradients,\" Rauber et al.: https://arxiv.org/abs/1711.06006 ",
    "date_logged": "17 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.06006"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chrisdonahuey/status/931606570734985216",
    "tw_src_url_id": "931606570734985216",
    "tw_src_auth": "chrisdonahuey",
    "tw_text": "Paper for my Google intern project on GAN-based speech enhancement for ASR is out: https://arxiv.org/abs/1711.05747 . Simple approach to direct estimation of clean speech features from noisy; improves ASR performance under additive and reverberant noise conditions. pic.twitter.com/2FavrXaMsz",
    "date_logged": "18 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05747"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ErmiaBivatan/status/931945320468176902",
    "tw_src_url_id": "931945320468176902",
    "tw_src_auth": "ErmiaBivatan",
    "tw_text": "PyTorch Video Tutorials https://www.youtube.com/watch?v=EATWLTyLfmc&list=PLLHTzKZzVU9e37Jq7DPut8In7MYZZ7uan&sns=tw … via @youtube",
    "date_logged": "18 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=EATWLTyLfmc&list=PLLHTzKZzVU9e37Jq7DPut8In7MYZZ7uan&sns=tw"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/iamtrask/status/924774330046787590",
    "tw_src_url_id": "924774330046787590",
    "tw_src_auth": "iamtrask",
    "tw_text": ". @openminedorg was cited and discussed in an ICLR submission! (promise it wasn't me) - https://openreview.net/pdf?id=r1ayG7WRZ …",
    "date_logged": "18 Nov 2017",
    "url_set": [
      "https://openreview.net/pdf?id=r1ayG7WRZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xtimv/status/903631028601970692",
    "tw_src_url_id": "903631028601970692",
    "tw_src_auth": "xtimv",
    "tw_text": "Dan Roth's \"Structured Machine Learning in NLP\" course reading list is AWESOME!\n\nhttp://www.cis.upenn.edu/~danroth/Teaching/CIS-700-006/papers.html …",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "http://www.cis.upenn.edu/~danroth/Teaching/CIS-700-006/papers.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/egrefen/status/930635955517739008",
    "tw_src_url_id": "930635955517739008",
    "tw_src_auth": "egrefen",
    "tw_text": "And now, for something a little different…\nhttps://arxiv.org/abs/1711.04574 \n\nWe show that robust, interpretable latent rules can be synthesised by backprop. Data efficient, good generalisation. Can be trained end-to-end within a larger neural network. Upcoming in JAIR.\nw/ @LittleBimble",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.04574"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/931365098924445697",
    "tw_src_url_id": "931365098924445697",
    "tw_src_auth": "StatsPapers",
    "tw_text": "Beyond Sparsity: Tree Regularization of Deep Models for Interpretability. http://arxiv.org/abs/1711.06178 ",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.06178"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/katsuhitosudoh/status/932425108542468096",
    "tw_src_url_id": "932425108542468096",
    "tw_src_auth": "katsuhitosudoh",
    "tw_text": "タイトル\n\n[1711.03688] Document Context Neural Machine Translation with Memory Networks https://arxiv.org/abs/1711.03688 ",
    "date_logged": "19 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03688"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/857546489047941120",
    "tw_src_url_id": "857546489047941120",
    "tw_src_auth": "sleepinyourhat",
    "tw_text": "From David Krueger: Along with Layer Norm, Zoneout is the other ingredient I plan to use in my models from now on: https://openreview.net/forum?id=rJqBEPcxe …",
    "date_logged": "20 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=rJqBEPcxe"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/markus_with_k/status/932188451176316928",
    "tw_src_url_id": "932188451176316928",
    "tw_src_auth": "markus_with_k",
    "tw_text": "The talks from #CoRL2017 are online. Many great talks, including our work on Reverse Curricula for RL and Mutual Alignment for Transfer Learning https://www.youtube.com/watch?v=xfyK03MEZ9Q … #robotics",
    "date_logged": "20 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=xfyK03MEZ9Q"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/932903241213448193",
    "tw_src_url_id": "932903241213448193",
    "tw_src_auth": "weballergy",
    "tw_text": "'MinimalRNN: Toward More Interpretable and Trainable Recurrent Neural Networks' https://arxiv.org/abs/1711.06788  #DeepLearning #MachineLearning #AI pic.twitter.com/DRX6DE58A8",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.06788"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/fpedregosa/status/927980023750959104",
    "tw_src_url_id": "927980023750959104",
    "tw_src_auth": "fpedregosa",
    "tw_text": "Camera ready version of our #nips2017 paper \"Breaking the nonsmooth barrier\" has hit ArXiv (https://arxiv.org/pdf/1707.06468.pdf …) with many improvements. pic.twitter.com/nn8IYcHvzi",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1707.06468.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/benhamner/status/932664335515766785",
    "tw_src_url_id": "932664335515766785",
    "tw_src_auth": "benhamner",
    "tw_text": "Getting started with machine learning and want to explore different libraries and ideas? Here's some of our favorite ML-friendly public datasets on Kaggle that are (mostly) clean and easy to work with https://www.kaggle.com/annavictoria/ml-friendly-public-datasets/ …",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.kaggle.com/annavictoria/ml-friendly-public-datasets/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gneubig/status/913532604447625216",
    "tw_src_url_id": "913532604447625216",
    "tw_src_auth": "gneubig",
    "tw_text": "CMU Neural Nets for NLP 9 \"Attention\": https://youtu.be/MhTMgFvoaD8  Code example is attention :) Also discuss \"Attention is All You Need\".",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://youtu.be/MhTMgFvoaD8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jurafsky/status/902277943618965504",
    "tw_src_url_id": "902277943618965504",
    "tw_src_auth": "jurafsky",
    "tw_text": "Speech and Language Processing 3rd ed. partial draft of 21 chapters at http://web.stanford.edu/~jurafsky/slp3/   Thanks to all you readers for advice/typos!",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "http://web.stanford.edu/~jurafsky/slp3/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chiheb_tr/status/933001078198751233",
    "tw_src_url_id": "933001078198751233",
    "tw_src_auth": "chiheb_tr",
    "tw_text": "Our Deep Complex Nets paper is now updated https://goo.gl/C7koAp  . We added:\n- A comparison of different complex-valued ReLU-based activation functions;\n- A comparison of different hybrid models;\n- State of the art in in the speech spectrum prediction task on the TIMIT. pic.twitter.com/lSDwcUUY45",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://goo.gl/C7koAp"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KriegeskorteLab/status/933020715695132672",
    "tw_src_url_id": "933020715695132672",
    "tw_src_auth": "KriegeskorteLab",
    "tw_text": "Larry Wald: \"Thank you for joining me this morning. We're going to basically cover everything in the next 30 minutes\" #OHBM2017 Edu Courses and Keynotes now all Open Access! Here's Larry's MRI edu talk:  https://www.pathlms.com/ohbm/courses/5158/sections/7756/video_presentations/75726 … @OHBM pic.twitter.com/2XWFfVKhg2",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.pathlms.com/ohbm/courses/5158/sections/7756/video_presentations/75726"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StephenPiment/status/933084403470708736",
    "tw_src_url_id": "933084403470708736",
    "tw_src_auth": "StephenPiment",
    "tw_text": "Book on #DeepLearning from the folks at @skymindio:\nhttps://www.dropbox.com/s/s07cglx78ll3wlz/Skymind_Deep_Learning.pdf …",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.dropbox.com/s/s07cglx78ll3wlz/Skymind_Deep_Learning.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/seb_ruder/status/933109905854271488",
    "tw_src_url_id": "933109905854271488",
    "tw_src_auth": "seb_ruder",
    "tw_text": "A Berkeley View of Systems Challenges for AI - Berkeley's AI luminaries propose open research directions in systems,\narchitectures, and security to address current challenges and unlock AI's potential https://pdfs.semanticscholar.org/c490/d69c58789e381c9a33771f506bddd3189bcd.pdf?_ga=2.12033906.793091057.1511294819-1298700977.1504975548 …",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://pdfs.semanticscholar.org/c490/d69c58789e381c9a33771f506bddd3189bcd.pdf?_ga=2.12033906.793091057.1511294819-1298700977.1504975548"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml4a_/status/932983481172447233",
    "tw_src_url_id": "932983481172447233",
    "tw_src_auth": "ml4a_",
    "tw_text": "the first two book chapters of ml4a are finally drafted:\n\n1) Neural Networks https://ml4a.github.io/ml4a/neural_networks/ …\n2) Looking Inside of Neural Nets https://ml4a.github.io/ml4a/looking_inside_neural_nets/ …\n\nThe next two are on track to be finished by the end of the 2017.",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://ml4a.github.io/ml4a/neural_networks/",
      "https://ml4a.github.io/ml4a/looking_inside_neural_nets/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/lintool/status/930460130247921664",
    "tw_src_url_id": "930460130247921664",
    "tw_src_auth": "lintool",
    "tw_text": "Update: Hinton mentions 10k grad students in China working on DL. So my original claim may be an underestimate... https://www.youtube.com/watch?v=Mqt8fs6ZbHk … https://twitter.com/lintool/status/928640633132212229 …",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=Mqt8fs6ZbHk",
      "https://twitter.com/lintool/status/928640633132212229"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/etzioni/status/933016315945558016",
    "tw_src_url_id": "933016315945558016",
    "tw_src_auth": "etzioni",
    "tw_text": "Fascinating overview of Systems Challenges for AI--from @berkeley_ai luminaries including Ion Stoica @ken_goldberg @dawnsongtweets and 14 others.\nhttps://www.semanticscholar.org/paper/A-Berkeley-View-of-Systems-Challenges-for-AI-Stoica-Song/c490d69c58789e381c9a33771f506bddd3189bcd?tab=abstract …",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://www.semanticscholar.org/paper/A-Berkeley-View-of-Systems-Challenges-for-AI-Stoica-Song/c490d69c58789e381c9a33771f506bddd3189bcd?tab=abstract"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/932798325748678656",
    "tw_src_url_id": "932798325748678656",
    "tw_src_auth": "zacharylipton",
    "tw_text": "***Does mitigating ML's disparate impact require disparate treatment?*** New paper with Alex Chouldechova and Julian McAuley suggests so.\nhttps://arxiv.org/abs/1711.07076 ",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.07076"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TheAshenLight/status/932803780147580928",
    "tw_src_url_id": "932803780147580928",
    "tw_src_auth": "TheAshenLight",
    "tw_text": "You might be interested in reading Kearns' new paper on learning to maintain fairness across subgroups https://arxiv.org/abs/1711.05144v2 …",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05144v2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/932989676998230016",
    "tw_src_url_id": "932989676998230016",
    "tw_src_auth": "kchonyc",
    "tw_text": "retrieval! retrieval! retrieval! \n\nhttps://arxiv.org/abs/1711.02604 ",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.02604"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/madebyollin/status/932732961211817985",
    "tw_src_url_id": "932732961211817985",
    "tw_src_auth": "madebyollin",
    "tw_text": "Fixed link: http://goo.gl/ap6M2Q  \n\n(Twitter ignores the trailing hyphen when auto-linking)",
    "date_logged": "21 Nov 2017",
    "url_set": [
      "http://goo.gl/ap6M2Q"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AndrewLBeam/status/933068292004163584",
    "tw_src_url_id": "933068292004163584",
    "tw_src_auth": "AndrewLBeam",
    "tw_text": "Google takes on automatic medical transcription and observes one of the big challenges is how messy healthcare data can be! Welcome to the club!\n\nPaper: https://arxiv.org/abs/1711.07274  \nBlog post: https://research.googleblog.com/2017/11/understanding-medical-conversations.html … pic.twitter.com/K894By5A6R",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.07274",
      "https://research.googleblog.com/2017/11/understanding-medical-conversations.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kdexd/status/927981459176013824",
    "tw_src_url_id": "927981459176013824",
    "tw_src_auth": "kdexd",
    "tw_text": "A detailed and extended work on this paper is submitted to ICLR 2018. Anon authors, but probably same team: https://openreview.net/forum?id=HJWLfGWRb&noteId=HJWLfGWRb …",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=HJWLfGWRb&noteId=HJWLfGWRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thomaskipf/status/933247985479118850",
    "tw_src_url_id": "933247985479118850",
    "tw_src_auth": "thomaskipf",
    "tw_text": "Graph neural nets make their way into computer vision: https://arxiv.org/abs/1711.07971  - learn interaction graph (data-dependent) and propagate graph NN-style messages. Cool application! pic.twitter.com/ofI56PjEdA",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.07971"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/fhuszar/status/933345925753462784",
    "tw_src_url_id": "933345925753462784",
    "tw_src_auth": "fhuszar",
    "tw_text": "This morning I read through this new paper by James Martens. It's a great extensive summary/review of second order gradient-based optimization, highly recommended: https://arxiv.org/abs/1412.1193 ",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1412.1193"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/OriolVinyalsML/status/933435561326628865",
    "tw_src_url_id": "933435561326628865",
    "tw_src_auth": "OriolVinyalsML",
    "tw_text": "Almost 3000x speedup with Parallel WaveNet (Google Speech production model). Brought to you by @avdnoord et al. Drastic! More details & link to paper: https://deepmind.com/blog/high-fidelity-speech-synthesis-wavenet/ … pic.twitter.com/9EhFqf5OKR",
    "date_logged": "22 Nov 2017",
    "url_set": [
      "https://deepmind.com/blog/high-fidelity-speech-synthesis-wavenet/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/933553181711204353",
    "tw_src_url_id": "933553181711204353",
    "tw_src_auth": "TerryUm_ML",
    "tw_text": "A new RL textbook from Sutton and Barto (445 pages)\nhttp://incompleteideas.net/sutton/book/bookdraft2017nov5.pdf … pic.twitter.com/RiFxxz74ND",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "http://incompleteideas.net/sutton/book/bookdraft2017nov5.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SmithaMilli/status/925206956255481861",
    "tw_src_url_id": "925206956255481861",
    "tw_src_auth": "SmithaMilli",
    "tw_text": "This paper has a nice explanation of the equivalence between Boltzmann distributed policies + softmax value iteration https://arxiv.org/abs/1702.08892 ",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1702.08892"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ajmooch/status/933695741914177536",
    "tw_src_url_id": "933695741914177536",
    "tw_src_auth": "ajmooch",
    "tw_text": "Fresh out of Berkeley is Shift (https://arxiv.org/abs/1711.08141 ) , which replaces the spatial 3x3 part of separable convolutions with a translation operator. I think the idea is neat; here's a quick verbose PyTorch implementation for WRN: https://github.com/ajbrock/BoilerPlate/blob/master/Models/WRN_shift2.py …",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08141",
      "https://github.com/ajbrock/BoilerPlate/blob/master/Models/WRN_shift2.py"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/933745130795872256",
    "tw_src_url_id": "933745130795872256",
    "tw_src_auth": "TerryUm_ML",
    "tw_text": "\"The Riemannian Geometry of Deep Generative Models\": good material for learning basic concepts of geometry (though I'm not sure there's a novelty in this paper...) https://arxiv.org/abs/1711.08014  pic.twitter.com/WVxzGZarmX",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08014"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GaryMarcus/status/933722575456305152",
    "tw_src_url_id": "933722575456305152",
    "tw_src_auth": "GaryMarcus",
    "tw_text": "Can AI ever automate common sense without formal logic? “The fact remains … that there are many forms of commonsense knowledge for which … only epistemically adequate representation known is some form of logical language.” — Ernie Davis reviews http://www.jair.org/media/5339/live-5339-10113-jair.pdf …",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "http://www.jair.org/media/5339/live-5339-10113-jair.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hamadakoichi/status/682561308303032320",
    "tw_src_url_id": "682561308303032320",
    "tw_src_auth": "hamadakoichi",
    "tw_text": "\"Smooth Operators: the Rise of Differentiable Attention in Deep Learning”, Alex Graves (NIPS2015 RAM WS, Slides) http://bit.ly/1OyWyID ",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "http://bit.ly/1OyWyID"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rndmcnlly/status/933046252094320641",
    "tw_src_url_id": "933046252094320641",
    "tw_src_auth": "rndmcnlly",
    "tw_text": "Just published my first paper on content-based search for interactive media: Retrieving Game States with Moment Vectors https://adamsmith.as/papers/KEG-18_paper_4.pdf …",
    "date_logged": "23 Nov 2017",
    "url_set": [
      "https://adamsmith.as/papers/KEG-18_paper_4.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xbresson/status/933876005927731200",
    "tw_src_url_id": "933876005927731200",
    "tw_src_auth": "xbresson",
    "tw_text": "Our #NIPS17 paper on recommender systems with multi-graph neural networks will be presented on Tue Dec 5th 6:30-10:30pm, Pacific Ballroom #138. Code available here: https://github.com/fmonti/mgcnn ",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://github.com/fmonti/mgcnn"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AdaptiveAgents/status/933017417869119489",
    "tw_src_url_id": "933017417869119489",
    "tw_src_auth": "AdaptiveAgents",
    "tw_text": "ACtuAL: Actor-Critic under Adversarial Learning https://buff.ly/2B3kvUb ",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://buff.ly/2B3kvUb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/839199271085883394",
    "tw_src_url_id": "839199271085883394",
    "tw_src_auth": "dennybritz",
    "tw_text": "Neural Machine Translation and seq2seq tutorial https://arxiv.org/abs/1703.01619  by @gneubig\n\nLooks like by far the best NMT tutorial out there!",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1703.01619"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dustinvtran/status/934154354587721728",
    "tw_src_url_id": "934154354587721728",
    "tw_src_auth": "dustinvtran",
    "tw_text": "67 accepted papers at #NIPS2017 Approximate Inference workshop. Titles at http://approximateinference.org/accepted/ . Thanks to PCs! http://approximateinference.org/program/ ",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "http://approximateinference.org/accepted/",
      "http://approximateinference.org/program/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/934212109180788736",
    "tw_src_url_id": "934212109180788736",
    "tw_src_auth": "abursuc",
    "tw_text": "The video tutorial on Capsule Networks from @aureliengeron is so good that even Hinton praises it https://www.youtube.com/watch?v=pPN8d0E3900 … https://www.slideshare.net/aureliengeron/introduction-to-capsule-networks-capsnets …",
    "date_logged": "24 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=pPN8d0E3900",
      "https://www.slideshare.net/aureliengeron/introduction-to-capsule-networks-capsnets"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/933985221313142784",
    "tw_src_url_id": "933985221313142784",
    "tw_src_auth": "zacharylipton",
    "tw_text": "Cool paper by Matthias Seeger and other Amazon machine learning colleagues on differentiation through linear algebra operations (like matrix decompositions) w implementation in @ApacheMXNet https://arxiv.org/pdf/1710.08717.pdf …",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1710.08717.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/933618138947641344",
    "tw_src_url_id": "933618138947641344",
    "tw_src_auth": "zacharylipton",
    "tw_text": "For interpretable ML (i.e. XAI) to progress, we must move beyond\n\"The Doctor Just Won't Accept That!\"  \nand figure out what we actually *do* want.\n\nNew opinion piece selected for spotlight at NIPS Interpretable ML symposium\nhttps://arxiv.org/pdf/1711.08037.pdf …",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.08037.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BrettIsraelsen/status/933803907360342016",
    "tw_src_url_id": "933803907360342016",
    "tw_src_auth": "BrettIsraelsen",
    "tw_text": "I spend some time developing this idea here: https://arxiv.org/abs/1711.03846 ",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03846"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/933526955361579008",
    "tw_src_url_id": "933526955361579008",
    "tw_src_auth": "StatsPapers",
    "tw_text": "\"I know it when I see it\". Visualization and Intuitive Interpretability. http://arxiv.org/abs/1711.08042 ",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08042"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearningldn/status/934433058375323648",
    "tw_src_url_id": "934433058375323648",
    "tw_src_auth": "deeplearningldn",
    "tw_text": "Lecture slides for the Deep #NLP course offered in Hilary Term 2017 at the University of Oxford.  https://github.com/oxford-cs-deepnlp-2017/lectures …",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "https://github.com/oxford-cs-deepnlp-2017/lectures"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/934512024201113600",
    "tw_src_url_id": "934512024201113600",
    "tw_src_auth": "v_vashishta",
    "tw_text": "Learning Deep Structured Multi-Scale Features using Attention-Gated CRFs for Contour Prediction http://papers.nips.cc/paper/6985-learning-deep-structured-multi-scale-features-using-attention-gated-crfs-for-contour-prediction.pdf … #DeepLearning #MachineLearning",
    "date_logged": "25 Nov 2017",
    "url_set": [
      "http://papers.nips.cc/paper/6985-learning-deep-structured-multi-scale-features-using-attention-gated-crfs-for-contour-prediction.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kikko_fr/status/934516655648067584",
    "tw_src_url_id": "934516655648067584",
    "tw_src_auth": "kikko_fr",
    "tw_text": "Quite amazed by the results of this salient object extractor: paper https://arxiv.org/abs/1611.04849  & TF code https://github.com/Joker316701882/Salience-Object-Detection …. Here applied to a few birds from @googlearts pic.twitter.com/rSC7z6nmsf",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1611.04849",
      "https://github.com/Joker316701882/Salience-Object-Detection"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/934708311332610048",
    "tw_src_url_id": "934708311332610048",
    "tw_src_auth": "v_vashishta",
    "tw_text": "Context Embedding Networks https://arxiv.org/pdf/1710.01691.pdf … #MachineLearning",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1710.01691.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/934787313967628288",
    "tw_src_url_id": "934787313967628288",
    "tw_src_auth": "samim",
    "tw_text": "\"Synthesizing 3D Shapes via Modeling Multi-View Depth Maps and Silhouettes with Deep Generative Networks\": http://openaccess.thecvf.com/content_cvpr_2017/papers/Soltani_Synthesizing_3D_Shapes_CVPR_2017_paper.pdf … code: https://github.com/Amir-Arsalan/Synthesize3DviaDepthOrSil … https://twitter.com/Amir_Arsalan_/status/934784831162118149 …",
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
    "tw_src_auth": "trustswz",
    "tw_text": "From mtank: summary of a year in computer vision. Covering almost all topics from low to mid to high level video, from 2D to 3D, from application to architectures. I am also so proud that the super resolution section consists of mostly our team's research! http://www.themtank.org/a-year-in-computer-vision … pic.twitter.com/ehrKc2SPYU",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "http://www.themtank.org/a-year-in-computer-vision"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/934590173752410113",
    "tw_src_url_id": "934590173752410113",
    "tw_src_auth": "zacharylipton",
    "tw_text": "By far the best explanation of word2vec to date is @yoavgo @omerlevy_'s informal, Goldbergian exposition https://arxiv.org/pdf/1402.3722.pdf …",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1402.3722.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/seb_ruder/status/934774910899118081",
    "tw_src_url_id": "934774910899118081",
    "tw_src_auth": "seb_ruder",
    "tw_text": "Slides of a talk on Optimization for Deep Learning I gave this Friday. Content is mainly based on my SGD blog post, with some interesting new research directions highlighted at the end. https://www.slideshare.net/SebastianRuder/optimization-for-deep-learning …",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://www.slideshare.net/SebastianRuder/optimization-for-deep-learning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/m__dehghani/status/934498688231231488",
    "tw_src_url_id": "934498688231231488",
    "tw_src_auth": "m__dehghani",
    "tw_text": "Thanks :)\nWe'll put the paper on arxiv soon, but for now, you can take a look at this paper to get the main idea:\nhttps://arxiv.org/abs/1711.00313 ",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00313"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/truyenoz/status/932570624072990721",
    "tw_src_url_id": "932570624072990721",
    "tw_src_auth": "truyenoz",
    "tw_text": "Deep learning for biomedicine: A tutorial at ACML'17: https://truyentran.github.io/acml17-tute.html …",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://truyentran.github.io/acml17-tute.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kcimc/status/934878673399721984",
    "tw_src_url_id": "934878673399721984",
    "tw_src_auth": "kcimc",
    "tw_text": "if this wasn't research it would be art: computer vision researchers learn about disappointment by watching \"deal or no deal\" http://www.robots.ox.ac.uk/~vgg/data/facevalue/ … pic.twitter.com/qA9BggXh70",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "http://www.robots.ox.ac.uk/~vgg/data/facevalue/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/934966693763444736",
    "tw_src_url_id": "934966693763444736",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "Updated AAAI version of Hester et al., \"Deep Q-learning from Demonstrations\": https://arxiv.org/abs/1704.03732 ",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1704.03732"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RotekSong/status/931366535922253824",
    "tw_src_url_id": "931366535922253824",
    "tw_src_auth": "RotekSong",
    "tw_text": "Learning to Compare: Relation Network for Few-Shot Learning https://arxiv.org/abs/1711.06025    we achieve state-of-the-art results on few shot learning and zero shot learning. 57% on miniImagenet 5way 1shot and 71% on 5 shot. @OriolVinyalsML @hugo_larochelle",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.06025"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thomaskipf/status/931492966543380480",
    "tw_src_url_id": "931492966543380480",
    "tw_src_auth": "thomaskipf",
    "tw_text": "There’s also this graph neural network paper for few shot learning from a few weeks ago: https://openreview.net/forum?id=BJj6qGbRW …",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=BJj6qGbRW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/santoroAI/status/931444474563256320",
    "tw_src_url_id": "931444474563256320",
    "tw_src_auth": "santoroAI",
    "tw_text": "Cool integration of Relation Networks with Graph Convolutional Networks. Nice bump in accuracy on the PAM50 breast cancer subtype classification task.\n\nhttps://arxiv.org/abs/1711.05859 ",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05859"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thinkmariya/status/934982866064347137",
    "tw_src_url_id": "934982866064347137",
    "tw_src_auth": "thinkmariya",
    "tw_text": "If you're using neural nets for #NLP, @gneubig's Fall 2017 lecture videos cover a lot of useful recent research https://www.youtube.com/user/neubig  #AI",
    "date_logged": "26 Nov 2017",
    "url_set": [
      "https://www.youtube.com/user/neubig"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/935071064765468673",
    "tw_src_url_id": "935071064765468673",
    "tw_src_auth": "weballergy",
    "tw_text": "'Causal Generative Neural Networks' https://arxiv.org/abs/1711.08936  : 'Unlike previous approaches, the generative networks used in CGNN allow non-additive noise terms to model flexible conditional distributions' #DeepLearning #MachineLearning #AI pic.twitter.com/f5v3CcBOi7",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08936"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Reza_Zadeh/status/935045205312413697",
    "tw_src_url_id": "935045205312413697",
    "tw_src_auth": "Reza_Zadeh",
    "tw_text": "Imposing custom emotions and facial characteristics on faces using Generative Adversarial Networks. Can make input faces angry, contemptuous, disgusted, fearful, happy, sad, surprised, or even change gender.\n\nPaper: https://arxiv.org/pdf/1711.09020.pdf …\nCode: https://github.com/yunjey/StarGAN  pic.twitter.com/W0prkH5IEw",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.09020.pdf",
      "https://github.com/yunjey/StarGAN"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cscv/status/935081119791374337",
    "tw_src_url_id": "935081119791374337",
    "tw_src_auth": "arxiv_cscv",
    "tw_text": "Wasserstein Introspective Neural Networks http://arxiv.org/abs/1711.08875 ",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08875"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aeronlaffere/status/935176221100474368",
    "tw_src_url_id": "935176221100474368",
    "tw_src_auth": "aeronlaffere",
    "tw_text": "“In this work, we study the effects of visual stimulus deficits on the training of artificial neural networks (ANNs).” https://arxiv.org/abs/1711.08856 ",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08856"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/934959435247525888",
    "tw_src_url_id": "934959435247525888",
    "tw_src_auth": "pabbeel",
    "tw_text": "Richard Feynman: \"What I cannot create, I do not understand.\"  In his spirit, a stab at a generative model approach to classification:\n\"Safer Classification by Synthesis\" w/ William Wang, Angelina Wang, Aviv Tamar, Xi Chen\nhttps://arxiv.org/abs/1711.08534 ",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08534"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/934959876467335168",
    "tw_src_url_id": "934959876467335168",
    "tw_src_auth": "pabbeel",
    "tw_text": "also note, closely related recent work (anonymous on OpenReview):\n\"Anomaly detection with generative adversarial networks\"  https://openreview.net/forum?id=S1EfylZ0Z … and \"Novelty detection with gan\" https://openreview.net/forum?id=Hy7EPh10W ….",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://openreview.net/forum?id=S1EfylZ0Z",
      "https://openreview.net/forum?id=Hy7EPh10W"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/934965589633888256",
    "tw_src_url_id": "934965589633888256",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "http://ift.tt/2A7teV5  Semantic Structure and Interpretability of Word Embeddings. (arXiv:1711.00331v2 [cs.CL] UPDATED) #NLProc",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "http://ift.tt/2A7teV5"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jesseengel/status/931333365386526721",
    "tw_src_url_id": "931333365386526721",
    "tw_src_auth": "jesseengel",
    "tw_text": "Happy to share my latest work: Improved VAE priors and satisfying user preferences with posthoc learned latent constraints. http://arxiv.org/abs/1711.05772 \nCode: http://goo.gl/STGMGx ",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.05772",
      "http://goo.gl/STGMGx"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/awnihannun/status/928130665568124928",
    "tw_src_url_id": "928130665568124928",
    "tw_src_auth": "awnihannun",
    "tw_text": "Last 4 years in MT: more parallel data, more recurrence!\nLast 8 days in MT: no parallel data, no recurrence!\n\nImpressive work from Facebook on unsupervised MT (https://arxiv.org/pdf/1711.00043.pdf …) and Salesforce on non-autoregressive MT (https://arxiv.org/pdf/1711.02281.pdf …).",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.00043.pdf",
      "https://arxiv.org/pdf/1711.02281.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/awnihannun/status/914177019813830656",
    "tw_src_url_id": "914177019813830656",
    "tw_src_auth": "awnihannun",
    "tw_text": "Direct from waveform attentional model improves WER. But only works with original features as auxiliary target. https://arxiv.org/pdf/1709.07814.pdf … pic.twitter.com/D13XMHGh2U",
    "date_logged": "27 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1709.07814.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KaiLashArul/status/935439263864410112",
    "tw_src_url_id": "935439263864410112",
    "tw_src_auth": "KaiLashArul",
    "tw_text": "\"Distilling a Neural Network Into a Soft Decision Tree\" by @nickfrosst and Geoff Hinton, featuring \"a hierarchical mixture of bigots\": https://arxiv.org/abs/1711.09784  ",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09784"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/janleike/status/935541779428007936",
    "tw_src_url_id": "935541779428007936",
    "tw_src_auth": "janleike",
    "tw_text": "Our new paper with RL environments for AI safety problems: https://deepmind.com/blog/specifying-ai-safety-problems/ … https://arxiv.org/pdf/1711.09883.pdf …",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://deepmind.com/blog/specifying-ai-safety-problems/",
      "https://arxiv.org/pdf/1711.09883.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yoavgo/status/935412054667726849",
    "tw_src_url_id": "935412054667726849",
    "tw_src_auth": "yoavgo",
    "tw_text": "We have a cool new algorithm for extracting automata from RNNs (LSTMs, GRUs..)\n\nTurns out that for many simple languages, RNNs actually learns quite large and weird DFAs that have many blind-spots which our algo discovers.\n\nhttps://arxiv.org/abs/1711.09576 \n(w/ Gail Weiss, @yahave )",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09576"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StefPac/status/935635620713680898",
    "tw_src_url_id": "935635620713680898",
    "tw_src_auth": "StefPac",
    "tw_text": "Second paper in two days on #DNN intepretability  for #explainable #AI. First paper by Frosst and Hiton: https://arxiv.org/abs/1711.09784  https://twitter.com/yoavgo/status/935412054667726849 …",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09784",
      "https://twitter.com/yoavgo/status/935412054667726849"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ericjang11/status/932724125595865088",
    "tw_src_url_id": "932724125595865088",
    "tw_src_auth": "ericjang11",
    "tw_text": "New blog post on Expressivity, Trainability, Generalization problems in Machine Learning, and why RL is still very unsolved! http://blog.evjang.com/2017/11/exp-train-gen.html?spref=tw …",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "http://blog.evjang.com/2017/11/exp-train-gen.html?spref=tw"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jaschasd/status/935682712685260802",
    "tw_src_url_id": "935682712685260802",
    "tw_src_auth": "jaschasd",
    "tw_text": "Learning to sample using deep neural networks! Hamiltonian Monte Carlo + Real NVP == trainable MCMC sampler that generalizes, and far outperforms, HMC.\nhttps://arxiv.org/abs/1711.09268 ",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09268"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Tom_Ringstrom/status/897105179228725250",
    "tw_src_url_id": "897105179228725250",
    "tw_src_auth": "Tom_Ringstrom",
    "tw_text": "Tishby on Information Theory and DL.  https://www.youtube.com/watch?v=bLqJHjXihK8 …",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=bLqJHjXihK8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hannelita/status/935555046426726400",
    "tw_src_url_id": "935555046426726400",
    "tw_src_auth": "hannelita",
    "tw_text": "Everything you wanted to know about machine learning but didn't know whom to ask - Sanjeev Arora - https://www.youtube.com/watch?v=ZKrO71KQ9NY …",
    "date_logged": "28 Nov 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=ZKrO71KQ9NY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeffclune/status/870686083742183426",
    "tw_src_url_id": "870686083742183426",
    "tw_src_auth": "jeffclune",
    "tw_text": "new paper: solving catastrophic forgetting (on small networks/simple problems) with diffusion-based neuromodulation http://arxiv.org/abs/1705.07241 ",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1705.07241"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/935808551058067456",
    "tw_src_url_id": "935808551058067456",
    "tw_src_auth": "weballergy",
    "tw_text": "'Are GANs Created Equal? A Large-Scale Study' https://arxiv.org/abs/1711.10337  The study does not find any GAN that consistently outperforms the others. Improvements mostly due to better hyperparam tuning. #DeepLearning #MachineLearning #AI pic.twitter.com/FZi0LZYmqh",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10337"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/awnihannun/status/935974282105995264",
    "tw_src_url_id": "935974282105995264",
    "tw_src_auth": "awnihannun",
    "tw_text": "A gold mine of practical tips for generating text with encoder-decoder models https://arxiv.org/abs/1711.09534 . From my lab-mate Ziang Xie.\n\nIncludes strategies for:\n-Debugging training and decoding\n-Overly short sentences and repeating in outputs\n-Lack of output diversity",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.09534"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bgoncalves/status/935994291402498049",
    "tw_src_url_id": "935994291402498049",
    "tw_src_auth": "bgoncalves",
    "tw_text": "[1711.10331] Complex Structure Leads to Overfitting: A Structure Regularization Decoding Method for Natural Language Processing http://bit.ly/2ngaAaY ",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://bit.ly/2ngaAaY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GiorgioPatrini/status/935895122474086403",
    "tw_src_url_id": "935895122474086403",
    "tw_src_auth": "GiorgioPatrini",
    "tw_text": "A worrying trend in ML\n\nLSMT: original model ('99) + hyperparams search still best \nRL: reproducibility is a pain, what did we measure so far?\nGAN: many variants (cited 1660+), none outperforms the original \nhttps://arxiv.org/abs/1707.05589 \nhttps://arxiv.org/abs/1709.06560 \nhttps://arxiv.org/abs/1711.10337 ",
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
    "tw_src_auth": "helioRocha_",
    "tw_text": "#arXiv #cs_AI \"Learning to cluster in order to Transfer across domains and tasks. (arXiv:1711.10125v1 [cs.LG])\" http://j.mp/2Ag1S1e ",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://j.mp/2Ag1S1e"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/PreferredNet/status/936044995542261760",
    "tw_src_url_id": "936044995542261760",
    "tw_src_auth": "PreferredNet",
    "tw_text": "Published a paper on a deep learning model for graph-structured data including molecules by PFN ex-intern Hai Nguyen, PFN Oono and Maeda in arXiv.\nhttps://arxiv.org/abs/1711.10168 \nOono will give a poster presentation in workshop on Machine Learning for Molecules and Materials in #NIPS2017",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10168"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049077870981121",
    "tw_src_url_id": "936049077870981121",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "TensorFlow Distributions. (arXiv:1711.10604v1 [cs.PL]) http://ift.tt/2AgPNcu ",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2AgPNcu"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049083998859264",
    "tw_src_url_id": "936049083998859264",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Physics Informed Deep Learning (Part II): Data-driven Discovery of Nonlinear Partial Differential Equations. (arXiv:1711.10566v1 [cs.AI]) http://ift.tt/2Ag3qZ6 ",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2Ag3qZ6"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049086129758209",
    "tw_src_url_id": "936049086129758209",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Physics Informed Deep Learning (Part I): Data-driven Solutions of Nonlinear Partial Differential Equations. (arXiv:1711.10561v1 [cs.AI]) http://ift.tt/2AhfYzB ",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2AhfYzB"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/936049041942700038",
    "tw_src_url_id": "936049041942700038",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Interpretable Machine Learning for Privacy-Preserving Pervasive Systems. (arXiv:1710.08464v3 [stat.ML] UPDATED) http://ift.tt/2h7Ntdr ",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://ift.tt/2h7Ntdr"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/poolio/status/925952595134259200",
    "tw_src_url_id": "925952595134259200",
    "tw_src_auth": "poolio",
    "tw_text": "New paper on an information-theoretic framework for understanding VAEs! Points to challenges and new directions. https://arxiv.org/abs/1711.00464  pic.twitter.com/npkIcita8w",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00464"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AMP_SV/status/935990039669903361",
    "tw_src_url_id": "935990039669903361",
    "tw_src_auth": "AMP_SV",
    "tw_text": "nice discussion of RNNs for seq learning from @zacharylipton and colleagues - yes, i know it's \"old\" in DL years, but still https://arxiv.org/pdf/1506.00019.pdf …",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "https://arxiv.org/pdf/1506.00019.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NicholasStrayer/status/936058216949190656",
    "tw_src_url_id": "936058216949190656",
    "tw_src_auth": "NicholasStrayer",
    "tw_text": "Gonna have to go with \nOn the state of the art of evaluation in neural language models (http://arxiv.org/abs/1707.05589 ) {@redpony, @GaborMelis} and\nDeep Neural Networks as gaussian processes (http://arxiv.org/abs/1711.00165 ) {@yasamanbb (others I can't find twitters to)}",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://arxiv.org/abs/1707.05589",
      "http://arxiv.org/abs/1711.00165"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/polynoamial/status/935876263402754048",
    "tw_src_url_id": "935876263402754048",
    "tw_src_auth": "polynoamial",
    "tw_text": "Our paper \"Safe and Nested Subgame Solving for Imperfect-Information Games\" won BEST PAPER at #NIPS2017! The talk is at 2:50PM on Tuesday Dec 5th and we'll demo our poker AI Libratus at 7PM. Come play against it! Paper: http://www.cs.cmu.edu/~noamb/papers/17-NIPS-Safe.pdf … 3-Min Video: https://www.youtube.com/watch?v=EbKmZLp5HvA … pic.twitter.com/ww2okXAjBU",
    "date_logged": "29 Nov 2017",
    "url_set": [
      "http://www.cs.cmu.edu/~noamb/papers/17-NIPS-Safe.pdf",
      "https://www.youtube.com/watch?v=EbKmZLp5HvA"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/936082355395145728",
    "tw_src_url_id": "936082355395145728",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"End-to-End Optimization of Task-Oriented Dialogue Model with Deep Reinforcement Learning,\" Liu et al.: https://arxiv.org/abs/1711.10712 ",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10712"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SashaVNovikov/status/935964067059109889",
    "tw_src_url_id": "935964067059109889",
    "tw_src_auth": "SashaVNovikov",
    "tw_text": "Check out our proof that (some form of) RNNs are exponentially more expressive than (some form of) shallow models, i.e. you have to use exponentially more neurons in a shallow net to implement the same function\nhttps://arxiv.org/abs/1711.00811 \nCode is coming soon",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00811"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shakir_za/status/932209055883583488",
    "tw_src_url_id": "932209055883583488",
    "tw_src_auth": "shakir_za",
    "tw_text": "Sunday classic paper: Ullman (1984) on Visual Routines. One of the foundations of thinking in compositional and relational learning, diectic representations, hierarchy. Long, but you’ll recognise many of the ideas . https://www.cs.cmu.edu/afs/cs/academic/class/15494-s12/readings/ullman-visual-routines.pdf … pic.twitter.com/7Q2aVIz6Wf",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://www.cs.cmu.edu/afs/cs/academic/class/15494-s12/readings/ullman-visual-routines.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/936185088114556929",
    "tw_src_url_id": "936185088114556929",
    "tw_src_auth": "weballergy",
    "tw_text": "'Do Convolutional Neural Networks Act as Compositional Nearest Neighbors?'; Experiments on semantic segmentation and image-to-image translation. https://arxiv.org/abs/1711.10683  #MachineLearning #DeepLearning #AI",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10683"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AdaptiveAgents/status/936188059061772288",
    "tw_src_url_id": "936188059061772288",
    "tw_src_auth": "AdaptiveAgents",
    "tw_text": "Understanding Deep Learning Generalization by Maximum Entropy https://buff.ly/2zGLMi4 ",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://buff.ly/2zGLMi4"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mark_riedl/status/936253089388122113",
    "tw_src_url_id": "936253089388122113",
    "tw_src_auth": "mark_riedl",
    "tw_text": "Neat work on neural recipe generation https://arxiv.org/abs/1711.05313  pic.twitter.com/QJaLgkwqMb",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05313"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ankesh_anand/status/936243127840583682",
    "tw_src_url_id": "936243127840583682",
    "tw_src_auth": "ankesh_anand",
    "tw_text": "Introducing HoME: a Household Multimodal Environment for AI agents.\n- 45,000 diverse 3D houses\n- Vision, Audio, Physics and Semantic (text) info\n- OpenAI Gym integration\nPaper: https://arxiv.org/abs/1711.11017 \nRepo: https://github.com/HoME-Platform/home-platform …\nSite: https://home-platform.github.io/  pic.twitter.com/3w5id0QuOQ",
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
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Deep Information Propagation. (arXiv:1611.01232v1 [stat.ML]) http://ift.tt/2fRSWpB ",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "http://ift.tt/2fRSWpB"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dustinvtran/status/936304052035510273",
    "tw_src_url_id": "936304052035510273",
    "tw_src_auth": "dustinvtran",
    "tw_text": "TensorFlow Distributions. For researchers: learn about all its features, PPL: learn how DL apps leads to new designs https://arxiv.org/abs/1711.10604  pic.twitter.com/CIyYnPsXUp",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.10604"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mblondel_ml/status/936303389960556545",
    "tw_src_url_id": "936303389960556545",
    "tw_src_auth": "mblondel_ml",
    "tw_text": "I really liked Jason Rennie's writings when I was a PhD student http://qwone.com/~jason/writing/  Some of them are well cited https://scholar.google.com/citations?user=TdYaW1cAAAAJ&hl=en …",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "http://qwone.com/~jason/writing/",
      "https://scholar.google.com/citations?user=TdYaW1cAAAAJ&hl=en"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/random_forests/status/936315222029225985",
    "tw_src_url_id": "936315222029225985",
    "tw_src_auth": "random_forests",
    "tw_text": "DeepSpeech (open source speech recognition & pre-trained model) from @Mozilla works great! Project: https://github.com/mozilla/DeepSpeech …. Pre-trained model & sample audio: https://github.com/mozilla/DeepSpeech/releases/tag/v0.1.0 …. pic.twitter.com/DwWJeSvukt",
    "date_logged": "30 Nov 2017",
    "url_set": [
      "https://github.com/mozilla/DeepSpeech",
      "https://github.com/mozilla/DeepSpeech/releases/tag/v0.1.0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MarkGirolami/status/936462154617692160",
    "tw_src_url_id": "936462154617692160",
    "tw_src_auth": "MarkGirolami",
    "tw_text": "How Deep are Deep Gaussian Processes?... the answer lies herein.\nhttps://arxiv.org/abs/1711.11280 \n@turinginst @mpd37 @lawrennd @DavidDuvenaud @DeepMindAI @shakir_za",
    "date_logged": "1 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.11280"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/naivelocus/status/936958415796043778",
    "tw_src_url_id": "936958415796043778",
    "tw_src_auth": "naivelocus",
    "tw_text": "Deep Reinforcement Learning for De-Novo Drug Design. (arXiv:1711.10907v1 [cs.AI] CROSS LISTED) http://arxiv.org/abs/1711.10907 ",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.10907"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MikeTamir/status/937018726280507394",
    "tw_src_url_id": "937018726280507394",
    "tw_src_auth": "MikeTamir",
    "tw_text": "“Fully-Parallel Text Generation for Neural Machine Translation” http://bit.ly/2mtBUlH  #AI #DeepLearning #MachineLearning #DataScience pic.twitter.com/JrafENfATN",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "http://bit.ly/2mtBUlH"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/domyoriginal/status/937002339319283712",
    "tw_src_url_id": "937002339319283712",
    "tw_src_auth": "domyoriginal",
    "tw_text": "Deep Speech: Scaling up end-to-end speech recognition.\nhttps://arxiv.org/pdf/1412.5567.pdf …",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1412.5567.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/baaadas/status/937084854373466112",
    "tw_src_url_id": "937084854373466112",
    "tw_src_auth": "baaadas",
    "tw_text": "Basically you can use all kinds of regularization to maximize MI between data and code - e.g. GAN, Stein and MMD. Our experiments on PixelCNN show that MMD works the best, and can be implemented in 10 lines. https://twitter.com/ermonste/status/937075582046691328 …",
    "date_logged": "2 Dec 2017",
    "url_set": [
      "https://twitter.com/ermonste/status/937075582046691328"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/erwincoumans/status/937171455703318528",
    "tw_src_url_id": "937171455703318528",
    "tw_src_auth": "erwincoumans",
    "tw_text": "Excited for @NipsConference, especially Learning to See Physics (http://papers.nips.cc/paper/6620-learning-to-see-physics-via-visual-de-animation …, Visual Interaction Networks (https://papers.nips.cc/paper/7040-visual-interaction-networks-learning-a-physics-simulator-from-video …) and the Robotics Workshop (https://nips.cc/Conferences/2017/Schedule?showEvent=8764 …)",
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
    "tw_src_auth": "SashaVNovikov",
    "tw_text": "Check out our proof that (some form of) RNNs are exponentially more expressive than (some form of) shallow models, i.e. you have to use exponentially more neurons in a shallow net to implement the same function\nhttps://arxiv.org/abs/1711.00811 \nCode is coming soon",
    "date_logged": "3 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.00811"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AlisonGopnik/status/933165182892642304",
    "tw_src_url_id": "933165182892642304",
    "tw_src_auth": "AlisonGopnik",
    "tw_text": "Newly refreshed web-site with new theoretical papers on AI,  life history, sampling, imagination, pretense and much more http://alisongopnik.com/Papers_Alison/TheoryAndReviewPapers.htm …",
    "date_logged": "3 Dec 2017",
    "url_set": [
      "http://alisongopnik.com/Papers_Alison/TheoryAndReviewPapers.htm"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/shimon8282/status/935472668119392256",
    "tw_src_url_id": "935472668119392256",
    "tw_src_auth": "shimon8282",
    "tw_text": "If you care about policy gradient methods, may I submit our new AAAI paper on Expected Policy Gradients for your consideration? http://www.cs.ox.ac.uk/publications/publication11393-abstract.html … https://twitter.com/whi_rl/status/933648557239947264 …",
    "date_logged": "3 Dec 2017",
    "url_set": [
      "http://www.cs.ox.ac.uk/publications/publication11393-abstract.html",
      "https://twitter.com/whi_rl/status/933648557239947264"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/937460704109572096",
    "tw_src_url_id": "937460704109572096",
    "tw_src_auth": "ml_review",
    "tw_text": "How Deep Are Deep Gaussian Processes? w/ @MarkGirolami\n\n(Unifying perspective on the hierarchical GP resulting in a common framework that has a Markovian structure)\n\nhttps://arxiv.org/pdf/1711.11280.pdf … #MachineLearning pic.twitter.com/UojHiU75du",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1711.11280.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Johannes_Welbl/status/937707693363613696",
    "tw_src_url_id": "937707693363613696",
    "tw_src_auth": "Johannes_Welbl",
    "tw_text": "Pushing Machine Comprehension forward — two multi-hop datasets for text understanding across document boundaries, based on Wikipedia and PubMed: https://arxiv.org/abs/1710.06481  http://qangaroo.cs.ucl.ac.uk . Work together with Pontus Stenetorp and @riedelcastro. #dlearn #NLProc pic.twitter.com/qkAMNq2OBx",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.06481",
      "http://qangaroo.cs.ucl.ac.uk"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SiddhaGanju/status/937775960895627264",
    "tw_src_url_id": "937775960895627264",
    "tw_src_auth": "SiddhaGanju",
    "tw_text": "Check out our work 'Searching for Long-Period Comets with Deep\nLearning Tools' from #NASAFDL2017 at #NIPS2017. #WiML2017 and https://dl4physicalsciences.github.io/files/nips_dlps_2017_23.pdf … https://twitter.com/KyleCranmer/status/937510128512839680 …",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://dl4physicalsciences.github.io/files/nips_dlps_2017_23.pdf",
      "https://twitter.com/KyleCranmer/status/937510128512839680"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mmitchell_ai/status/937737599929663488",
    "tw_src_url_id": "937737599929663488",
    "tw_src_auth": "mmitchell_ai",
    "tw_text": "New paper up. We can improve performance across race and gender by learning about it and transferring it to a related task.\nhttps://arxiv.org/abs/1712.00193 ",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.00193"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/lmthang/status/937868844135100416",
    "tw_src_url_id": "937868844135100416",
    "tw_src_auth": "lmthang",
    "tw_text": "#NIPS2017 invited talk by @johnplattml on \"Powering the next 100 years\". Fusion energy holds promise. ML helps speed up physics experiments. https://www.facebook.com/nipsfoundation/videos/1552610871496813 … https://twitter.com/googleresearch/status/937867910525075456 …",
    "date_logged": "4 Dec 2017",
    "url_set": [
      "https://www.facebook.com/nipsfoundation/videos/1552610871496813",
      "https://twitter.com/googleresearch/status/937867910525075456"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alexggmatthews/status/937770064450797568",
    "tw_src_url_id": "937770064450797568",
    "tw_src_auth": "alexggmatthews",
    "tw_text": "Four great #NIPS2017 papers use GPflow: https://github.com/GPflow/GPflow  I'm here if you want to talk #GaussianProcesses #TensorFlow . \nhttps://papers.nips.cc/paper/6877-convolutional-gaussian-processes.pdf …\nhttps://papers.nips.cc/paper/6922-streaming-sparse-gaussian-process-approximations.pdf …\nhttps://papers.nips.cc/paper/7045-doubly-stochastic-variational-inference-for-deep-gaussian-processes.pdf …\nhttps://papers.nips.cc/paper/7115-identification-of-gaussian-process-state-space-models …\n@jameshensman @HSalimbeni @markvanderwilk @thdbui",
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
    "tw_src_auth": "furlanel",
    "tw_text": "Check out: Born Again Neural Networks  @ #nips2017 Metalearning Workshop http://metalearning.ml/papers/matelearn17_furlanello.pdf … @zacharylipton @AnimaAnandkumar \n\ntl;dr: sequential application of  Knowledge Distillation  over identical DenseNet models ystematically reduces CIFAR100 ---> 15% error with Densenet",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "http://metalearning.ml/papers/matelearn17_furlanello.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/korymath/status/938166908641144832",
    "tw_src_url_id": "938166908641144832",
    "tw_src_auth": "korymath",
    "tw_text": "Talks of the day... #NIPS2017 https://arxiv.org/pdf/1705.08947.pdf … and https://arxiv.org/pdf/1710.09829.pdf … \n\nCapsules and Deep Voice.",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1705.08947.pdf",
      "https://arxiv.org/pdf/1710.09829.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alexk_z/status/937977559832199169",
    "tw_src_url_id": "937977559832199169",
    "tw_src_auth": "alexk_z",
    "tw_text": "Slides from #NIPS2017 tutorial “Geometric deep learning\non graphs and manifolds”\nhttps://www.dropbox.com/s/zdosxw3nc3f1p2r/NIPS-GDL.pdf?dl=0 …",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://www.dropbox.com/s/zdosxw3nc3f1p2r/NIPS-GDL.pdf?dl=0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/928075536341131264",
    "tw_src_url_id": "928075536341131264",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Bounding and Counting Linear Regions of Deep Neural Networks. (arXiv:1711.02114v1 [cs.LG]) http://ift.tt/2zrHNoA ",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "http://ift.tt/2zrHNoA"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/938188706090856448",
    "tw_src_url_id": "938188706090856448",
    "tw_src_auth": "abursuc",
    "tw_text": "New GraphCut layer in PyTorch for differentiable submodular optimization https://github.com/josipd/torch-submod … proposed by Djolonga and Krause http://papers.nips.cc/paper/6702-differentiable-learning-of-submodular-functions … #NIPS2017",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://github.com/josipd/torch-submod",
      "http://papers.nips.cc/paper/6702-differentiable-learning-of-submodular-functions"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/938219461886197761",
    "tw_src_url_id": "938219461886197761",
    "tw_src_auth": "abursuc",
    "tw_text": "TrajGRU: improving ConvLSTM by learning the location-variant structure for recurrent connections in precipitation nowcasting  https://github.com/sxjscience/HKO-7 … #NIPS2017",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://github.com/sxjscience/HKO-7"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hamadakoichi/status/938202165197148160",
    "tw_src_url_id": "938202165197148160",
    "tw_src_auth": "hamadakoichi",
    "tw_text": "#NIPS2017 \"Deep Learning, Applications\" session\n- Program: https://nips.cc/Conferences/2017/Schedule?showParentSession=10022 …\n-Live Stream/Video: https://www.facebook.com/nipsfoundation/videos/1553634558061111/ …",
    "date_logged": "5 Dec 2017",
    "url_set": [
      "https://nips.cc/Conferences/2017/Schedule?showParentSession=10022",
      "https://www.facebook.com/nipsfoundation/videos/1553634558061111/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/micahstubbs/status/938433858445369344",
    "tw_src_url_id": "938433858445369344",
    "tw_src_auth": "micahstubbs",
    "tw_text": "#NIPS2017  https://arxiv.org/abs/1711.03678  https://twitter.com/abursuc/status/938433145392676865 …",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.03678",
      "https://twitter.com/abursuc/status/938433145392676865"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/938245388858925062",
    "tw_src_url_id": "938245388858925062",
    "tw_src_auth": "dennybritz",
    "tw_text": "The generalization of AlphaGo Zero, called AlphaZero, achieves superhuman performance in all of Chess, Shogi, and Go. Starting from random play, and given no domain knowledge.\n\nNew paper from DeepMind: https://arxiv.org/abs/1712.01815 ",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.01815"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gwern/status/938552020482523137",
    "tw_src_url_id": "938552020482523137",
    "tw_src_auth": "gwern",
    "tw_text": "An idea I had sometime ago: use Paul Christiano's 'learning from preferences' RL agent (https://arxiv.org/abs/1706.03741 ) to learn to generate globally-coherent & meaningful music better than char-RNN: https://pastebin.com/zH2mv0Rx ",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1706.03741",
      "https://pastebin.com/zH2mv0Rx"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ajratner/status/938570589807063040",
    "tw_src_url_id": "938570589807063040",
    "tw_src_auth": "ajratner",
    "tw_text": "Come check out our #NIPS2017 poster tonight (#119) on automating data augmentation given black-box transformations (paper: http://goo.gl/V2bSBd ). Repo now has one-liner Keras bindings http://goo.gl/35ey8m ! pic.twitter.com/qG3LcaeAXC",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "http://goo.gl/V2bSBd",
      "http://goo.gl/35ey8m"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ajratner/status/938570735445880832",
    "tw_src_url_id": "938570735445880832",
    "tw_src_auth": "ajratner",
    "tw_text": "Blog post: https://goo.gl/Y9yUY3 ",
    "date_logged": "6 Dec 2017",
    "url_set": [
      "https://goo.gl/Y9yUY3"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nmfeeds/status/938758502750699520",
    "tw_src_url_id": "938758502750699520",
    "tw_src_auth": "nmfeeds",
    "tw_text": "[O] http://arxiv.org/abs/1712.01914  State spaces of convolutional codes, codings and encoders. In this paper we give a compact pre...",
    "date_logged": "7 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.01914"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/938611050794033152",
    "tw_src_url_id": "938611050794033152",
    "tw_src_auth": "pabbeel",
    "tw_text": "Thanks to everyone who made it to my talk today!  Here are the slides:\nhttps://www.dropbox.com/s/fdw7q8mx3x4wr0c/2017_12_xx_NIPS-keynote-final.pdf?dl=0 … . #nips2017",
    "date_logged": "7 Dec 2017",
    "url_set": [
      "https://www.dropbox.com/s/fdw7q8mx3x4wr0c/2017_12_xx_NIPS-keynote-final.pdf?dl=0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/938864716486623232",
    "tw_src_url_id": "938864716486623232",
    "tw_src_auth": "hardmaru",
    "tw_text": "Language Modeling with Recurrent Highway Hypernetworks. Nice theoretical analysis of Hypernetworks. They show RHNs to be much better than LSTMs for context-dependent RNN weights. #nips2017 http://papers.nips.cc/paper/6919-language-modeling-with-recurrent-highway-hypernetworks … pic.twitter.com/IRf5h9HrKf",
    "date_logged": "7 Dec 2017",
    "url_set": [
      "http://papers.nips.cc/paper/6919-language-modeling-with-recurrent-highway-hypernetworks"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/theophaneweber/status/938518775053279232",
    "tw_src_url_id": "938518775053279232",
    "tw_src_auth": "theophaneweber",
    "tw_text": "If you want to know more about our work on imagination-augmented agents, which blend model-free and model-based RL, I am speaking today at 3:05, or come to the poster #139 tonight :) #nips2017 pic.twitter.com/5Oo7v9rtZa",
    "date_logged": "7 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/lyeskhalil/status/938907443597209600",
    "tw_src_url_id": "938907443597209600",
    "tw_src_auth": "lyeskhalil",
    "tw_text": "A recent direction in ML that addresses this dichotomy is using robust optimization for training ML models, which makes the formulation and training more principled e.g. #NIPS2017 best paper: Hongseok Namkoong, John Duchi. Variance-based Regularization with Convex Objectives.",
    "date_logged": "7 Dec 2017",
    "url_set": null
  },
  {
    "tw_src_url": "https://twitter.com/paidicreed/status/939297769113579520",
    "tw_src_url_id": "939297769113579520",
    "tw_src_auth": "paidicreed",
    "tw_text": "Using Noisy Extractions to Discover Causal Knowledge. Cool paper at #AKBC2017 #NIPS2017 https://arxiv.org/abs/1711.05900 ",
    "date_logged": "8 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.05900"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/939266690717646848",
    "tw_src_url_id": "939266690717646848",
    "tw_src_auth": "_rockt",
    "tw_text": "#AKBC2017 Best Paper Award for Rajarshi Das, Shehzaad Dhuliawala, Manzil Zaheer, Luke Vilnis, Ishan Durugkar, Akshay Krishnamurthy, Alex Smola and Andrew McCallum: \"Go for a Walk and Arrive at the Answer: Reasoning Over Paths in Knowledge Bases using Reinforcement Learning\" pic.twitter.com/s1g7xLzu0q",
    "date_logged": "8 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/anca_dmtrch/status/939223597129777152",
    "tw_src_url_id": "939223597129777152",
    "tw_src_auth": "anca_dmtrch",
    "tw_text": "\"Poincaré Embeddings for Learning Hierarchical Representations\" is one of my favourite papers at #NIPS2017 - such a simple & elegant solution! More info: https://arxiv.org/pdf/1705.08039.pdf …\n\n#AKBC2017 pic.twitter.com/wShA4swFk3",
    "date_logged": "8 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1705.08039.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/FrankVanHarmele/status/939545836249337857",
    "tw_src_url_id": "939545836249337857",
    "tw_src_auth": "FrankVanHarmele",
    "tw_text": "Sad.  Apparently the words \"theoretical\" and \"impediments to machine learning\" are enough to turn off the NIPS crowd.... Paper at http://web.cs.ucla.edu/~kaoru/theoretical-impediments.pdf …",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "http://web.cs.ucla.edu/~kaoru/theoretical-impediments.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JeffDean/status/939533798865231872",
    "tw_src_url_id": "939533798865231872",
    "tw_src_auth": "JeffDean",
    "tw_text": "Slides from my talk in yesterday's ML Systems workshop are now up at  http://learningsys.org/nips17/assets/slides/dean-nips17.pdf …\n#NIPS2017",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "http://learningsys.org/nips17/assets/slides/dean-nips17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jmtomczak/status/939483220474761217",
    "tw_src_url_id": "939483220474761217",
    "tw_src_auth": "jmtomczak",
    "tw_text": "Compression of neural networks using L0 norm is not differentiable. Or it is? @ChrLouizos @wellingmax and @dpkingma show how to do that! A neat paper on learning sparse neural networks using L0 regularization: https://arxiv.org/pdf/1712.01312.pdf … pic.twitter.com/SIWDSufW4q",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.01312.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jackrusher/status/939414063112736768",
    "tw_src_url_id": "939414063112736768",
    "tw_src_auth": "jackrusher",
    "tw_text": "If you follow that road some distance, it leads to Church \nhttps://web.stanford.edu/~ngoodman/papers/churchUAI08_rev2.pdf …",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://web.stanford.edu/~ngoodman/papers/churchUAI08_rev2.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/TerryUm_ML/status/939276267077144582",
    "tw_src_url_id": "939276267077144582",
    "tw_src_auth": "TerryUm_ML",
    "tw_text": "Seq2Seq tutorial @ICML2017 by @OriolVinyalsML & Navdeep Jaitly https://sites.google.com/view/seq2seq-icml17 … pic.twitter.com/izy2m3h4KC",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://sites.google.com/view/seq2seq-icml17"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_hylandSL/status/939264078152790017",
    "tw_src_url_id": "939264078152790017",
    "tw_src_auth": "_hylandSL",
    "tw_text": "I've uploaded my poster on generating medical data with recurrent GANs (#ml4health #NIPS2017) for those who didn't have time to see it: https://github.com/ratschlab/RGAN/blob/master/presentations/nips_ml4h.pdf … and paper here: https://arxiv.org/abs/1706.02633  pic.twitter.com/dnkwNaJDIm",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://github.com/ratschlab/RGAN/blob/master/presentations/nips_ml4h.pdf",
      "https://arxiv.org/abs/1706.02633"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Smerity/status/939612278835445760",
    "tw_src_url_id": "939612278835445760",
    "tw_src_auth": "Smerity",
    "tw_text": "In the #NIPS2017 supercomputing workshop, @Azaliamirh (co-author on Outrageously Large Neural Networks) showing device placement for neural networks should likely be left to RL, not humans!\nhttps://arxiv.org/abs/1706.04972  pic.twitter.com/fLPm0Xxb54",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1706.04972"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BartWronsk/status/939190176647020544",
    "tw_src_url_id": "939190176647020544",
    "tw_src_auth": "BartWronsk",
    "tw_text": "You don’t even need to look as far as potentially slow SGD: many image processing operations can be expressed as least squares trainable filters if you have L2 loss function, eg https://research.googleblog.com/2016/11/enhance-raisr-sharp-images-with-machine.html … https://arxiv.org/abs/1711.10700 ",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://research.googleblog.com/2016/11/enhance-raisr-sharp-images-with-machine.html",
      "https://arxiv.org/abs/1711.10700"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NalKalchbrenner/status/939644795894382592",
    "tw_src_url_id": "939644795894382592",
    "tw_src_auth": "NalKalchbrenner",
    "tw_text": "Slides from my #BayesianDL workshop at #NIPS17 on underlying principles and recent developments in Autoregressive Generative Networks, \"AGN\" not to be confused with \"GAN\" :-) https://goo.gl/SspV4Q  pic.twitter.com/l6QUwwCPTC",
    "date_logged": "9 Dec 2017",
    "url_set": [
      "https://goo.gl/SspV4Q"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/guyvdb/status/939631606460907520",
    "tw_src_url_id": "939631606460907520",
    "tw_src_auth": "guyvdb",
    "tw_text": "Our work on a Semantic Loss function for deep learning with unlabeled data and/or complex constraints. Now in the learning with limited data workshop #NIPS2017 http://web.cs.ucla.edu/~guyvdb/papers/XuArxiv17.pdf … pic.twitter.com/2BlXlaUjta",
    "date_logged": "10 Dec 2017",
    "url_set": [
      "http://web.cs.ucla.edu/~guyvdb/papers/XuArxiv17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arshtvk/status/938847449421975552",
    "tw_src_url_id": "938847449421975552",
    "tw_src_auth": "arshtvk",
    "tw_text": "Fabio and I will present our recent joint works at the Deep Reinforcement Learning Symposium (6:00 pm, Hall A): “Action Branching Architectures for Deep Reinforcement Learning” (http://arxiv.org/abs/1711.08946 ) & “Time Limits in Reinforcement Learning” (http://arxiv.org/abs/1712.00378 ) #NIPS2017 pic.twitter.com/fHl5aH2SQg",
    "date_logged": "10 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08946",
      "http://arxiv.org/abs/1712.00378"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arshtvk/status/935112991858741248",
    "tw_src_url_id": "935112991858741248",
    "tw_src_auth": "arshtvk",
    "tw_text": "Our paper, \"Action Branching Architectures for Deep Reinforcement Learning\", with Fabio Pardo and Petar Kormushev has been accepted at AAAI 2018! http://arxiv.org/abs/1711.08946  pic.twitter.com/Fp3HUxn7u2",
    "date_logged": "10 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1711.08946"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MaksymDel/status/938925771590127618",
    "tw_src_url_id": "938925771590127618",
    "tw_src_auth": "MaksymDel",
    "tw_text": "Current mood: \nStyle Transfer from Non-Parallel Text by Cross-Alignment \nVideo: https://youtu.be/OyjXG44j-gs  ( from #NIPS2017 )\nPaper: https://arxiv.org/abs/1705.09655  ( updated )\nCode: https://github.com/shentianxiao/language-style-transfer … ( @TensorFlow )",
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
    "tw_src_auth": "SpaceAnubis",
    "tw_text": "Judea Pearl's poster!! Unfortunately not many ppl knew about the talk due to the app not showing details of the workshop :( #NIPS2017 pic.twitter.com/mnfD155XUD",
    "date_logged": "10 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/deborahhanus/status/939911194806181888",
    "tw_src_url_id": "939911194806181888",
    "tw_src_auth": "deborahhanus",
    "tw_text": "Another fantastic poster from the #blackinAI poster session. This one is from @SakinatTijani! #NIPS2017 #WiML2017 pic.twitter.com/9k5SpJYGtR",
    "date_logged": "10 Dec 2017",
    "url_set": []
  },
  {
    "tw_src_url": "https://twitter.com/bit_player/status/940047200662405121",
    "tw_src_url_id": "940047200662405121",
    "tw_src_auth": "bit_player",
    "tw_text": "The short paper by Judea Pearl, on impediments to machine learning, that he reported delivered to a near-empty room at @NIPS2017. http://web.cs.ucla.edu/~kaoru/theoretical-impediments.pdf …",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://web.cs.ucla.edu/~kaoru/theoretical-impediments.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/940052399665774592",
    "tw_src_url_id": "940052399665774592",
    "tw_src_auth": "hardmaru",
    "tw_text": "Machine Learning is going to replace many heuristics used in computer systems design. Nice talk by @JeffDean about the future trends. http://learningsys.org/nips17/assets/slides/dean-nips17.pdf … pic.twitter.com/eXUbnSVY2u",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://learningsys.org/nips17/assets/slides/dean-nips17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ankurhandos/status/940202181088677888",
    "tw_src_url_id": "940202181088677888",
    "tw_src_auth": "ankurhandos",
    "tw_text": "Progressive Neural Architecture Search https://arxiv.org/pdf/1712.00559.pdf … doesn't use RL or Genetic Algorithms instead SMBO (Sequential Model Based Optimisation) ala A* search.",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.00559.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940404157818785792",
    "tw_src_url_id": "940404157818785792",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Capsule Network Performance on Complex Data. (arXiv:1712.03480v1 [stat.ML]) http://ift.tt/2z2tCWq ",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2z2tCWq"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940404169235664896",
    "tw_src_url_id": "940404169235664896",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Neumann Optimizer: A Practical Optimization Algorithm for Deep Neural Networks. (arXiv:1712.03298v1 [cs.LG]) http://ift.tt/2z2j3mh ",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2z2j3mh"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940032751423467520",
    "tw_src_url_id": "940032751423467520",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "RelNN: A Deep Neural Model for Relational Learning. (arXiv:1712.02831v1 [stat.ML]) http://ift.tt/2yXMcPr ",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2yXMcPr"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940032729164406784",
    "tw_src_url_id": "940032729164406784",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Dynamic Deep Neural Networks: Optimizing Accuracy-Efficiency Trade-offs by Selective Execution. (arXiv:1701.00299v2 [cs.LG] UPDATED) http://ift.tt/2j247O5 ",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2j247O5"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/940032723141378049",
    "tw_src_url_id": "940032723141378049",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Bayesian Paragraph Vectors. (arXiv:1711.03946v2 [cs.CL] UPDATED) http://ift.tt/2zC6aQv ",
    "date_logged": "11 Dec 2017",
    "url_set": [
      "http://ift.tt/2zC6aQv"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/940434527033335808",
    "tw_src_url_id": "940434527033335808",
    "tw_src_auth": "StatsPapers",
    "tw_text": "Artificial Intelligence and Statistics. http://arxiv.org/abs/1712.03779 ",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.03779"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mat_kelcey/status/940527181561602048",
    "tw_src_url_id": "940527181561602048",
    "tw_src_auth": "mat_kelcey",
    "tw_text": "\"AlphaZero - Mastering Games without human knowledge\"\nDavid Silver invited talk \nDeep Reinforcement Learning Symposium #nips2017\nhttps://www.youtube.com/watch?v=A3ekFcZ3KNw …",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://www.youtube.com/watch?v=A3ekFcZ3KNw"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RDBinns/status/940555511547691010",
    "tw_src_url_id": "940555511547691010",
    "tw_src_auth": "RDBinns",
    "tw_text": "New paper: \"Fairness in Machine Learning: Lessons from Political Philosophy\", to be presented at the Conference on Fairness, Accountability, and Transparency in NY next year. Preprint: \nhttps://papers.ssrn.com/sol3/papers.cfm?abstract_id=3086546 …",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3086546"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxivml/status/915066805089132544",
    "tw_src_url_id": "915066805089132544",
    "tw_src_auth": "arxivml",
    "tw_text": "\"Deep Abstract Q-Networks\",\nMelrose Roderick, Christopher Grimm, Stefanie Tellex\nhttps://arxiv.org/abs/1710.00459 ",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.00459"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/940231137082925056",
    "tw_src_url_id": "940231137082925056",
    "tw_src_auth": "_rockt",
    "tw_text": "Talk recording (starting at 28:30min): https://www.facebook.com/nipsfoundation/videos/1554402331317667 …\nSlides: https://rockt.github.com/pdf/rocktaschel2017end-slides.pdf …\nPoster: https://rockt.github.io/pdf/rocktaschel2017end-poster.pdf …\nPaper: https://arxiv.org/abs/1705.11040  https://twitter.com/_rockt/status/940229789159436289 …",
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
    "tw_src_auth": "pabbeel",
    "tw_text": "All my #NIPS2017 slides in one place!\nKeynote main conf: http://bit.ly/2BFVpyg \nMeta-learning symp: http://bit.ly/2yiunXz \nRobot Learning ws: http://bit.ly/2AMsPYB \nLearning in Transportation ws: http://bit.ly/2yieBfn  [w/Greg Kahn]\nHierarchical RL ws: http://bit.ly/2AxFtOE ",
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
    "tw_src_auth": "ankurhandos",
    "tw_text": "Peephole: Predicting Network Performance Before Training. https://arxiv.org/pdf/1712.03351.pdf … Interesting that they predict the accuracy of a network treating modular blocks as vectors embeddings and using LSTM to predict the accuracy even before training the network.",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.03351.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/adamianou/status/940660587964588033",
    "tw_src_url_id": "940660587964588033",
    "tw_src_auth": "adamianou",
    "tw_text": "Link to my slides on VI for Deep GPs at the #NIPS2017 workshop on approximate inference: http://adamian.github.io/talks/Damianou_NIPS17.pdf … Thanks to @dustinvtran and other organizers!",
    "date_logged": "12 Dec 2017",
    "url_set": [
      "http://adamian.github.io/talks/Damianou_NIPS17.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kmdouglass/status/940890304382631936",
    "tw_src_url_id": "940890304382631936",
    "tw_src_auth": "kmdouglass",
    "tw_text": "Is anyone following all the recent Deep Learning for microscopy image enhancement work? Can I interpret the approach as a different means of deconvolution? I'm still trying to wrap my head around it. https://www.osapublishing.org/optica/abstract.cfm?URI=optica-4-11-1437 …",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "https://www.osapublishing.org/optica/abstract.cfm?URI=optica-4-11-1437"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/941101760017399808",
    "tw_src_url_id": "941101760017399808",
    "tw_src_auth": "hardmaru",
    "tw_text": "\"Born Again Neural Networks\" \nBy distilling a teacher model to a student model with an identical architecture, the student outperforms the teacher. They get CIFAR-100 test error down to ~15% using a DenseNet. http://metalearning.ml/papers/metalearn17_furlanello.pdf …",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "http://metalearning.ml/papers/metalearn17_furlanello.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/CSProfKGD/status/941128239182835712",
    "tw_src_url_id": "941128239182835712",
    "tw_src_auth": "CSProfKGD",
    "tw_text": "Mathematics of #DeepLearning https://arxiv.org/abs/1712.04741  pic.twitter.com/2Gz6aKGbzv",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04741"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jekbradbury/status/941145323526791168",
    "tw_src_url_id": "941145323526791168",
    "tw_src_auth": "jekbradbury",
    "tw_text": "Xinkun Nie and Stefan Wager demonstrate that a good machine learning model (including a CNN) can be turned into a good estimator of causal (\"treatment\") effects https://arxiv.org/abs/1712.04912 ",
    "date_logged": "13 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04912"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/stanfordnlp/status/941338772569915392",
    "tw_src_url_id": "941338772569915392",
    "tw_src_auth": "stanfordnlp",
    "tw_text": "Deep Learning, Language and Cognition: Video of an introductory talk on computational linguistics for a broad audience—from hand-written rules to modern neural net models—by Christopher Manning (@chrmanning) at IAS, Princeton. #NLProc https://video.ias.edu/machinelearning/2017/1115-ChristopherManning … pic.twitter.com/Y55DrvKbYq",
    "date_logged": "14 Dec 2017",
    "url_set": [
      "https://video.ias.edu/machinelearning/2017/1115-ChristopherManning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/941424225046458369",
    "tw_src_url_id": "941424225046458369",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "Underrated paper - \"Deep Learning Scaling is Predictable, Empirically,\" Hestness et al.: https://arxiv.org/abs/1712.00409 ",
    "date_logged": "14 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.00409"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StrongDuality/status/941401247923318784",
    "tw_src_url_id": "941401247923318784",
    "tw_src_auth": "StrongDuality",
    "tw_text": "If you missed the Deep Learning at Supercomputing Scale workshop at NIPS, the slides for many of the talks (including mine) are now live @ http://supercomputersfordl2017.github.io ",
    "date_logged": "14 Dec 2017",
    "url_set": [
      "http://supercomputersfordl2017.github.io"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/celiaricoperez/status/941599871697502208",
    "tw_src_url_id": "941599871697502208",
    "tw_src_auth": "celiaricoperez",
    "tw_text": "Making sense of neural Machine Translation @MikelForcada https://benjamins.com/#catalog/journals/ts.6.2.06for/details …",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://benjamins.com/#catalog/journals/ts.6.2.06for/details"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arankhanna/status/941418019246497794",
    "tw_src_url_id": "941418019246497794",
    "tw_src_auth": "arankhanna",
    "tw_text": "Our group's paper at #NIPS2017 on using sum product networks in CNNs to greatly reduce the number of multiply accumulate operations needed during prediction is now on arxiv. Must read for folks interested in compute efficient deep networks https://buff.ly/2nWAWiE ",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://buff.ly/2nWAWiE"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/941386145316745216",
    "tw_src_url_id": "941386145316745216",
    "tw_src_auth": "zacharylipton",
    "tw_text": "Typical crowd-sourcing: collect k labels per example & majority vote. New work with Ashish Khetan & @AnimaAnandkumar provides theoretical and empirical evidence that when data is plentiful, it's better to label once and move on! https://arxiv.org/abs/1712.04577 ",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04577"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/colinraffel/status/941493451509587969",
    "tw_src_url_id": "941493451509587969",
    "tw_src_auth": "colinraffel",
    "tw_text": "New paper with Chung-Cheng Chiu: Monotonic Chunkwise Attention (MoChA), an online/linear-time attention mechanism which computes soft attention over small chunks with adaptively set boundaries. Matches the performance of (offline) softmax attention on WSJ! http://arxiv.org/abs/1712.05382  pic.twitter.com/w3gtV2Ig5f",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.05382"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/941487978656010240",
    "tw_src_url_id": "941487978656010240",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Deep Prior,\" Lacoste et al. (inc. @negar_rz and @DavidSKrueger), Element AI - from NIPS workshop on Bayesian DL: https://arxiv.org/abs/1712.05016 ",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.05016"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/934959435247525888",
    "tw_src_url_id": "934959435247525888",
    "tw_src_auth": "pabbeel",
    "tw_text": "Richard Feynman: \"What I cannot create, I do not understand.\"  In his spirit, a stab at a generative model approach to classification:\n\"Safer Classification by Synthesis\" w/ William Wang, Angelina Wang, Aviv Tamar, Xi Chen\nhttps://arxiv.org/abs/1711.08534 ",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1711.08534"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/941489837399592960",
    "tw_src_url_id": "941489837399592960",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"MentorNet: Regularizing Very Deep Neural Networks on Corrupted Labels,\" Jiang et al., Google/Stanford: https://arxiv.org/abs/1712.05055  nice results",
    "date_logged": "15 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.05055"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DataScienceToni/status/941758118060376064",
    "tw_src_url_id": "941758118060376064",
    "tw_src_auth": "DataScienceToni",
    "tw_text": "Historical word embeddings for English, French, German, & Chinese- provided by Stanford to facilitate research in linguistic, history, & digital media https://nlp.stanford.edu/projects/histwords/ … #w2v #linguistics",
    "date_logged": "16 Dec 2017",
    "url_set": [
      "https://nlp.stanford.edu/projects/histwords/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/no_identd/status/942086731578396673",
    "tw_src_url_id": "942086731578396673",
    "tw_src_auth": "no_identd",
    "tw_text": "Both of them won, @compstorylab Alum Jake Ryland Williams wrote a paper with Giovanni C. Santia, \"Is space a word, too?\" (https://arxiv.org/abs/1710.07729  [2017]): https://twitter.com/daniel_bilar/status/922631542526087168 …",
    "date_logged": "16 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.07729",
      "https://twitter.com/daniel_bilar/status/922631542526087168"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/941926366924234752",
    "tw_src_url_id": "941926366924234752",
    "tw_src_auth": "ml_review",
    "tw_text": "\"Mathematics of Deep Learning\"\n\nTutorial reviews global optimality, geometric stability, and invariance of the learned representations in DL.\n\nhttps://arxiv.org/abs/1712.04741  #MachineLearning",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.04741"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/942069263376044035",
    "tw_src_url_id": "942069263376044035",
    "tw_src_auth": "rsalakhu",
    "tw_text": "Slides from my talk at the NIPS Deep Reinforcement Learning Symposium on NeuralMap. Joint work with Emilio Parisotto.  \nhttp://www.cs.cmu.edu/~rsalakhu/NIPS2017_StructureMemoryForDeepRL.pdf … pic.twitter.com/OdNxgWnX1Z",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "http://www.cs.cmu.edu/~rsalakhu/NIPS2017_StructureMemoryForDeepRL.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/benbendc/status/869897565936001024",
    "tw_src_url_id": "869897565936001024",
    "tw_src_auth": "benbendc",
    "tw_text": "Algorithmic Accountability: Design for Safety #AlanTuringInstitute at British Library https://youtu.be/UWuDgY8aHmU  @hcil_umd @umdcs @umdresearch",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "https://youtu.be/UWuDgY8aHmU"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DeepSpiker/status/942465201147916290",
    "tw_src_url_id": "942465201147916290",
    "tw_src_auth": "DeepSpiker",
    "tw_text": "Finally had time to read these papers on Lipschitz properties of CNNs and a few more refs. If you care about optimisation(convergence), invariances or just doing proper DL, they are highly recommended reads.\nhttps://arxiv.org/pdf/1701.05217.pdf …\nhttps://arxiv.org/pdf/1601.04920.pdf …\nhttps://arxiv.org/pdf/1512.06293.pdf …",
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
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Targeted Backdoor Attacks on Deep Learning Systems Using Data Poisoning,\" Chen et al.: https://arxiv.org/abs/1712.05526 \n\nLike BadNets but without knowledge/control of the model being attacked.",
    "date_logged": "17 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.05526"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mrdrozdov/status/942816917362040834",
    "tw_src_url_id": "942816917362040834",
    "tw_src_auth": "mrdrozdov",
    "tw_text": "Cool paper from FB about their machine learning infra. Train on GPU. Predict on CPU. https://research.fb.com/publications/applied-machine-learning-at-facebook-a-datacenter-infrastructure-perspective/ … pic.twitter.com/kSbqpreCug",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://research.fb.com/publications/applied-machine-learning-at-facebook-a-datacenter-infrastructure-perspective/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeffclune/status/942831412364718081",
    "tw_src_url_id": "942831412364718081",
    "tw_src_auth": "jeffclune",
    "tw_text": "Welcoming the era of deep neuroevolution. Simple GA trains DNNs on Atari (competes with DQN, A3C, ES). Random search also competitive!\n\nhttps://eng.uber.com/deep-neuroevolution/ …",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://eng.uber.com/deep-neuroevolution/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/942888880331771904",
    "tw_src_url_id": "942888880331771904",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "One of my fave charts of this year - because of Rainbow's impressive performance, the aesthetically pleasing line , and because my forecast was that something would beat A3C with 5% of the training this year  https://arxiv.org/abs/1710.02298  pic.twitter.com/h3KiVmOhtA",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.02298"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/WilliamWangNLP/status/942917098971414530",
    "tw_src_url_id": "942917098971414530",
    "tw_src_auth": "WilliamWangNLP",
    "tw_text": "Congrats our undergraduate research student Ke Ni for being named the honorable mention for the Computing Research Association's (CRA) Outstanding Undergraduate Researcher Award 2018. His paper: http://www.cs.ucsb.edu/~william/papers/ijcnlp2017.pdf … https://twitter.com/WilliamWangNLP/status/903708618905665536 …",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "http://www.cs.ucsb.edu/~william/papers/ijcnlp2017.pdf",
      "https://twitter.com/WilliamWangNLP/status/903708618905665536"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hillbig/status/942700314339164161",
    "tw_src_url_id": "942700314339164161",
    "tw_src_auth": "hillbig",
    "tw_text": "Wasserstein distance is used for image processing and learning generative models. Although it is hard to compute this distance efficiently, we can embed the data into the space where Euclidean distance simulates Wasserstein distance.  https://arxiv.org/abs/1710.07457 ",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1710.07457"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_CV/status/942955359957803008",
    "tw_src_url_id": "942955359957803008",
    "tw_src_auth": "arxiv_cs_CV",
    "tw_text": "A Pitfall of Unsupervised Pre-Training. http://arxiv.org/abs/1703.04332v4 …",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1703.04332v4"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hamadakoichi/status/942637490002845696",
    "tw_src_url_id": "942637490002845696",
    "tw_src_auth": "hamadakoichi",
    "tw_text": "\"GANs for Limited Labeled Data\", NIPS 2017 Workshop on Limited Labeled Data: Weak Supervision and Beyond. http://www.iangoodfellow.com/slides/2017-12-09-label.pdf …",
    "date_logged": "18 Dec 2017",
    "url_set": [
      "http://www.iangoodfellow.com/slides/2017-12-09-label.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/943058843994484736",
    "tw_src_url_id": "943058843994484736",
    "tw_src_auth": "arxiv_org",
    "tw_text": "Lightweight Neural Networks. http://arxiv.org/abs/1712.05695  pic.twitter.com/avDKwSvGcP",
    "date_logged": "19 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1712.05695"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SethLargo/status/942799426212556800",
    "tw_src_url_id": "942799426212556800",
    "tw_src_auth": "SethLargo",
    "tw_text": "What are neural networks really learning about language?http://people.csail.mit.edu/belinkov/assets/pdf/ijcnlp2017-semantics.pdf …",
    "date_logged": "19 Dec 2017",
    "url_set": [
      "http://people.csail.mit.edu/belinkov/assets/pdf/ijcnlp2017-semantics.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/943320739788328960",
    "tw_src_url_id": "943320739788328960",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "Looks like a good review - Adversarial Examples: Attacks and Defenses for Deep Learning,\" Yuan et al.: https://arxiv.org/abs/1712.07107 ",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.07107"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mat_kelcey/status/574590702157369345",
    "tw_src_url_id": "574590702157369345",
    "tw_src_auth": "mat_kelcey",
    "tw_text": "\"Improved Semantic Representations From Tree-Structured Long Short-Term Memory Networks\" http://arxiv.org/abs/1503.00075 ",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "http://arxiv.org/abs/1503.00075"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KaiLashArul/status/938597209284730880",
    "tw_src_url_id": "938597209284730880",
    "tw_src_auth": "KaiLashArul",
    "tw_text": "Online Learning with Gated Linear Networks: https://arxiv.org/abs/1712.01897  . Hot on the heels of the NIPS debate on rigour, a very different kind of network and optimisation compared to deep learning. Lots of theory (building on compression) and impressive online learning capabilities.",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.01897"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/943676469775163393",
    "tw_src_url_id": "943676469775163393",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Learning to Act Properly: Predicting and Explaining Affordances from Images,\" Chuang et al.: https://arxiv.org/abs/1712.07576  Wild new dataset/problem. pic.twitter.com/clNQFKfehH",
    "date_logged": "20 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.07576"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Smerity/status/943966738529402880",
    "tw_src_url_id": "943966738529402880",
    "tw_src_auth": "Smerity",
    "tw_text": "Architecture search is slow due to the cost of full experiments. We define a DSL for constructing RNNs and then filter candidates by estimating their performance using a TreeLSTM ranking function.\nBlog: https://einstein.ai/research/domain-specific-language-for-automated-rnn-architecture-search …\nPaper: https://arxiv.org/abs/1712.07316  pic.twitter.com/IsLPQFDvYK",
    "date_logged": "21 Dec 2017",
    "url_set": [
      "https://einstein.ai/research/domain-specific-language-for-automated-rnn-architecture-search",
      "https://arxiv.org/abs/1712.07316"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aeronlaffere/status/943999574976487424",
    "tw_src_url_id": "943999574976487424",
    "tw_src_auth": "aeronlaffere",
    "tw_text": "Subtyping cognitive profiles in Autism Spectrum Disorder using a random forest algorithm https://www.sciencedirect.com/science/article/pii/S1053811917310686 …",
    "date_logged": "21 Dec 2017",
    "url_set": [
      "https://www.sciencedirect.com/science/article/pii/S1053811917310686"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/943676209816395777",
    "tw_src_url_id": "943676209816395777",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Deep Regression Forests for Age Estimation,\" Shen et al.: https://arxiv.org/abs/1712.07195  Very big improvement over the state of the art (purportedly at least).",
    "date_logged": "21 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.07195"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aeronlaffere/status/944402440400588800",
    "tw_src_url_id": "944402440400588800",
    "tw_src_auth": "aeronlaffere",
    "tw_text": "Artificial intelligence: a new theoretical psychology? http://www.sciencedirect.com/science/article/pii/0010027781900469 …",
    "date_logged": "22 Dec 2017",
    "url_set": [
      "http://www.sciencedirect.com/science/article/pii/0010027781900469"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gabrielpeyre/status/944504901459218432",
    "tw_src_url_id": "944504901459218432",
    "tw_src_auth": "gabrielpeyre",
    "tw_text": "Gradient descent is consistent with a first order ODE. Nesterov’s acceleration is consistent with a second order ODE. Nesterov is better in the worse case. Gradient is better for strongly convex. #NoFreeLunch\nhttps://arxiv.org/abs/1503.01243  pic.twitter.com/Bi5zO71iUp",
    "date_logged": "23 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1503.01243"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/944568285726511104",
    "tw_src_url_id": "944568285726511104",
    "tw_src_auth": "v_vashishta",
    "tw_text": "Adversarial Examples: Attacks and Defenses for #DeepLearning https://arxiv.org/pdf/1712.07107.pdf … #MachineLearning",
    "date_logged": "23 Dec 2017",
    "url_set": [
      "https://arxiv.org/pdf/1712.07107.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ericjang11/status/945015672291041280",
    "tw_src_url_id": "945015672291041280",
    "tw_src_auth": "ericjang11",
    "tw_text": "This survey on Deep Generative Modeling literature by @shakir_za and @deepspiker makes for excellent holiday reading! Comprehensive coverage of past work and connections to pre-DL ideas http://www.shakirm.com/slides/DeepGenModelsTutorial.pdf …",
    "date_logged": "24 Dec 2017",
    "url_set": [
      "http://www.shakirm.com/slides/DeepGenModelsTutorial.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ylecun/status/944426558772727808",
    "tw_src_url_id": "944426558772727808",
    "tw_src_auth": "ylecun",
    "tw_text": "Video of the public lecture I gave at the Institute for Advanced Studies in Princeton on December 12.\n\nThis talk... https://fb.me/5PuxFxBh0 ",
    "date_logged": "24 Dec 2017",
    "url_set": [
      "https://fb.me/5PuxFxBh0"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ml_review/status/946109795605663745",
    "tw_src_url_id": "946109795605663745",
    "tw_src_auth": "ml_review",
    "tw_text": "Semi-supervised Image Classification Explained\n\nReview of common semi-supervised algorithms\n\nhttps://thecuriousaicompany.com/mean-teacher/  #MachineLearning pic.twitter.com/9oQcfHRuhQ",
    "date_logged": "27 Dec 2017",
    "url_set": [
      "https://thecuriousaicompany.com/mean-teacher/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/946571747196915712",
    "tw_src_url_id": "946571747196915712",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "“CNN Is All You Need,” Qiming Chen and Ren Wu: https://arxiv.org/abs/1712.09662 \n\n44-46 BLEU on English->French",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09662"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/evolvingstuff/status/946577273984913409",
    "tw_src_url_id": "946577273984913409",
    "tw_src_auth": "evolvingstuff",
    "tw_text": "Would love to see this kind of analysis applied to RNNs, and also RL problem domains:\n\nVisualizing the Loss Landscape of Neural Nets\nhttps://arxiv.org/abs/1712.09913  pic.twitter.com/gEpluIlXZD",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09913"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pabbeel/status/946675096302903296",
    "tw_src_url_id": "946675096302903296",
    "tw_src_auth": "pabbeel",
    "tw_text": "We (led by @peterxichen) introduce a new generative model architecture combining causal convolutions with self attention. New SOTA log-likelihood results on CIFAR-10 (2.85 bits per dim) and 32×32 ImageNet (3.80 bits per dim).  https://arxiv.org/abs/1712.09763  and https://github.com/neocxi/pixelsnail-public …",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09763",
      "https://github.com/neocxi/pixelsnail-public"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deliprao/status/946669493555564544",
    "tw_src_url_id": "946669493555564544",
    "tw_src_auth": "deliprao",
    "tw_text": "ThunderSVM: a gpu accelerated drop-in replacement for libsvm with Python bindings. https://github.com/zeyiwen/thundersvm/blob/master/README.md … pic.twitter.com/BRTCcLoa3F",
    "date_logged": "29 Dec 2017",
    "url_set": [
      "https://github.com/zeyiwen/thundersvm/blob/master/README.md"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RogerGrosse/status/946790370578501637",
    "tw_src_url_id": "946790370578501637",
    "tw_src_auth": "RogerGrosse",
    "tw_text": "My vote for deep learning result of the year -- and this has gotten almost no hype -- is machine translation without parallel text. I'd thought this was impossible. Says something interesting about language.\n\nhttps://arxiv.org/abs/1710.04087 \nhttps://arxiv.org/abs/1710.11041 \nhttps://arxiv.org/abs/1711.00043 ",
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
    "tw_src_auth": "ogrisel",
    "tw_text": "Very interesting 2D viz of minimizers of deep networks on random directions with normalized param scales. flat / sharp geometry vs test error, underfitting attractors with non-informative (shattered gradients) gradients, depth vs width, skip connections https://arxiv.org/abs/1712.09913  pic.twitter.com/m0TP6KXoAH",
    "date_logged": "30 Dec 2017",
    "url_set": [
      "https://arxiv.org/abs/1712.09913"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearning4j/status/946900658141220864",
    "tw_src_url_id": "946900658141220864",
    "tw_src_auth": "deeplearning4j",
    "tw_text": "DeepZip: Lossless Compression using Recurrent Networks https://web.stanford.edu/class/cs224n/reports/2761006.pdf …",
    "date_logged": "31 Dec 2017",
    "url_set": [
      "https://web.stanford.edu/class/cs224n/reports/2761006.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nick_rhinehart/status/947860716849156096",
    "tw_src_url_id": "947860716849156096",
    "tw_src_auth": "nick_rhinehart",
    "tw_text": "Deep Sets was a neat structured prediction idea https://arxiv.org/pdf/1703.06114.pdf …",
    "date_logged": "Jan 1",
    "url_set": [
      "https://arxiv.org/pdf/1703.06114.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/stochastician/status/948028502812508160",
    "tw_src_url_id": "948028502812508160",
    "tw_src_auth": "stochastician",
    "tw_text": "“The Roles of Machine Learning in Biomedical Science” from the excellent @KordingLab @RoozbehFarhoodi and others  https://www.nae.edu/Publications/Bridge/176887/176976.aspx …",
    "date_logged": "Jan 1",
    "url_set": [
      "https://www.nae.edu/Publications/Bridge/176887/176976.aspx"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GaryMarcus/status/948364570120335363",
    "tw_src_url_id": "948364570120335363",
    "tw_src_auth": "GaryMarcus",
    "tw_text": "Top 10 reasons #deeplearning isn’t getting us to artificial general intelligence. A critique of deep learning, 5 years into its resurgence, by @garymarcus  https://arxiv.org/abs/1801.00631 ",
    "date_logged": "Jan 2",
    "url_set": [
      "https://arxiv.org/abs/1801.00631"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/948490336275456000",
    "tw_src_url_id": "948490336275456000",
    "tw_src_auth": "weballergy",
    "tw_text": "'Character-level Recurrent Neural Networks in Practice: Comparing Training and Sampling Schemes' https://arxiv.org/abs/1801.00632  #DeepLearning #MachineLearning #AI pic.twitter.com/A4nOeMxr3p",
    "date_logged": "Jan 3",
    "url_set": [
      "https://arxiv.org/abs/1801.00632"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/v_vashishta/status/948599843596812288",
    "tw_src_url_id": "948599843596812288",
    "tw_src_auth": "v_vashishta",
    "tw_text": "Whatever Does Not Kill Deep Reinforcement Learning, Makes It Stronger https://arxiv.org/pdf/1712.09344.pdf … #DeepLearning #DRL #MachineLearning",
    "date_logged": "Jan 3",
    "url_set": [
      "https://arxiv.org/pdf/1712.09344.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ylecun/status/921409820825178114",
    "tw_src_url_id": "921409820825178114",
    "tw_src_auth": "ylecun",
    "tw_text": "Video of the debate between Gary Marcus and me around the question \"Does AI need more innate machinery?\"\n\nTim... http://fb.me/1lQWTLuCY ",
    "date_logged": "Jan 4",
    "url_set": [
      "http://fb.me/1lQWTLuCY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mircomusolesi/status/948881707880640512",
    "tw_src_url_id": "948881707880640512",
    "tw_src_auth": "mircomusolesi",
    "tw_text": "New version of our survey \"Intelligent Notification Systems: A Survey of the State of the Art and Research Challenges” now on arXiv: http://arxiv.org/abs/1711.10171  Comments and suggestions more than welcome! \\w @mehrotrabhinav",
    "date_logged": "Jan 4",
    "url_set": [
      "http://arxiv.org/abs/1711.10171"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mmsltn/status/948369947826114560",
    "tw_src_url_id": "948369947826114560",
    "tw_src_auth": "mmsltn",
    "tw_text": "Folding mutant proteins using transfer learning, time-lagged variational auto-encoders, and enhanced sampling\n\nhttps://arxiv.org/abs/1801.00636  \n\ncc @HWaymentSteele , @vijaypande pic.twitter.com/ebAe7J6Twh",
    "date_logged": "Jan 4",
    "url_set": [
      "https://arxiv.org/abs/1801.00636"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rishi_raj/status/948223377893941249",
    "tw_src_url_id": "948223377893941249",
    "tw_src_auth": "rishi_raj",
    "tw_text": "Check out our latest (and send us your comments): \"Large-scale, high-resolution comparison of the core visual object recognition behavior of humans, monkeys, and state-of-the-art deep artificial neural networks\" https://www.biorxiv.org/content/early/2018/01/01/240614 …",
    "date_logged": "Jan 5",
    "url_set": [
      "https://www.biorxiv.org/content/early/2018/01/01/240614"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/keunwoochoi/status/949841500690681856",
    "tw_src_url_id": "949841500690681856",
    "tw_src_auth": "keunwoochoi",
    "tw_text": "https://arxiv.org/abs/1712.05577  \"Gradients explode - Deep Networks are shallow - ResNet explained\" by @dawnsongtweets. Truly appreciate the authors made such a complicated idea accessible but.. I'm twitting because there's an interesting typo of 'drawn' --> 'dawn'. Is it an easter egg? pic.twitter.com/uaDWumT0Tb",
    "date_logged": "Jan 7",
    "url_set": [
      "https://arxiv.org/abs/1712.05577"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/949607721464160258",
    "tw_src_url_id": "949607721464160258",
    "tw_src_auth": "hardmaru",
    "tw_text": "Neural Speed Reading via Skim-RNN. Inspired by speed-reading, Skim-RNN can dynamically decide to use a big RNN (read) or a small RNN (skim) at each time step, depending on importance of the input. Skim-RNN uses significantly lower computation vs normal RNN https://arxiv.org/abs/1711.02085  pic.twitter.com/uBJjJW9Aji",
    "date_logged": "Jan 7",
    "url_set": [
      "https://arxiv.org/abs/1711.02085"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MelodyGuan/status/950283661399617536",
    "tw_src_url_id": "950283661399617536",
    "tw_src_auth": "MelodyGuan",
    "tw_text": "kNN-UCB: a contextual multi-armed bandit algorithm based on UCB and k nearest neighbors that models non-linearities in the context space https://arxiv.org/abs/1801.01750 ",
    "date_logged": "Jan 8",
    "url_set": [
      "https://arxiv.org/abs/1801.01750"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/950532905863929857",
    "tw_src_url_id": "950532905863929857",
    "tw_src_auth": "dennybritz",
    "tw_text": "[1801.01586] A practical tutorial on autoencoders for nonlinear feature fusion: Taxonomy, models, software and guidelines https://arxiv.org/abs/1801.01586 \n\nThis looks like a very useful survey/tutorial paper.",
    "date_logged": "Jan 9",
    "url_set": [
      "https://arxiv.org/abs/1801.01586"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_onionesque/status/950604007277498368",
    "tw_src_url_id": "950604007277498368",
    "tw_src_auth": "_onionesque",
    "tw_text": "Our take on graph convolutions https://arxiv.org/pdf/1801.02144.pdf …, incidentally the question that lead to this paper are these tweets below that I am cribbing in. One of the main arguments: MPNNs or other graph CNNs are unlike image based CNNs in that they lack an analog for steerability. https://twitter.com/_onionesque/status/727709668722806784 …",
    "date_logged": "Jan 9",
    "url_set": [
      "https://arxiv.org/pdf/1801.02144.pdf",
      "https://twitter.com/_onionesque/status/727709668722806784"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_onionesque/status/728004796997832710",
    "tw_src_url_id": "728004796997832710",
    "tw_src_auth": "_onionesque",
    "tw_text": "These two basic posts by Chris Olah helped and are really awesome 1. http://colah.github.io/posts/2014-07-Understanding-Convolutions/ … 2. http://colah.github.io/posts/2014-12-Groups-Convolution/ …",
    "date_logged": "Jan 9",
    "url_set": [
      "http://colah.github.io/posts/2014-07-Understanding-Convolutions/",
      "http://colah.github.io/posts/2014-12-Groups-Convolution/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/seb_ruder/status/950607053835259904",
    "tw_src_url_id": "950607053835259904",
    "tw_src_auth": "seb_ruder",
    "tw_text": "The Automated Knowledge Base Construction (AKBC) at NIPS 2017 hosted by @_rockt should be a good starting point. http://www.akbc.ws/2017/ ",
    "date_logged": "Jan 9",
    "url_set": [
      "http://www.akbc.ws/2017/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nlpmattg/status/950643739734638593",
    "tw_src_url_id": "950643739734638593",
    "tw_src_auth": "nlpmattg",
    "tw_text": "There is something much better out there: https://openreview.net/forum?id=S1p31z-Ab …. Also related:  https://arxiv.org/abs/1705.00108 , which got a slightly better result than the paper you cited, with a related method, but ~6 months earlier (or more, if you count submission date to ACL).",
    "date_logged": "Jan 9",
    "url_set": [
      "https://openreview.net/forum?id=S1p31z-Ab",
      "https://arxiv.org/abs/1705.00108"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jmtomczak/status/950859312527798272",
    "tw_src_url_id": "950859312527798272",
    "tw_src_auth": "jmtomczak",
    "tw_text": "\"Recurrent Inference Machines for Solving Inverse Problems\" (https://arxiv.org/abs/1706.04008 ) by Patrick Putzky & @wellingmax is one of the best papers I read last year. A wonderful idea and great potential applications in medical domain or astronomy. pic.twitter.com/z63oMuhYts",
    "date_logged": "Jan 9",
    "url_set": [
      "https://arxiv.org/abs/1706.04008"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/katchwreck/status/818312339623555072",
    "tw_src_url_id": "818312339623555072",
    "tw_src_auth": "katchwreck",
    "tw_text": "1995 Dayan, Hinton, Neal, Zemel, The Helmholtz Machine..a form of hierarchical self-supervised learning http://www.mitpressjournals.org/doi/abs/10.1162/neco.1995.7.5.889#.WHMPvBsrJEY … @LanguageMIT",
    "date_logged": "Jan 9",
    "url_set": [
      "http://www.mitpressjournals.org/doi/abs/10.1162/neco.1995.7.5.889#.WHMPvBsrJEY"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/michaelbrundage/status/769044872204587010",
    "tw_src_url_id": "769044872204587010",
    "tw_src_auth": "michaelbrundage",
    "tw_text": "Entity embedding - alternative to one-hot-encoding categorical variables: http://arxiv.org/abs/1604.06737  (3rd place in a Kaggle competition).",
    "date_logged": "Jan 10",
    "url_set": [
      "http://arxiv.org/abs/1604.06737"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chibisi/status/951096382886170624",
    "tw_src_url_id": "951096382886170624",
    "tw_src_auth": "chibisi",
    "tw_text": "Awesome Arxiv paper for introducing gradient descent optimization algorithms by @seb_ruder. https://arxiv.org/abs/1609.04747  thanks a lot for such a valuable resource.\n\nA fine example of clear and transparent technical writing. ",
    "date_logged": "Jan 10",
    "url_set": [
      "https://arxiv.org/abs/1609.04747"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Maciej_Kula/status/951183746052644864",
    "tw_src_url_id": "951183746052644864",
    "tw_src_auth": "Maciej_Kula",
    "tw_text": "Short but sweet paper on the details of automatic differentiation in PyTorch: https://openreview.net/pdf?id=BJJsrmfCZ …",
    "date_logged": "Jan 10",
    "url_set": [
      "https://openreview.net/pdf?id=BJJsrmfCZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ToniCreswell/status/951451086698811393",
    "tw_src_url_id": "951451086698811393",
    "tw_src_auth": "ToniCreswell",
    "tw_text": "It's appeared: http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8253599 …\n\nGenerative Adversarial Networks: An overview",
    "date_logged": "Jan 11",
    "url_set": [
      "http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8253599"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/951178244757233664",
    "tw_src_url_id": "951178244757233664",
    "tw_src_auth": "goodfellow_ian",
    "tw_text": "To gain some idea of the far future of ML security, we studied a simple toy problem called \"adversarial spheres,\" simulating a future where advanced ML models are extremely accurate. We find that even then, an adversary can still easily fool them. https://arxiv.org/abs/1801.02774 ",
    "date_logged": "Jan 11",
    "url_set": [
      "https://arxiv.org/abs/1801.02774"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/951773636884647938",
    "tw_src_url_id": "951773636884647938",
    "tw_src_auth": "_rockt",
    "tw_text": "Neural Program Synthesis with Priority Queue Training https://arxiv.org/abs/1801.03526  ...with a lot of pointers to recent program synthesis work! pic.twitter.com/dKb6YZ0Xhb",
    "date_logged": "Jan 12",
    "url_set": [
      "https://arxiv.org/abs/1801.03526"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeremyphoward/status/951311463125155841",
    "tw_src_url_id": "951311463125155841",
    "tw_src_auth": "jeremyphoward",
    "tw_text": "Crazy https://arxiv.org/abs/1707.09627  pic.twitter.com/2i8WfzNQsu",
    "date_logged": "Jan 12",
    "url_set": [
      "https://arxiv.org/abs/1707.09627"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/951748908329439234",
    "tw_src_url_id": "951748908329439234",
    "tw_src_auth": "samim",
    "tw_text": "\"Automatic Recognition of Facial Displays of Unfelt Emotions\": https://arxiv.org/abs/1707.04061v2 … pic.twitter.com/MRCIzMuGl8",
    "date_logged": "Jan 12",
    "url_set": [
      "https://arxiv.org/abs/1707.04061v2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SussilloDavid/status/951865882677977088",
    "tw_src_url_id": "951865882677977088",
    "tw_src_auth": "SussilloDavid",
    "tw_text": "To peddle my own work, and also because it's dirt simple, check out  https://www.mitpressjournals.org/doi/abs/10.1162/NECO_a_00409 ….  We  figured out how *simple* RNNs work using nothing more than first semester NLDS (and optimization!).",
    "date_logged": "Jan 12",
    "url_set": [
      "https://www.mitpressjournals.org/doi/abs/10.1162/NECO_a_00409"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/RichardSocher/status/943974658767859713",
    "tw_src_url_id": "943974658767859713",
    "tw_src_auth": "RichardSocher",
    "tw_text": "A reinforcement learning agent that learns to program new neural network architectures.\nSame/better results as LSTMs but with funky nonlinearities (sine, SeLus, etc) and new connections that result in different activation patterns\nhttps://einstein.ai/research/domain-specific-language-for-automated-rnn-architecture-search …\nhttps://arxiv.org/abs/1712.07316  pic.twitter.com/ex7jZNIWbX",
    "date_logged": "Jan 14",
    "url_set": [
      "https://einstein.ai/research/domain-specific-language-for-automated-rnn-architecture-search",
      "https://arxiv.org/abs/1712.07316"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/A_Aspuru_Guzik/status/952561702272462848",
    "tw_src_url_id": "952561702272462848",
    "tw_src_auth": "A_Aspuru_Guzik",
    "tw_text": "Our #chemical #autoencoder #compchem paper is online in @ACSCentSci Check out #generativemodels for #inversedesign http://pubs.acs.org/doi/full/10.1021/acscentsci.7b00572 …",
    "date_logged": "Jan 14",
    "url_set": [
      "http://pubs.acs.org/doi/full/10.1021/acscentsci.7b00572"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Reza_Zadeh/status/952081718365773824",
    "tw_src_url_id": "952081718365773824",
    "tw_src_auth": "Reza_Zadeh",
    "tw_text": "Learning to find misused variables in programs via deep learning. Requires building representations of program semantics & learning the semantic role of a variable: “is it a counter?”, “is it a filename?”\n\nLearning to Represent Programs with Graphs: https://arxiv.org/abs/1711.00740  pic.twitter.com/gB0zPezDQw",
    "date_logged": "Jan 14",
    "url_set": [
      "https://arxiv.org/abs/1711.00740"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dustinvtran/status/952798779576541184",
    "tw_src_url_id": "952798779576541184",
    "tw_src_auth": "dustinvtran",
    "tw_text": "\"Theoretical Impediments to Machine Learning With Seven Sparks from the Causal Revolution\" by Judea Pearl https://arxiv.org/abs/1801.04016 ",
    "date_logged": "Jan 15",
    "url_set": [
      "https://arxiv.org/abs/1801.04016"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NAACLHLT/status/952713880857276416",
    "tw_src_url_id": "952713880857276416",
    "tw_src_auth": "NAACLHLT",
    "tw_text": "Test-of-Time Paper Nominations, or, Classic Computational Linguistics Papers!\n\nhttps://naacl2018.wordpress.com/2018/01/14/test-of-time-paper-nominations-or-classic-computational-linguistics-papers/ …",
    "date_logged": "Jan 15",
    "url_set": [
      "https://naacl2018.wordpress.com/2018/01/14/test-of-time-paper-nominations-or-classic-computational-linguistics-papers/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/naivelocus/status/952970860901617667",
    "tw_src_url_id": "952970860901617667",
    "tw_src_auth": "naivelocus",
    "tw_text": "Link Prediction through Deep Learning [NEW RESULTS] http://biorxiv.org/cgi/content/short/247577v1?rss=1 …",
    "date_logged": "Jan 15",
    "url_set": [
      "http://biorxiv.org/cgi/content/short/247577v1?rss=1"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/peterxichen/status/952831284497211392",
    "tw_src_url_id": "952831284497211392",
    "tw_src_auth": "peterxichen",
    "tw_text": "Interesting paper from DeepMind: near SOTA density modeling performance on MNIST with only **single pass** through training data and online gradient descent https://arxiv.org/abs/1712.01897 ",
    "date_logged": "Jan 15",
    "url_set": [
      "https://arxiv.org/abs/1712.01897"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BigDataMetrics/status/953012124002889728",
    "tw_src_url_id": "953012124002889728",
    "tw_src_auth": "BigDataMetrics",
    "tw_text": "\"Deep Learning for Sampling from Arbitrary Probability Distributions. (arXiv:1801.04211v1 [cs.LG])\"  http://arxiv.org/abs/1801.04211  #autoencoder #feedly",
    "date_logged": "Jan 15",
    "url_set": [
      "http://arxiv.org/abs/1801.04211"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/953089010519375872",
    "tw_src_url_id": "953089010519375872",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "“SuperNeurons: Dynamic GPU Memory Management for Training Deep Neural Networks,” Wang et al.: https://arxiv.org/abs/1801.04380 \n\n“Particularly, SuperNeurons can train ResNet2500 that has 104 basic network layers on a 12GB K40c.”",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1801.04380"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/francoisfleuret/status/953026946291650560",
    "tw_src_url_id": "953026946291650560",
    "tw_src_auth": "francoisfleuret",
    "tw_text": "Very nice paper. https://arxiv.org/abs/1801.04062 \n\nThe KL divergence can be expressed as the sup over functions of the difference of two expectations, hence you can get a nice bound on mutual information by using \"backprop sup\" à la Wasserstein GAN. Quite cool!",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1801.04062"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/953106011312852992",
    "tw_src_url_id": "953106011312852992",
    "tw_src_auth": "kchonyc",
    "tw_text": "interesting observation by Jason Jo and Yoshua Bengio: https://arxiv.org/abs/1711.11561  https://fb.me/1QjLyTPi8 ",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1711.11561",
      "https://fb.me/1QjLyTPi8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hillbig/status/953169767325560833",
    "tw_src_url_id": "953169767325560833",
    "tw_src_auth": "hillbig",
    "tw_text": "NN‘s final fully connected layer is redundant.  Even when it is replaced with the fixed layer and one trainable scaling parameter, the accuracy is unchanged. We can use a Hadamard matrix as a fixed matrix to improve speed and space. https://arxiv.org/abs/1801.04540 ",
    "date_logged": "Jan 16",
    "url_set": [
      "https://arxiv.org/abs/1801.04540"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/953543590927634433",
    "tw_src_url_id": "953543590927634433",
    "tw_src_auth": "weballergy",
    "tw_text": "'Time Series Segmentation through Automatic Feature Learning' https://arxiv.org/abs/1801.05394  : Using #DeepLearning to detect abrupt changes in trends in time series data. #MachineLearning  #AI pic.twitter.com/PUxzJpBlhQ",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1801.05394"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/953560317044310016",
    "tw_src_url_id": "953560317044310016",
    "tw_src_auth": "hardmaru",
    "tw_text": "Generalizing Hamiltonian Monte Carlo with Neural Networks. Cool work from my colleagues @GoogleBrain where they train MCMC kernels parameterized by neural nets. Should improve protein folding and physics simulations.\npaper: https://arxiv.org/abs/1711.09268 \ncode: https://github.com/brain-research/l2hmc …",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1711.09268",
      "https://github.com/brain-research/l2hmc"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/adamhrv/status/953628319467102209",
    "tw_src_url_id": "953628319467102209",
    "tw_src_auth": "adamhrv",
    "tw_text": "DeblurGAN: Adversarial image deblurring to enhance resolution for improved object detection \ncode: https://github.com/KupynOrest/DeblurGAN …\npaper: https://arxiv.org/pdf/1711.07064.pdf … pic.twitter.com/o4yNAJll26",
    "date_logged": "Jan 17",
    "url_set": [
      "https://github.com/KupynOrest/DeblurGAN",
      "https://arxiv.org/pdf/1711.07064.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/harvey_slash/status/953131292912123904",
    "tw_src_url_id": "953131292912123904",
    "tw_src_auth": "harvey_slash",
    "tw_text": "currently running a #DeepLearning experiment on a very cool paper from NIPS 2017 \nThe  image of the dog is 'hidden' in the image of the shoe using a Neural Net , and can be found by a revealing Net\nMind blowing\nGitHub: https://github.com/harveyslash/Deep-Steganography … (WIP) \nPaper: http://www.esprockets.com/papers/nips2017.pdf … pic.twitter.com/NnwM7FTOON",
    "date_logged": "Jan 17",
    "url_set": [
      "https://github.com/harveyslash/Deep-Steganography",
      "http://www.esprockets.com/papers/nips2017.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/953500117851500544",
    "tw_src_url_id": "953500117851500544",
    "tw_src_auth": "goodfellow_ian",
    "tw_text": "Convnets on GPU predate CUDA: https://hal.inria.fr/inria-00112631/document …",
    "date_logged": "Jan 17",
    "url_set": [
      "https://hal.inria.fr/inria-00112631/document"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jmtomczak/status/953750827210076160",
    "tw_src_url_id": "953750827210076160",
    "tw_src_auth": "jmtomczak",
    "tw_text": "\"An Information-Theoretic Analysis of Deep Latent-Variable Models\" (https://arxiv.org/abs/1711.00464 ) by A.Alemi, @poolio, I.Fischer, J.Dillon, R.Saurous & K.Murphy  is my favorite paper from the last year. A great insight into representation learning by analysing the mutual information. pic.twitter.com/zDVTVu6tYn",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1711.00464"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ethancaballero/status/953780840541995008",
    "tw_src_url_id": "953780840541995008",
    "tw_src_auth": "ethancaballero",
    "tw_text": "Improving GANs Using Optimal Transport\nhttps://openreview.net/forum?id=rkQkBnJAb …",
    "date_logged": "Jan 17",
    "url_set": [
      "https://openreview.net/forum?id=rkQkBnJAb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pfau/status/953775970242187264",
    "tw_src_url_id": "953775970242187264",
    "tw_src_auth": "pfau",
    "tw_text": "I still have this on my to-read list: http://papers.nips.cc/paper/4927-sinkhorn-distances-lightspeed-computation-of-optimal-transport …",
    "date_logged": "Jan 17",
    "url_set": [
      "http://papers.nips.cc/paper/4927-sinkhorn-distances-lightspeed-computation-of-optimal-transport"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/peterxichen/status/952831284497211392",
    "tw_src_url_id": "952831284497211392",
    "tw_src_auth": "peterxichen",
    "tw_text": "Interesting paper from DeepMind: near SOTA density modeling performance on MNIST with only **single pass** through training data and online gradient descent https://arxiv.org/abs/1712.01897 ",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1712.01897"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/summerfieldlab/status/952837912084742145",
    "tw_src_url_id": "952837912084742145",
    "tw_src_auth": "summerfieldlab",
    "tw_text": "why do humans succeed when performing multiple successive tasks, but machine learning systems fail? check out our new preprint \"Focused learning promotes continual task performance in humans\" https://www.biorxiv.org/content/early/2018/01/12/247460 … by @timoflesch",
    "date_logged": "Jan 17",
    "url_set": [
      "https://www.biorxiv.org/content/early/2018/01/12/247460"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/whi_rl/status/952871176916881409",
    "tw_src_url_id": "952871176916881409",
    "tw_src_auth": "whi_rl",
    "tw_text": "Selected as Outstanding Student Paper at AAAI-18: “Counterfactual Multi-Agent Policy Gradients”\n\nCongratulations to all authors - Jakob Foerster, Gregory Farquhar, Triantafyllos Afouras, Nantas Nardelli and Shimon Whiteson. https://twitter.com/whi_rl/status/933647954711404544 …",
    "date_logged": "Jan 17",
    "url_set": [
      "https://twitter.com/whi_rl/status/933647954711404544"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/iyildirim_/status/952733413739581444",
    "tw_src_url_id": "952733413739581444",
    "tw_src_auth": "iyildirim_",
    "tw_text": "If you're, like me, tired of the loud tweeting race around \"critical appraisal of DL\", here is a sane and concrete discussion of various causal inference tasks beyond the reach of current model-free learning algorithms. By the very Judea Pearl. https://arxiv.org/pdf/1801.04016.pdf …",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/pdf/1801.04016.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/unsorsodicorda/status/951835943534825472",
    "tw_src_url_id": "951835943534825472",
    "tw_src_auth": "unsorsodicorda",
    "tw_text": "Nice GAN review by @ToniCreswell! @goodfellow_ian have you seen this? Also published in  https://buff.ly/2ASLpgo  https://twitter.com/ToniCreswell/status/951724272275329024 …",
    "date_logged": "Jan 17",
    "url_set": [
      "https://buff.ly/2ASLpgo",
      "https://twitter.com/ToniCreswell/status/951724272275329024"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_erincon/status/953407147001466880",
    "tw_src_url_id": "953407147001466880",
    "tw_src_auth": "_erincon",
    "tw_text": "\"Measuring the tendency of CNNs to Learn Surface Statistical Regularities\"  https://arxiv.org/pdf/1711.11561.pdf …",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/pdf/1711.11561.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/unsorsodicorda/status/953747235858190336",
    "tw_src_url_id": "953747235858190336",
    "tw_src_auth": "unsorsodicorda",
    "tw_text": "This has been a favorite of mine lately https://arxiv.org/abs/1712.04741  I just finished reading this other one, which is much simpler math-wise, but shows interesting results  https://arxiv.org/abs/1801.04540 ",
    "date_logged": "Jan 17",
    "url_set": [
      "https://arxiv.org/abs/1712.04741",
      "https://arxiv.org/abs/1801.04540"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/951627936150556672",
    "tw_src_url_id": "951627936150556672",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Inference Suboptimality in Variational Autoencoders. (arXiv:1801.03558v1 [cs.LG]) http://ift.tt/2FvGcP9 ",
    "date_logged": "Jan 17",
    "url_set": [
      "http://ift.tt/2FvGcP9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bgoncalves/status/953824281510793216",
    "tw_src_url_id": "953824281510793216",
    "tw_src_auth": "bgoncalves",
    "tw_text": "[1801.05407] Deep Canonically Correlated LSTMs http://bit.ly/2DdKqJn ",
    "date_logged": "Jan 17",
    "url_set": [
      "http://bit.ly/2DdKqJn"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JamieMurdoch2/status/953823357094412288",
    "tw_src_url_id": "953823357094412288",
    "tw_src_auth": "JamieMurdoch2",
    "tw_text": "Standard LSTM interpretation methods qualitatively fail when dealing with compositionality (i.e. when LSTMs beat bag of words). Our new method, contextual decomposition, fixes it. Joint work with @GoogleBrain and @berkeley_ai https://arxiv.org/abs/1801.05453 ",
    "date_logged": "Jan 18",
    "url_set": [
      "https://arxiv.org/abs/1801.05453"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/954044375230795776",
    "tw_src_url_id": "954044375230795776",
    "tw_src_auth": "alxndrkalinin",
    "tw_text": "Follow up paper on winning solution for #Kaggle Carvana Image Masking Challenge:\nTernausNet: U-Net with VGG11 Encoder Pre-Trained on ImageNet for Image Segmentation https://arxiv.org/abs/1801.05746 , with #Pytorch code: https://github.com/ternaus/TernausNet … by @viglovikov and Alexey Shvets, @odsai_en pic.twitter.com/VsaezDrlz7",
    "date_logged": "Jan 18",
    "url_set": [
      "https://arxiv.org/abs/1801.05746",
      "https://github.com/ternaus/TernausNet"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/954273650315812864",
    "tw_src_url_id": "954273650315812864",
    "tw_src_auth": "weballergy",
    "tw_text": "'Sparsely Connected Convolutional Networks' https://arxiv.org/abs/1801.05895  : Introducing SparseNets, a child of DenseNets and ResNets. The authors claim that the method can outperform these with fewer parameters. #DeepLearning #MachineLearning #ComputerVision #AI pic.twitter.com/aAyHy1kMoH",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.05895"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jeremyphoward/status/954165638989152256",
    "tw_src_url_id": "954165638989152256",
    "tw_src_auth": "jeremyphoward",
    "tw_text": "Thanks to @seb_ruder for writing up my NLP classification ideas & experiments (during his vacation!) we can now present: 'Fine-tuned Language Models for Text Classification'\nSoTA on every dataset we've tried, some improving by >20%\nhttps://arxiv.org/abs/1801.06146 ",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.06146"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xbresson/status/954267103908937728",
    "tw_src_url_id": "954267103908937728",
    "tw_src_auth": "xbresson",
    "tw_text": "Video of our tutorial “Geometric #DeepLearning on Graphs and Manifolds” is available on #NIPS2017 website: https://nips.cc/Conferences/2017/Schedule?showEvent=8735 …. \nSlides are here: http://geometricdeeplearning.com/slides/NIPS-GDL.pdf ….",
    "date_logged": "Jan 19",
    "url_set": [
      "https://nips.cc/Conferences/2017/Schedule?showEvent=8735",
      "http://geometricdeeplearning.com/slides/NIPS-GDL.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/evolvingstuff/status/954203397162348546",
    "tw_src_url_id": "954203397162348546",
    "tw_src_auth": "evolvingstuff",
    "tw_text": "Intriguing results, and this is a real gem of an idea:\n\"the hidden activation at every step is an estimation of\nthe final activation\"\n(although there are exceptions to this...)\n\nOvercoming the vanishing gradient problem in plain recurrent networks\nhttps://arxiv.org/abs/1801.06105 ",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.06105"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/EmmanuelAmeisen/status/954384341190062086",
    "tw_src_url_id": "954384341190062086",
    "tw_src_auth": "EmmanuelAmeisen",
    "tw_text": "A new #ML approach by @jeremyphoward and @seb_ruder, taking transfer learning for #NLP to the next level. Pre-train a general RNN language model on a corpus, fine tune on specific tasks, achieve state of the art results! https://arxiv.org/abs/1801.06146 ",
    "date_logged": "Jan 19",
    "url_set": [
      "https://arxiv.org/abs/1801.06146"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/timnitGebru/status/954905301408415746",
    "tw_src_url_id": "954905301408415746",
    "tw_src_auth": "timnitGebru",
    "tw_text": "OK Reading it now :) Also just found this paper under review at ICLR: https://openreview.net/pdf?id=ByuP8yZRb …. Haven't read this one yet.",
    "date_logged": "Jan 20",
    "url_set": [
      "https://openreview.net/pdf?id=ByuP8yZRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ankurhandos/status/955424263288360961",
    "tw_src_url_id": "955424263288360961",
    "tw_src_auth": "ankurhandos",
    "tw_text": "https://arxiv.org/pdf/1801.06397.pdf … What Makes Good Synthetic Training Data for Learning Disparity and Optical Flow Estimation? pic.twitter.com/tfZ1ppE1pW",
    "date_logged": "Jan 22",
    "url_set": [
      "https://arxiv.org/pdf/1801.06397.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/trustswz/status/955465615858335745",
    "tw_src_url_id": "955465615858335745",
    "tw_src_auth": "trustswz",
    "tw_text": "Learning without Forgetting: Train neural network for new tasks while making sure it does not forget the old ones. The difference between this and joint training is that you don't need images for the old tasks. Thus faster training time. https://arxiv.org/pdf/1606.09282.pdf … pic.twitter.com/gQWOZ4gKTT",
    "date_logged": "Jan 22",
    "url_set": [
      "https://arxiv.org/pdf/1606.09282.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/gabrielpeyre/status/955720641461784579",
    "tw_src_url_id": "955720641461784579",
    "tw_src_auth": "gabrielpeyre",
    "tw_text": "Sheep Wasserstein gradient flows: the perfect illustration of the crowd motion with congestion model of Maury/Roudneff-Chupin/Santambrogio:  https://www.youtube.com/watch?v=tDQw21ntR64 … \nNice review paper of Filippo http://cvgmt.sns.it/paper/3728/  Thanks to Espen Bernton for pointing the sheep-ot connexion! pic.twitter.com/W2DARuLuM4",
    "date_logged": "Jan 23",
    "url_set": [
      "https://www.youtube.com/watch?v=tDQw21ntR64",
      "http://cvgmt.sns.it/paper/3728/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/weballergy/status/955729407045488640",
    "tw_src_url_id": "955729407045488640",
    "tw_src_auth": "weballergy",
    "tw_text": "\"A Deep Reinforcement Learning Chatbot (Short Version)\": Introducing MILABOT, a chatbot developed for the Amazon Alexa Prize competition. https://arxiv.org/abs/1801.06700  #DeepLearning #NLP #AI #MachineLearning pic.twitter.com/0Rjx8VFgRj",
    "date_logged": "Jan 23",
    "url_set": [
      "https://arxiv.org/abs/1801.06700"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Maciej_Kula/status/955841200573075457",
    "tw_src_url_id": "955841200573075457",
    "tw_src_auth": "Maciej_Kula",
    "tw_text": "This is the paper: https://arxiv.org/abs/1706.03993 . I've done some experiments but haven't found them to be a clear winner (on recommendation tasks: https://github.com/maciejkula/spotlight/tree/master/examples/bloom_embeddings …).",
    "date_logged": "Jan 23",
    "url_set": [
      "https://arxiv.org/abs/1706.03993",
      "https://github.com/maciejkula/spotlight/tree/master/examples/bloom_embeddings"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xor/status/955864577090244608",
    "tw_src_url_id": "955864577090244608",
    "tw_src_auth": "xor",
    "tw_text": "Adversarial examples against machine learning systems are such an incredible exploit, because they weaponize the gap in our understanding of those systems. This new one targets speech-to-text extremely effectively https://arxiv.org/abs/1801.01944  pic.twitter.com/5IWjKzj7js",
    "date_logged": "Jan 23",
    "url_set": [
      "https://arxiv.org/abs/1801.01944"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/honnibal/status/955889497077624833",
    "tw_src_url_id": "955889497077624833",
    "tw_src_auth": "honnibal",
    "tw_text": "https://www.semanticscholar.org/paper/Hash-Kernels-for-Structured-Data-Shi-Petterson/43afc11883fb147ac37b4dc40bf6e7fa5fccf341 …",
    "date_logged": "Jan 23",
    "url_set": [
      "https://www.semanticscholar.org/paper/Hash-Kernels-for-Structured-Data-Shi-Petterson/43afc11883fb147ac37b4dc40bf6e7fa5fccf341"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ZehanWang/status/956228296034963456",
    "tw_src_url_id": "956228296034963456",
    "tw_src_auth": "ZehanWang",
    "tw_text": "Very proud of the team in launching this! arxiv link for our pruning paper here: https://arxiv.org/abs/1801.05787  https://twitter.com/TwitterEng/status/956225594605289472 …",
    "date_logged": "Jan 24",
    "url_set": [
      "https://arxiv.org/abs/1801.05787",
      "https://twitter.com/TwitterEng/status/956225594605289472"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/955978195601362946",
    "tw_src_url_id": "955978195601362946",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"High Resolution Face Completion with Multiple Controllable Attributes via Fully End-to-End Progressive Generative Adversarial Networks,\" Chen et al.: https://arxiv.org/abs/1801.07632 \n\nsingle feed-forward pass in .007 seconds at 1024*1024 resolution pic.twitter.com/vu8QQOUtXW",
    "date_logged": "Jan 24",
    "url_set": [
      "https://arxiv.org/abs/1801.07632"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/955880792365944832",
    "tw_src_url_id": "955880792365944832",
    "tw_src_auth": "alxndrkalinin",
    "tw_text": "Accelerating deep neural networks with tensor decompositions (with #PyTorch and Tensorly) https://jacobgil.github.io/deeplearning/tensor-decompositions-deep-learning … pic.twitter.com/qslNemoEQv",
    "date_logged": "Jan 24",
    "url_set": [
      "https://jacobgil.github.io/deeplearning/tensor-decompositions-deep-learning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/761359316502872064",
    "tw_src_url_id": "761359316502872064",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "Quantum Algorithms for Compositional Natural Language Processing. (arXiv:1608.01406v1 [cs.CL]) http://ift.tt/2axGRk9  #NLProc",
    "date_logged": "Jan 24",
    "url_set": [
      "http://ift.tt/2axGRk9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mmitchell_ai/status/956235654492377088",
    "tw_src_url_id": "956235654492377088",
    "tw_src_auth": "mmitchell_ai",
    "tw_text": "New paper up on mitigating unwanted biases with adversarial learning, using a projection term. We walk through some fairness notions & show theoretical guarantees. To be presented @ the Artificial Intelligence, Ethics, and Society conference. https://arxiv.org/abs/1801.07593 ",
    "date_logged": "Jan 24",
    "url_set": [
      "https://arxiv.org/abs/1801.07593"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alirahimi0/status/956242762772262912",
    "tw_src_url_id": "956242762772262912",
    "tw_src_auth": "alirahimi0",
    "tw_text": "sasha rakhlin recently gave an amazing talk that pours cold water on the \"we don't know anything about why deep nets generalize\" narrative. the format is \"myth\", followed by \"explanation from 15 years ago\".  http://www.mit.edu/~rakhlin/papers/myths.pdf …",
    "date_logged": "Jan 24",
    "url_set": [
      "http://www.mit.edu/~rakhlin/papers/myths.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/matthen2/status/859573510179401732",
    "tw_src_url_id": "859573510179401732",
    "tw_src_auth": "matthen2",
    "tw_text": "Some of my recent work on Smart Reply for Gmail Inbox- (100x faster than the original LSTM model) https://arxiv.org/abs/1705.00652 ",
    "date_logged": "Jan 25",
    "url_set": [
      "https://arxiv.org/abs/1705.00652"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/davsca1/status/955873631413919744",
    "tw_src_url_id": "955873631413919744",
    "tw_src_auth": "davsca1",
    "tw_text": "I am happy to share paper, dataset, code, video \"Dronet: Learning to Fly by Driving\", where we use Deep Neural Networks to teach drones to navigate autonomously in the streets of a city by imitating cars and bicycles, thus respecting traffic rules! https://youtu.be/ow7aw9H4BcA ",
    "date_logged": "Jan 25",
    "url_set": [
      "https://youtu.be/ow7aw9H4BcA"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dennybritz/status/956471612097916929",
    "tw_src_url_id": "956471612097916929",
    "tw_src_auth": "dennybritz",
    "tw_text": "[1801.07883] Deep Learning for Sentiment Analysis : A Survey http://bit.ly/2GfdDFL \n\nI love survey papers in general, and this looks like a neat survey!",
    "date_logged": "Jan 25",
    "url_set": [
      "http://bit.ly/2GfdDFL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/954227527156772864",
    "tw_src_url_id": "954227527156772864",
    "tw_src_auth": "KeisukeS_",
    "tw_text": "http://www.marekrei.com/blog/paper-summaries/ …",
    "date_logged": "Jan 25",
    "url_set": [
      "http://www.marekrei.com/blog/paper-summaries/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/936072358636371968",
    "tw_src_url_id": "936072358636371968",
    "tw_src_auth": "KeisukeS_",
    "tw_text": "Sheng (@sheng_clsp, @jhuclsp) presented a model for end to end cross lingual information retrieval! Check out the paper http://aclweb.org/anthology/I17-1084 … #ijcnlp2017taipei @IJCNLP2017 pic.twitter.com/hH9Lk3nsHa",
    "date_logged": "Jan 25",
    "url_set": [
      "http://aclweb.org/anthology/I17-1084"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/925211010167910401",
    "tw_src_url_id": "925211010167910401",
    "tw_src_auth": "KeisukeS_",
    "tw_text": "Graph Attention Networks https://goo.gl/evbzZU ",
    "date_logged": "Jan 25",
    "url_set": [
      "https://goo.gl/evbzZU"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KeisukeS_/status/912149090288521216",
    "tw_src_url_id": "912149090288521216",
    "tw_src_auth": "KeisukeS_",
    "tw_text": "\"Neural Machine Translation. (arXiv:1709.07809v1 [cs.CL])\" http://arxiv.org/abs/1709.07809 ",
    "date_logged": "Jan 25",
    "url_set": [
      "http://arxiv.org/abs/1709.07809"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/871525274533408769",
    "tw_src_url_id": "871525274533408769",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "Ordinal Common-sense Inference. (arXiv:1611.00601v3 [cs.CL] UPDATED) http://ift.tt/2fx4BdV  #NLProc",
    "date_logged": "Jan 25",
    "url_set": [
      "http://ift.tt/2fx4BdV"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/davsca1/status/955888688357142529",
    "tw_src_url_id": "955888688357142529",
    "tw_src_auth": "davsca1",
    "tw_text": "I am happy to share paper, dataset, code, video \"Dronet: Learning to Fly by Driving\", where we use Deep Neural Networks to teach drones to navigate autonomously in the streets of a city by imitating cars and bicycles, thus respecting traffic rules! http://rpg.ifi.uzh.ch/dronet.html  pic.twitter.com/wrB6aFZVrv",
    "date_logged": "Jan 25",
    "url_set": [
      "http://rpg.ifi.uzh.ch/dronet.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/956340722277502981",
    "tw_src_url_id": "956340722277502981",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "http://ift.tt/2DALQ5b  HappyDB: A Corpus of 100,000 Crowdsourced Happy Moments. (arXiv:1801.07746v1 [http://cs.CL ]) #NLProc",
    "date_logged": "Jan 25",
    "url_set": [
      "http://ift.tt/2DALQ5b",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/theAlexLavin/status/956602814020534272",
    "tw_src_url_id": "956602814020534272",
    "tw_src_auth": "theAlexLavin",
    "tw_text": "@vicariousai's Gaussian process guru Miguel presenting @berkeley_ai \"Towards artificial general intelligence: Brain-inspired CAPTCHA breaking and Atari playing\": http://redwood.berkeley.edu/seminar-info.php?id=369 … pic.twitter.com/KDUikJ9aPq",
    "date_logged": "Jan 25",
    "url_set": [
      "http://redwood.berkeley.edu/seminar-info.php?id=369"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/AndrewLBeam/status/956604245922467841",
    "tw_src_url_id": "956604245922467841",
    "tw_src_auth": "AndrewLBeam",
    "tw_text": "Google and friends use 2 healthcare systems worth of EHR data to predict in-hospital mortality, 30-day readmission, pro-longed length of stay, and discharge diagnosis with high accuracy: https://arxiv.org/abs/1801.07860 ",
    "date_logged": "Jan 25",
    "url_set": [
      "https://arxiv.org/abs/1801.07860"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/daniel_bilar/status/956697884984045571",
    "tw_src_url_id": "956697884984045571",
    "tw_src_auth": "daniel_bilar",
    "tw_text": "Three takes on ML:\n\nOptics decomposition model as intuition blueprint for high schoolers by @alirahimi0  http://www.argmin.net/2018/01/25/optics/ …\n\n\"ML for artists\" (entire series worthwhile) by @genekogan  https://ml4a.github.io/ml4a/how_neural_networks_are_trained/ …\n\nDL generalization myths (Rakhlin, MIT) \nhttp://www.mit.edu/~rakhlin/papers/myths.pdf … pic.twitter.com/tE6Q2pvRTr",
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
    "tw_src_auth": "ABelopolsky",
    "tw_text": "Check out our new paper on rapid updating locations held in working memory during saccades. Updating is much faster than previously thought, revealed by saccadic curvature.Thanks ORA grant #NWO_SSH\nhttps://www.nature.com/articles/s41598-017-18779-9 … Rapid updating of spatial working memory across saccades",
    "date_logged": "Jan 26",
    "url_set": [
      "https://www.nature.com/articles/s41598-017-18779-9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/uranus_2/status/946628744193523712",
    "tw_src_url_id": "946628744193523712",
    "tw_src_auth": "uranus_2",
    "tw_text": "Dynamic gaze-position prediction of saccadic eye movements using a Taylor series\nhttp://jov.arvojournals.org/article.aspx?articleid=2665187 …",
    "date_logged": "Jan 26",
    "url_set": [
      "http://jov.arvojournals.org/article.aspx?articleid=2665187"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ARVOJOV/status/953375005433311238",
    "tw_src_url_id": "953375005433311238",
    "tw_src_auth": "ARVOJOV",
    "tw_text": "A blast from the past! The most read article for the month of December is Bottom-up and top-down attention are independent which was published in July 2013 from Brain and Cognition, University of Amsterdam,    @UvA_Amsterdam \nhttp://bit.ly/2D9JjL2 ",
    "date_logged": "Jan 26",
    "url_set": [
      "http://bit.ly/2D9JjL2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ARVOJOV/status/953373058902974466",
    "tw_src_url_id": "953373058902974466",
    "tw_src_auth": "ARVOJOV",
    "tw_text": "Visual search in barn owls: Task difficulty and saccadic behavior http://bit.ly/2DnAEYs   Institute of Biology II, RWTH Aachen University pic.twitter.com/3TtblIh4QD",
    "date_logged": "Jan 26",
    "url_set": [
      "http://bit.ly/2DnAEYs"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/doellerlab/status/948153469663350784",
    "tw_src_url_id": "948153469663350784",
    "tw_src_auth": "doellerlab",
    "tw_text": "Decoding trans-saccadic #memory  http://www.jneurosci.org/content/early/2017/12/20/JNEUROSCI.0854-17.2017 …",
    "date_logged": "Jan 26",
    "url_set": [
      "http://www.jneurosci.org/content/early/2017/12/20/JNEUROSCI.0854-17.2017"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/956826992560676868",
    "tw_src_url_id": "956826992560676868",
    "tw_src_auth": "hardmaru",
    "tw_text": "Deep Interactive Evolution. They combine GANs with an interactive evolutionary computation interface that can breed \"better\" latent vectors for the generator based on human preferences at each iteration. https://arxiv.org/abs/1801.08230  pic.twitter.com/8mRMEpFYsR",
    "date_logged": "Jan 26",
    "url_set": [
      "https://arxiv.org/abs/1801.08230"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/samim/status/956985891540688899",
    "tw_src_url_id": "956985891540688899",
    "tw_src_auth": "samim",
    "tw_text": "\"Augmenting Human Intellect: A Conceptual Framework\" - Douglas Engelbart (1962): http://www.dougengelbart.org/pubs/augment-3906.html … pic.twitter.com/WWwxP37La5",
    "date_logged": "Jan 26",
    "url_set": [
      "http://www.dougengelbart.org/pubs/augment-3906.html"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/culurciello/status/957060032578891776",
    "tw_src_url_id": "957060032578891776",
    "tw_src_auth": "culurciello",
    "tw_text": "https://arxiv.org/abs/1801.07365 ",
    "date_logged": "Jan 26",
    "url_set": [
      "https://arxiv.org/abs/1801.07365"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kdexd/status/957118418397704192",
    "tw_src_url_id": "957118418397704192",
    "tw_src_auth": "kdexd",
    "tw_text": "I read a similar titled paper from ICLR 2017, they have cited it too: \n\"Pruning Filters for Efficient ConvNets\"\nhttps://openreview.net/forum?id=rJqFGTslg …",
    "date_logged": "Jan 26",
    "url_set": [
      "https://openreview.net/forum?id=rJqFGTslg"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pfau/status/949738238306025472",
    "tw_src_url_id": "949738238306025472",
    "tw_src_auth": "pfau",
    "tw_text": "One of my all-time favorite NIPS papers (from 2004!): http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.88.3781&rep=rep1&type=pdf …",
    "date_logged": "Jan 27",
    "url_set": [
      "http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.88.3781&rep=rep1&type=pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/timshi_ai/status/957332017401614336",
    "tw_src_url_id": "957332017401614336",
    "tw_src_auth": "timshi_ai",
    "tw_text": "Deep Learning for Recommender Systems #algorithms #deeplearning \ntl;dr - DL doesn't help in a classic recsys setup, but can provide big gains with side information.\nhttps://www.slideshare.net/moustaki/deep-learning-for-recommender-systems-86752234 … via",
    "date_logged": "Jan 27",
    "url_set": [
      "https://www.slideshare.net/moustaki/deep-learning-for-recommender-systems-86752234"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/teoliphant/status/957137048862945281",
    "tw_src_url_id": "957137048862945281",
    "tw_src_auth": "teoliphant",
    "tw_text": "Here is the paper I tweeted about earlier about non-convex methods for optimization.  The cross-post from LinkedIn didn't seem to work: https://arxiv.org/pdf/1712.07897.pdf …",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/pdf/1712.07897.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SymbolicSound/status/957283756221616128",
    "tw_src_url_id": "957283756221616128",
    "tw_src_auth": "SymbolicSound",
    "tw_text": "Black-box adversarial attacks on speech command devices: genetic algorithm is used to design noise that, when added to least significant bits of the audio, can cause it to be misclassified by the speech recognition model without changing human perception. https://arxiv.org/pdf/1801.00554.pdf …",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/pdf/1801.00554.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/deeplearning4j/status/942125972526116864",
    "tw_src_url_id": "942125972526116864",
    "tw_src_auth": "deeplearning4j",
    "tw_text": "Mathematics of Deep Learning https://arxiv.org/abs/1712.04741#deeplearning …",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/abs/1712.04741#deeplearning"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/risi1979/status/955727283704270848",
    "tw_src_url_id": "955727283704270848",
    "tw_src_auth": "risi1979",
    "tw_text": "New paper on Evolving Scalable Neural Turing Machines. Trains on small bit vector sizes (9-bits) for a copy task and scales to 1000-bits without further training. PDF: http://sebastianrisi.com/wp-content/uploads/merrild_evoapps18.pdf … pic.twitter.com/NE5RHMTG4T",
    "date_logged": "Jan 27",
    "url_set": [
      "http://sebastianrisi.com/wp-content/uploads/merrild_evoapps18.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alexip/status/957360823718088704",
    "tw_src_url_id": "957360823718088704",
    "tw_src_auth": "alexip",
    "tw_text": "Interesting approach based on Character-level models. (Char2Vec)\nLSTM Networks for Sentiment Analysis on Tweets\nhttps://buff.ly/2ngwg3J  pic.twitter.com/rZe0PGT6xb",
    "date_logged": "Jan 27",
    "url_set": [
      "https://buff.ly/2ngwg3J"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Licheng_Yu/status/956991416122728451",
    "tw_src_url_id": "956991416122728451",
    "tw_src_auth": "Licheng_Yu",
    "tw_text": "Our new work \"MAttNet: Modular Attention Network for Referring Expression Comprehension\" by @mohitban47 @unccs @AdobeResearch \nPaper: https://arxiv.org/pdf/1801.08186.pdf …\nDemo: http://gpuvision.cs.unc.edu/refer/comprehension … pic.twitter.com/HA0q5Kph7n",
    "date_logged": "Jan 27",
    "url_set": [
      "https://arxiv.org/pdf/1801.08186.pdf",
      "http://gpuvision.cs.unc.edu/refer/comprehension"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/bobpoekert/status/957780808034496512",
    "tw_src_url_id": "957780808034496512",
    "tw_src_auth": "bobpoekert",
    "tw_text": "using multi-armed bandit strategies to pick training samples (tasks) from some set of samples (curriculum) that you're trying to train the net on. eg: net estimates p(click | user n ad) and can generate training data by showing ads http://proceedings.mlr.press/v70/graves17a/graves17a.pdf …",
    "date_logged": "Jan 28",
    "url_set": [
      "http://proceedings.mlr.press/v70/graves17a/graves17a.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/957899626958344192",
    "tw_src_url_id": "957899626958344192",
    "tw_src_auth": "hardmaru",
    "tw_text": "Inferring Semantic Layout for Hierarchical Text-to-Image Synthesis. Instead of learning a direct mapping from text to image, the model first learns to generate a semantic bounding-box layout from text, and then synthesize images conditioned on the layout. https://arxiv.org/abs/1801.05091  pic.twitter.com/HqbMCIbBWC",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.05091"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/davegershgorn/status/958062743004811264",
    "tw_src_url_id": "958062743004811264",
    "tw_src_auth": "davegershgorn",
    "tw_text": "A process to scrub adversarial attacks off images before they hit white-box algorithms, pretty interesting\n\nhttps://arxiv.org/abs/1801.08926v1.pdf …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08926v1.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/egrefen/status/958106007254822912",
    "tw_src_url_id": "958106007254822912",
    "tw_src_auth": "egrefen",
    "tw_text": "Delighted that our paper on neural nets and logic was accepted to ICLR'18.\nhttps://openreview.net/pdf?id=SkZxCk-0Z …\nSummary: on highly and heterogeneously structured tasks (detecting logical entailment), models are ranked: semantically-aware > syntactically-aware > LSTM > ConvNet.",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/pdf?id=SkZxCk-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/m__dehghani/status/958094569748525056",
    "tw_src_url_id": "958094569748525056",
    "tw_src_auth": "m__dehghani",
    "tw_text": "Our paper, \"Fidelity-Weighted Learning\" w/ @mehrjouarash, @jkamps, @sgouws, @bschoelkopf has been accepted at #ICLR2018. \\o/\nhttps://openreview.net/forum?id=B1X0mzZCW …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=B1X0mzZCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sidfix/status/958101136673857541",
    "tw_src_url_id": "958101136673857541",
    "tw_src_auth": "sidfix",
    "tw_text": "Coming out of twitter hibernation to say our paper \"Memory-based Parameter Adaptation\" (https://openreview.net/forum?id=rkfOvGbCW …) has been accepted to #ICLR2018. Work with @OriolVinyalsML @demishassabis and others at @DeepMindAI that I can't seem to find on Twitter.",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=rkfOvGbCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Skiminok/status/958115117228466176",
    "tw_src_url_id": "958115117228466176",
    "tw_src_auth": "Skiminok",
    "tw_text": "\"Neural-Guided Deductive Search for Real-Time Program Synthesis from Examples\" will appear at #ICLR2018: https://openreview.net/pdf?id=rywDjg-RW …\n\nResult: symbolic program synthesis guided by NN branching decisions is faster, more accurate & generalizable than pure-symbolic or pure-neural methods",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/pdf?id=rywDjg-RW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chriskanan/status/958106488979034112",
    "tw_src_url_id": "958106488979034112",
    "tw_src_auth": "chriskanan",
    "tw_text": "#ICLR2018 My student Ron Kemker and I were just notified that our FearNet paper on a brain-inspired model for incremental learning was accepted to ICLR-2018!  https://arxiv.org/abs/1711.10563 ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1711.10563"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dchaplot/status/958111238189469696",
    "tw_src_url_id": "958111238189469696",
    "tw_src_auth": "dchaplot",
    "tw_text": "Paper on Active Neural Localization accepted at ICLR 2018!  'Active Neural Localizer' is a fully differentiable neural network that learns to localize accurately and efficiently using deep reinforcement learning.\nPDF: https://arxiv.org/abs/1801.08214 \n(with Emilio, @rsalakhu) pic.twitter.com/YDy7DfKnPC",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08214"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kastnerkyle/status/958009433191256065",
    "tw_src_url_id": "958009433191256065",
    "tw_src_auth": "kastnerkyle",
    "tw_text": "I like deep clustering an unreasonable amount , it's a really nice idea https://www.youtube.com/watch?v=13NVgk3N6Uo#t=27m17s …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://www.youtube.com/watch?v=13NVgk3N6Uo#t=27m17s"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/LudovicDenoyer/status/958093507666894848",
    "tw_src_url_id": "958093507666894848",
    "tw_src_auth": "LudovicDenoyer",
    "tw_text": "Three papers accepted at ICLR 2018. Congrats to @chenMkl and @GuillaumeLample for their amazing work:\n* Unsupervised Machine Translation : https://openreview.net/pdf?id=rkYTTf-AZ … -- https://openreview.net/pdf?id=H196sainb … \n* Generative Models for Multiview data : https://openreview.net/pdf?id=ryRh0bb0Z …",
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
    "tw_src_auth": "goodfellow_ian",
    "tw_text": "Our ICLR submission \"Many paths to equilibrium\" has been accepted. This submission corrects a few common misconceptions about how GANs learn---tl;dr GANs are not literally Jensen-Shannon divergence optimizers and can solve problems Jensen-Shannon can't https://goo.gl/CxgC6k ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://goo.gl/CxgC6k"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alanyttian/status/958099058765201409",
    "tw_src_url_id": "958099058765201409",
    "tw_src_auth": "alanyttian",
    "tw_text": "Our submission to ICLR \"Syntax-Directed Variational Autoencoder for Structured Data\" has been accepted https://openreview.net/forum?id=SyqShMZRb …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=SyqShMZRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/958013753739612160",
    "tw_src_url_id": "958013753739612160",
    "tw_src_auth": "alxndrkalinin",
    "tw_text": "Deep Learning in Pharmacogenomics: From Gene Regulation to Patient Stratification https://arxiv.org/abs/1801.08570 ; new Perspective pre-print on:\n- discovery in pharmacoepigenome\n- stratification by EHR and other patient data\n- DL-based drug discovery/repurposing/interactions pic.twitter.com/aQZhC0ELgq",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08570"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/beenwrekt/status/958006582884913152",
    "tw_src_url_id": "958006582884913152",
    "tw_src_auth": "beenwrekt",
    "tw_text": "An Outsider’s Tour of Reinforcement Learning, Part 1: RL as Prescriptive Analytics. https://buff.ly/2nrx1XR ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://buff.ly/2nrx1XR"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958099413062230016",
    "tw_src_url_id": "958099413062230016",
    "tw_src_auth": "goodfellow_ian",
    "tw_text": "Our paper on adversarial spheres has been accepted to the ICLR workshops. We show that even nearly perfect classifiers can suffer badly from adversarial examples, calling for us to reformulate our strategy to achieving machine learning security guarantees. https://openreview.net/forum?id=SyUkxxZ0b …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=SyUkxxZ0b"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/fchollet/status/958098067001024512",
    "tw_src_url_id": "958098067001024512",
    "tw_src_auth": "fchollet",
    "tw_text": "Our paper on using an Xception-like sequence-to-sequence architecture for faster machine translation has been accepted at ICLR: https://arxiv.org/abs/1706.03059 ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1706.03059"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958095862042828800",
    "tw_src_url_id": "958095862042828800",
    "tw_src_auth": "goodfellow_ian",
    "tw_text": "MaskGAN, our paper on generating text with GANs, was accepted to ICLR: https://openreview.net/forum?id=ByOExmWAb …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=ByOExmWAb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958095620698288128",
    "tw_src_url_id": "958095620698288128",
    "tw_src_auth": "goodfellow_ian",
    "tw_text": "Our paper on using thermometer codes to resist adversarial examples has been accepted to ICLR. This model was highly robust to the best white box attacks we were able to design. https://openreview.net/forum?id=S18Su--CW …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=S18Su--CW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/goodfellow_ian/status/958094528136663040",
    "tw_src_url_id": "958094528136663040",
    "tw_src_auth": "goodfellow_ian",
    "tw_text": "Our paper on Ensemble Adversarial Training has been accepted to ICLR. This approach increases robustness of models in the black box setting and was used by all the top defense teams in the NIPS 2017 adversarial example competition. https://openreview.net/forum?id=rkZvSe-RZ …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=rkZvSe-RZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/moustaki/status/957028437184557056",
    "tw_src_url_id": "957028437184557056",
    "tw_src_auth": "moustaki",
    "tw_text": "Slides from our talk with @JustinBasilico at the #reworkdl summit, \"Deep Learning for Recommender Systems\": https://www.slideshare.net/moustaki/deep-learning-for-recommender-systems-86752234 …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://www.slideshare.net/moustaki/deep-learning-for-recommender-systems-86752234"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jacquesdurden/status/957867345959145472",
    "tw_src_url_id": "957867345959145472",
    "tw_src_auth": "jacquesdurden",
    "tw_text": "[1801.08639] Fast binary embeddings, and quantized compressed sensing with structured matrices, Thang Huynh, Rayan Saab https://arxiv.org/abs/1801.08639 ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08639"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_brohrer_/status/957618120935567360",
    "tw_src_url_id": "957618120935567360",
    "tw_src_auth": "_brohrer_",
    "tw_text": "Believe it or not, you don’t have to use deep learning on your high dimensional data. K-nearest neighbors works pretty well too. \nhttps://arxiv.org/ftp/arxiv/papers/1708/1708.02122.pdf …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/ftp/arxiv/papers/1708/1708.02122.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/d_serdyuk/status/958102164840288256",
    "tw_src_url_id": "958102164840288256",
    "tw_src_auth": "d_serdyuk",
    "tw_text": "Twin Nets paper is accepted to ICLR, check out the latest version on arxiv https://arxiv.org/abs/1708.06742 ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1708.06742"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/tdietterich/status/957789798223069184",
    "tw_src_url_id": "957789798223069184",
    "tw_src_auth": "tdietterich",
    "tw_text": "I think people (including the authors) are over-interpreting https://arxiv.org/abs/1711.11561  \"Measuring the tendency of CNNs to learn surface statistical regularities\" 1/",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1711.11561"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JeffDean/status/954860625343098880",
    "tw_src_url_id": "954860625343098880",
    "tw_src_auth": "JeffDean",
    "tw_text": "Agreed.  The underlying neural architecture search models are actually better than those by world class ml/computer vision researchers, though.  Black dots vs. red dots in this picture (Figure 5 from https://arxiv.org/abs/1707.07012 ) pic.twitter.com/Dr1itgKLl7",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1707.07012"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/louisdorard/status/957894334908682240",
    "tw_src_url_id": "957894334908682240",
    "tw_src_auth": "louisdorard",
    "tw_text": "Machine Learning, Technical Debt, and You - D. Sculley (Google) at #papisio https://buff.ly/2Gk1Ki4 ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://buff.ly/2Gk1Ki4"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/957788904790413312",
    "tw_src_url_id": "957788904790413312",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "Time Series Segmentation through Automatic Feature Learning. (arXiv:1801.05394v2 [cs.LG] UPDATED) http://ift.tt/2mAG9c2 ",
    "date_logged": "Jan 29",
    "url_set": [
      "http://ift.tt/2mAG9c2"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/957806534783729664",
    "tw_src_url_id": "957806534783729664",
    "tw_src_auth": "StatsPapers",
    "tw_text": "A note on \"MLE in logistic regression with a diverging dimension\". http://arxiv.org/abs/1801.08898 ",
    "date_logged": "Jan 29",
    "url_set": [
      "http://arxiv.org/abs/1801.08898"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dkaushik96/status/957805800554156032",
    "tw_src_url_id": "957805800554156032",
    "tw_src_auth": "dkaushik96",
    "tw_text": "I think this paper by @zacharylipton raised many such points as yours very well.\nhttps://arxiv.org/abs/1711.08037 ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1711.08037"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/957789922592620544",
    "tw_src_url_id": "957789922592620544",
    "tw_src_auth": "StatsPapers",
    "tw_text": "Effective Building Block Design for Deep Convolutional Neural Networks using Search. http://arxiv.org/abs/1801.08577 ",
    "date_logged": "Jan 29",
    "url_set": [
      "http://arxiv.org/abs/1801.08577"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/plusepsilon/status/958121466465103873",
    "tw_src_url_id": "958121466465103873",
    "tw_src_auth": "plusepsilon",
    "tw_text": "Great slides on bleeding edge neural machine translation (Romain Paulus). https://drive.google.com/file/d/1h8csVOpOaszq89XQtetpEOnVegKy03KN/view …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://drive.google.com/file/d/1h8csVOpOaszq89XQtetpEOnVegKy03KN/view"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/drhyrum/status/958068583157743616",
    "tw_src_url_id": "958068583157743616",
    "tw_src_auth": "drhyrum",
    "tw_text": "This arxiv paper published today provides more comprehensive background/detail for my BlackHat USA 2017 talk on evading black-box antimalware using reinforcement learning. (Better to cite this one than the BH whitepaper) https://arxiv.org/abs/1801.08917 .  github: https://github.com/endgameinc/gym-malware …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08917",
      "https://github.com/endgameinc/gym-malware"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/colinraffel/status/958145224999501824",
    "tw_src_url_id": "958145224999501824",
    "tw_src_auth": "colinraffel",
    "tw_text": "Two papers accepted to ICLR 2018: Thermometer Encoding https://openreview.net/forum?id=S18Su--CW … and Monotonic Chunkwise Attention https://openreview.net/forum?id=Hko85plCW … See you in Vancouver! Anyone want to go climbing in Squamish?",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=S18Su--CW",
      "https://openreview.net/forum?id=Hko85plCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/958145718623113223",
    "tw_src_url_id": "958145718623113223",
    "tw_src_auth": "rsalakhu",
    "tw_text": "New #iclr2018 paper on Neural Map: Structured Memory for Deep RL that uses a spatially structured 2D memory to learn to store arbitrary information about the environment over long time lags. With Emilio Parisotto:\nPaper: https://arxiv.org/abs/1702.08360 \nTalk: http://www.cs.cmu.edu/~rsalakhu/NIPS2017_StructureMemoryForDeepRL.pdf … pic.twitter.com/8epZ7YyGNG",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1702.08360",
      "http://www.cs.cmu.edu/~rsalakhu/NIPS2017_StructureMemoryForDeepRL.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rao2z/status/957788580436258816",
    "tw_src_url_id": "957788580436258816",
    "tw_src_auth": "rao2z",
    "tw_text": "Agree with @zacharylipton: heuristics for good paper writing can be summed up in snappy maxims. \n\nHere are mine (for papers AND  talks); as \"preached\" @ IJCAI13. \nSlides & Video  https://goo.gl/dR8qMK \n\nThe trouble with maxims, of course, is getting ourselves to follow them ;-/ pic.twitter.com/D8YqefZMGj",
    "date_logged": "Jan 29",
    "url_set": [
      "https://goo.gl/dR8qMK"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aosokin_ml/status/958097360923578369",
    "tw_src_url_id": "958097360923578369",
    "tw_src_auth": "aosokin_ml",
    "tw_text": "Our poaper on SEARNN has been accepted to ICLR. Congrats to @jalayrac @RemiLeblond and Simon! If you are interested in training seq2seq with weird losses, please check out our paper! https://openreview.net/forum?id=HkUR_y-RZ …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=HkUR_y-RZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958153598147416064",
    "tw_src_url_id": "958153598147416064",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "http://ift.tt/2nqh0RH  A Formal Definition of Importance for Summarization. (arXiv:1801.08991v1 [http://cs.CL ]) #NLProc",
    "date_logged": "Jan 29",
    "url_set": [
      "http://ift.tt/2nqh0RH",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958153584016871424",
    "tw_src_url_id": "958153584016871424",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "http://ift.tt/2DLXFFv  Helping Crisis Responders Find the Informative Needle in the Tweet Haystack. (arXiv:1801.09633v1 [http://cs.CL ]) #NLProc",
    "date_logged": "Jan 29",
    "url_set": [
      "http://ift.tt/2DLXFFv",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/daniellevy__/status/958153443595632640",
    "tw_src_url_id": "958153443595632640",
    "tw_src_auth": "daniellevy__",
    "tw_text": "Our paper (with Matt Hoffman and @jaschasd) on learning MCMC kernels parameterized by neural networks was accepted to ICLR. Up to 106x ESS and improved posterior sampling for deep generative models.\nPaper: https://goo.gl/afzwVr \nCode: https://goo.gl/jCruwW \ncc: @GoogleBrain",
    "date_logged": "Jan 29",
    "url_set": [
      "https://goo.gl/afzwVr",
      "https://goo.gl/jCruwW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/LiamFedus/status/958155946399854592",
    "tw_src_url_id": "958155946399854592",
    "tw_src_auth": "LiamFedus",
    "tw_text": "Excited that both our papers were accepted to ICLR 2018!!  Thanks to this group of unbelievably talented collaborators: @elaClaudia, @goodfellow_ian, Andrew Dai, @shakir_za, @balajiln\n\nhttps://openreview.net/forum?id=ByOExmWAb&noteId=ByOExmWAb …\nhttps://openreview.net/forum?id=ByQpn1ZA-&noteId=ByQpn1ZA- …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=ByOExmWAb&noteId=ByOExmWAb",
      "https://openreview.net/forum?id=ByQpn1ZA-&noteId=ByQpn1ZA-"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/958126226740097024",
    "tw_src_url_id": "958126226740097024",
    "tw_src_auth": "hardmaru",
    "tw_text": "sketch-rnn found a home at #iclr2018 \nhttps://openreview.net/forum?id=Hy6GHpkCW … pic.twitter.com/msAq0LVy4N",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=Hy6GHpkCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/jesseengel/status/958160656821137408",
    "tw_src_url_id": "958160656821137408",
    "tw_src_auth": "jesseengel",
    "tw_text": "Our paper on Latent Constraints was accepted for ICLR 2018! https://openreview.net/forum?id=Sy8XvGb0- …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=Sy8XvGb0-"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/958121152441876481",
    "tw_src_url_id": "958121152441876481",
    "tw_src_auth": "rsalakhu",
    "tw_text": "New #iclr2018 paper on Active Neural Localization, a fully differentiable neural network that learns to localize efficiently using deep RL (with @dchaplot and Emilio Parisotto):\nPaper: https://arxiv.org/abs/1801.08214  https://twitter.com/dchaplot/status/958111238189469696 …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.08214",
      "https://twitter.com/dchaplot/status/958111238189469696"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ozansener/status/958169876094369792",
    "tw_src_url_id": "958169876094369792",
    "tw_src_auth": "ozansener",
    "tw_text": "Our paper on Active Learning for CNNs using Core-Sets is accepted for publication at ICLR. https://openreview.net/forum?id=H1aIuk-RW&noteId=H11TdQ44z … See you all at Vancouver, @ICLR18",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=H1aIuk-RW&noteId=H11TdQ44z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/cholodovskis/status/958108677029863424",
    "tw_src_url_id": "958108677029863424",
    "tw_src_auth": "cholodovskis",
    "tw_text": "Our paper \"Eigenoption Discovery through the Deep Successor Representation\" was accepted at ICLR'18 (w/ Rosenbaum, Guo, Liu, Tesauro and @murraycampbell). It discusses how we can discover options in RL with the Succ. Representation https://arxiv.org/abs/1710.11089  Camera ready coming soon",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1710.11089"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/peterjliu/status/958125004989673473",
    "tw_src_url_id": "958125004989673473",
    "tw_src_auth": "peterjliu",
    "tw_text": "Two out of two papers accepted at @ICLR18:\n1. On generating wikipedia from references: https://openreview.net/forum?id=Hyg0vbWC- … (poster; with others from @GoogleBrain )\n2. Phrase-level attribution for LSTMs: https://openreview.net/forum?id=rkRwGg-0Z … (oral; first author @jamiemurdoch2).",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/forum?id=Hyg0vbWC-",
      "https://openreview.net/forum?id=rkRwGg-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nick_rhinehart/status/958148305996873729",
    "tw_src_url_id": "958148305996873729",
    "tw_src_auth": "nick_rhinehart",
    "tw_text": "“N2N Learning: Network to Network Compression via #ReinforcementLearning” to appear at #ICLR2018 \n\nLearning to compress arbitrary trained networks with RL while maintaining original quality. They can generalize, too! https://openreview.net/pdf?id=B1hcZZ-AW … pic.twitter.com/71grT5f3gP",
    "date_logged": "Jan 29",
    "url_set": [
      "https://openreview.net/pdf?id=B1hcZZ-AW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yuqirose/status/958127062656589824",
    "tw_src_url_id": "958127062656589824",
    "tw_src_auth": "yuqirose",
    "tw_text": "Our paper with @yaguang_li on 'Diffusion Convolutional RNN' was accepted into #ICLR2018! A neural sequence model that learns to forecast on a directed graph. https://arxiv.org/pdf/1707.01926.pdf …",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/pdf/1707.01926.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958156435602530304",
    "tw_src_url_id": "958156435602530304",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "Towards an Understanding of Neural Networks in Natural-Image Spaces,\" Yan and Fezzi: https://arxiv.org/abs/1801.09097 ",
    "date_logged": "Jan 29",
    "url_set": [
      "https://arxiv.org/abs/1801.09097"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/958196660886298624",
    "tw_src_url_id": "958196660886298624",
    "tw_src_auth": "zacharylipton",
    "tw_text": "Surprised to have 4 papers at ICLR2018. And humbled b/c I know how much stems from good fortune to work w amazing junior collaborators: @AshishKhetan, @chrisdonahuey, Guneet Singh, and Yanyao Shen & great mentor @AnimaAnandkumar. Longer FB note: https://www.facebook.com/zacharylipton/posts/10103703142544452 …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://www.facebook.com/zacharylipton/posts/10103703142544452"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/SashaVNovikov/status/958237309345902592",
    "tw_src_url_id": "958237309345902592",
    "tw_src_auth": "SashaVNovikov",
    "tw_text": "Our theoretical analysis of the expressive power of RNNs has been accepted @ICLR18 https://arxiv.org/abs/1711.00811  \nSee you at the venue!",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1711.00811"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chelseabfinn/status/958189515906064384",
    "tw_src_url_id": "958189515906064384",
    "tw_src_auth": "chelseabfinn",
    "tw_text": "3 papers accepted at #iclr2018, congrats to my coauthors!\nUniversality of MAML w. slevine https://openreview.net/forum?id=HyjC5yWCW …\nGradient-Based Meta-Learning as Hierarchical Bayes w. @ermgrant et al https://openreview.net/forum?id=BJ_UL-k0b …\nStochastic Video Prediction w @babaeizadeh et al https://openreview.net/forum?id=rk49Mg-CW …",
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
    "tw_src_auth": "EthanFetaya",
    "tw_text": "Our paper on learning neural networks with discrete weights is accepted for publication at ICLR! https://arxiv.org/abs/1710.07739 ",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1710.07739"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/etagust/status/958277481945018368",
    "tw_src_url_id": "958277481945018368",
    "tw_src_auth": "etagust",
    "tw_text": "Our paper \"Towards Image Understanding from Deep Compression Without Decoding\" was accepted to #ICLR2018! \nWe do image classification and segmentation, directly operating on deep learned compressed representations: https://openreview.net/forum?id=HkXWCMbRW …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=HkXWCMbRW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/thoma_gu/status/958178174516396032",
    "tw_src_url_id": "958178174516396032",
    "tw_src_auth": "thoma_gu",
    "tw_text": "Our submission to ICLR \"Non-Autoregressive Neural Machine Translation\" https://openreview.net/forum?id=B1l8BtlCb&noteId=HJY-NJ6Hf …  got accepted!! \nCongrats @jekbradbury @RichardSocher @CaimingXiong \nSee you in Vancouver!!",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=B1l8BtlCb&noteId=HJY-NJ6Hf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mena_gonzalo/status/958109791188078592",
    "tw_src_url_id": "958109791188078592",
    "tw_src_auth": "mena_gonzalo",
    "tw_text": "Happy that our paper  'Learning Latent Permutations with Gumbel-Sinkhorn Networks' was accepted to #ICLR 18' https://openreview.net/forum?id=Byt3oJ-0W … …. Kudos to @latentjasper, @scott_linderman ,David Belanger.  A step towards enabling gradient-based learning of structured discrete latent data.",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=Byt3oJ-0W"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rajarshi_nitc/status/958176073270915072",
    "tw_src_url_id": "958176073270915072",
    "tw_src_auth": "rajarshi_nitc",
    "tw_text": "MINERVA - a simple RL technique for query answering in knowledge graphs is accepted at ICLR 2018! - https://arxiv.org/abs/1711.05851 ",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1711.05851"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/egrefen/status/958106007254822912",
    "tw_src_url_id": "958106007254822912",
    "tw_src_auth": "egrefen",
    "tw_text": "Delighted that our paper on neural nets and logic was accepted to ICLR'18.\nhttps://openreview.net/pdf?id=SkZxCk-0Z …\nSummary: on highly and heterogeneously structured tasks (detecting logical entailment), models are ranked: semantically-aware > syntactically-aware > LSTM > ConvNet.",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/pdf?id=SkZxCk-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/faroit/status/941299988067430400",
    "tw_src_url_id": "941299988067430400",
    "tw_src_auth": "faroit",
    "tw_text": "Let me introduce our method to estimate the number of concurrent speakers using DNNs (submitted to @ieee_icassp2018).\n\nArXiv: https://arxiv.org/abs/1712.04555 \nDetails: https://www.audiolabs-erlangen.de/resources/2017-CountNet …\nModel: https://github.com/faroit/CountNet \nCo-authored by @sch_bty, B. Edler, E. Habets pic.twitter.com/drDsgRkdc9",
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
    "tw_src_auth": "ebetica",
    "tw_text": "Our paper on unsupervised RL with self play was accepted to ICLR! With @tesatory @ikostrikov @syhw https://openreview.net/forum?id=SkT5Yg-RZ …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=SkT5Yg-RZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GuillaumeLample/status/958265247055433728",
    "tw_src_url_id": "958265247055433728",
    "tw_src_auth": "GuillaumeLample",
    "tw_text": "Our 2 papers are accepted at #ICLR2018 !!\n* Word translation without parallel data: https://openreview.net/forum?id=H196sainb …\n* Unsupervised Machine Translation Using Monolingual Corpora Only: https://openreview.net/forum?id=rkYTTf-AZ …\n(With @alex_conneau , @LudovicDenoyer )",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=H196sainb",
      "https://openreview.net/forum?id=rkYTTf-AZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/958179044708831232",
    "tw_src_url_id": "958179044708831232",
    "tw_src_auth": "sleepinyourhat",
    "tw_text": "Not new, but important, work from DeepMind: https://openreview.net/forum?id=ByJHuTgA-& … [tl;dr: Boring LSTM LMs are nearly impossible to beat in a fair fight.]",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=ByJHuTgA-&"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chiheb_tr/status/958333719420592129",
    "tw_src_url_id": "958333719420592129",
    "tw_src_auth": "chiheb_tr",
    "tw_text": "Our paper on Deep Complex Networks has been accepted to ICLR. We build the atomic components of a complex-valued deep neural network where we achieve state-of-the-art performance on audio-related task. https://openreview.net/forum?id=H1T2hmZAb … pic.twitter.com/P5tIu2CNhP",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=H1T2hmZAb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KloudStrife/status/958321189331628033",
    "tw_src_url_id": "958321189331628033",
    "tw_src_auth": "KloudStrife",
    "tw_text": "Today at Imperial Deep Learning Reading Group : 'Variational Inference for Monte Carlo Objectives' https://arxiv.org/abs/1602.06725  by @DeepSpiker",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1602.06725"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/BecomingDataSci/status/957665123036028934",
    "tw_src_url_id": "957665123036028934",
    "tw_src_auth": "BecomingDataSci",
    "tw_text": "For those so inclined... The Mathematics of Deep Learning\nhttps://arxiv.org/abs/1712.04741 ",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1712.04741"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/pmddomingos/status/954172808640131072",
    "tw_src_url_id": "954172808640131072",
    "tw_src_auth": "pmddomingos",
    "tw_text": "Key problem for ML: train and test data share many superficial regularities with each other that they don't with the real world, so you can overfit the test data even without looking at it - and that's what deep learning does: https://arxiv.org/pdf/1711.11561.pdf …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1711.11561.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MonaJalal_/status/958213523309518849",
    "tw_src_url_id": "958213523309518849",
    "tw_src_auth": "MonaJalal_",
    "tw_text": "My previous adviser Professor Vikas Singh used to tell me go for a walk and ideas will flow themselves. \nhttps://openreview.net/pdf?id=Syg-YfWCW … pic.twitter.com/nu2bM2RSyJ",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/pdf?id=Syg-YfWCW"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/MateuszOnAI/status/944241653715472384",
    "tw_src_url_id": "944241653715472384",
    "tw_src_auth": "MateuszOnAI",
    "tw_text": "It looks we need to revisit our commonly used optimization algorithms like Adam. Very nice work of @ashia_wilson and great NIPS talk of Rebecca Roelofs.\n\nLink: https://arxiv.org/abs/1705.08292 ",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1705.08292"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/ArthurGretton/status/952902707840462850",
    "tw_src_url_id": "952902707840462850",
    "tw_src_auth": "ArthurGretton",
    "tw_text": "Wasserstein GANs, MMD GANs, and Cramer GANs all have the exact same bias properties:\nall gradients are unbiased, but the critic may still give biased losses when trained.\nhttps://arxiv.org/abs/1801.01401  Bonuses: dynamic adaptive learning rate adjustment; a new Kernel Inception Distance.",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.01401"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/oizumim/status/914657170792243201",
    "tw_src_url_id": "914657170792243201",
    "tw_src_auth": "oizumim",
    "tw_text": "Our new paper \"Information Geometry Connecting Wasserstein Distance and Kullback-Leibler Divergence\" is available. https://goo.gl/JJtqa9 ",
    "date_logged": "Jan 30",
    "url_set": [
      "https://goo.gl/JJtqa9"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/francoisfleuret/status/953026946291650560",
    "tw_src_url_id": "953026946291650560",
    "tw_src_auth": "francoisfleuret",
    "tw_text": "Very nice paper. https://arxiv.org/abs/1801.04062 \n\nThe KL divergence can be expressed as the sup over functions of the difference of two expectations, hence you can get a nice bound on mutual information by using \"backprop sup\" à la Wasserstein GAN. Quite cool!",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.04062"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/954044375230795776",
    "tw_src_url_id": "954044375230795776",
    "tw_src_auth": "alxndrkalinin",
    "tw_text": "Follow up paper on winning solution for #Kaggle Carvana Image Masking Challenge:\nTernausNet: U-Net with VGG11 Encoder Pre-Trained on ImageNet for Image Segmentation https://arxiv.org/abs/1801.05746 , with #Pytorch code: https://github.com/ternaus/TernausNet … by @viglovikov and Alexey Shvets, @odsai_en pic.twitter.com/VsaezDrlz7",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.05746",
      "https://github.com/ternaus/TernausNet"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/mjntendency/status/958462698131476483",
    "tw_src_url_id": "958462698131476483",
    "tw_src_auth": "mjntendency",
    "tw_text": "Liking a bunch of the newly released ICLR papers. Seems there's a turn towards qualitative insights vs. pure focus on SoTA benchmark results. F.ex. this paper uses a nicely designed synthetic data set to understand (apsects of) adversarial examples. https://openreview.net/forum?id=SyUkxxZ0b … pic.twitter.com/JVooAFbUXS",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=SyUkxxZ0b"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dlowd/status/958385570274623488",
    "tw_src_url_id": "958385570274623488",
    "tw_src_auth": "dlowd",
    "tw_text": "It works the other way, too — ICML’08 Best Paper showed that you can use less compute if you have more data: http://www.cs.huji.ac.il/~shais/papers/SSSICML08.pdf … https://twitter.com/jackclarksf/status/958321401877925888 …",
    "date_logged": "Jan 30",
    "url_set": [
      "http://www.cs.huji.ac.il/~shais/papers/SSSICML08.pdf",
      "https://twitter.com/jackclarksf/status/958321401877925888"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/aggielaz/status/958406272138833920",
    "tw_src_url_id": "958406272138833920",
    "tw_src_auth": "aggielaz",
    "tw_text": "Are you interested in cheap talk + negotiation + emergent language?\nThen have a look here: https://openreview.net/forum?id=Hk6WhagRW … #iclr2018\n\nThis is the outcome of @kroscoo summer internship project at DeepMind (joint work with @sharky6000, @jzl86, @karl_tuyls, Stephen Clark and yours truly) https://twitter.com/kroscoo/status/958400549069697025 …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=Hk6WhagRW",
      "https://twitter.com/kroscoo/status/958400549069697025"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/rsalakhu/status/958393881586012160",
    "tw_src_url_id": "958393881586012160",
    "tw_src_auth": "rsalakhu",
    "tw_text": "New paper: Breaking the Softmax Bottleneck: A High-rank RNN Language Model that achieves SOTA on several LM datasets, with Z Yang, Z Dai,  W Cohen, oral #iclr2018\nPaper https://arxiv.org/abs/1711.03953 \nCode https://github.com/zihangdai/mos \nAlso, a great overview by @smerity\nhttp://smerity.com/articles/2017/mixture_of_softmaxes.html …",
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
    "tw_src_auth": "ml_review",
    "tw_text": "\"Efficient Natural Language Response Suggestion for Smart Reply\" by Google\n\nCompared to a seq-to-seq, the new system achieves the same quality at a small fraction of the computational requirements and latency\n\nhttps://arxiv.org/abs/1705.00652  #DeepLearning pic.twitter.com/MALPocYmFR",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1705.00652"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/KordingLab/status/956611779441889280",
    "tw_src_url_id": "956611779441889280",
    "tw_src_auth": "KordingLab",
    "tw_text": "Why spike? Neural learning is about causality - backpropagation is just a cheap approximation: https://buff.ly/2EaEOB8  - we argue that every neuron does econometrics style regression discontinuity to measure (and optimize) its causal effect.",
    "date_logged": "Jan 30",
    "url_set": [
      "https://buff.ly/2EaEOB8"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/petewarden/status/951634070911442945",
    "tw_src_url_id": "951634070911442945",
    "tw_src_auth": "petewarden",
    "tw_text": "ShuffleNet: An Extremely Efficient Convolutional Neural Network for Mobile\nDevices - https://arxiv.org/pdf/1707.01083.pdf … - 58% top-1 accuracy on ImageNet for just 40 MFLOPs!",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1707.01083.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958153598147416064",
    "tw_src_url_id": "958153598147416064",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "http://ift.tt/2nqh0RH  A Formal Definition of Importance for Summarization. (arXiv:1801.08991v1 [http://cs.CL ]) #NLProc",
    "date_logged": "Jan 30",
    "url_set": [
      "http://ift.tt/2nqh0RH",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/958177288113328129",
    "tw_src_url_id": "958177288113328129",
    "tw_src_auth": "sleepinyourhat",
    "tw_text": "Neat unsupervised learning results from @mattthemathman et al. at ICLR: https://openreview.net/forum?id=S1p31z-Ab&noteId=HkFWLaMrM … [tl;dr: LMs are more useful than we thought.]",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=S1p31z-Ab&noteId=HkFWLaMrM"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958154084388954114",
    "tw_src_url_id": "958154084388954114",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Learning the Reward Function for a Misspecified Model,\" Erik Talvitie: https://arxiv.org/abs/1801.09624 ",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1801.09624"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/DocXavi/status/958414700643045376",
    "tw_src_url_id": "958414700643045376",
    "tw_src_auth": "DocXavi",
    "tw_text": "Find the papers from the following links:\n\nSkipRNN by Víctor Campos et al: https://openreview.net/forum?id=HkwVAXyCW …\n\nFew-shot with GNN by Víctor Garcia et al: https://openreview.net/forum?id=BJj6qGbRW …\n\nDivide & Conquer by Àlex Nowak et al: https://openreview.net/forum?id=B1jscMbAW …",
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
    "tw_src_auth": "LittleBimble",
    "tw_text": "Our new paper on learning logical entailment will be presented at @ICLR18: https://openreview.net/pdf?id=SkZxCk-0Z …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/pdf?id=SkZxCk-0Z"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/LittleBimble/status/930836058555772929",
    "tw_src_url_id": "930836058555772929",
    "tw_src_auth": "LittleBimble",
    "tw_text": "Forthcoming JAIR paper on learning interpretable first-order rules from noisy or ambiguous data:  https://arxiv.org/abs/1711.04574 . Joint work with @egrefen. Thanks @DeepMindAI",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1711.04574"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/liyzhen2/status/958262399815028736",
    "tw_src_url_id": "958262399815028736",
    "tw_src_auth": "liyzhen2",
    "tw_text": "Variational Continual Learning accepted to #ICLR2018! \n\nhttps://openreview.net/forum?id=BkQqq0gRb …\n\nTL;DR: We were a bit surprised that people keep on inventing continual learning methods when Bayesian inference is a natural solution. So we made the latter practical using variational inference.",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=BkQqq0gRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/liyzhen2/status/958264351382822912",
    "tw_src_url_id": "958264351382822912",
    "tw_src_auth": "liyzhen2",
    "tw_text": "Gradient Estimators for Implicit Models accepted to #ICLR2018!\n\nhttps://openreview.net/forum?id=SJi9WOeRb …\n\nTL;DR: GANs usually approx. the loss func then differentiate through the approx. loss. Instead I argued that we should approx. the gradients directly, and showed an example :)",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=SJi9WOeRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NeuroAILab/status/958470085655478272",
    "tw_src_url_id": "958470085655478272",
    "tw_src_auth": "NeuroAILab",
    "tw_text": "SNAIL’s advances on building a flexible continual learning agent will appear at #ICLR2018! Small, expressive neural modules + dynamic controller can be used to efficiently learn and switch between many difficult visual tasks. https://openreview.net/forum?id=rkPLzgZAZ …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://openreview.net/forum?id=rkPLzgZAZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nsaphra/status/958342293332811779",
    "tw_src_url_id": "958342293332811779",
    "tw_src_auth": "nsaphra",
    "tw_text": "soooo how long before tech multinationals use RL to actually learn optimal tax evasion strategies? https://arxiv.org/pdf/1801.09466.pdf …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1801.09466.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/delliott/status/941316479693262849",
    "tw_src_url_id": "941316479693262849",
    "tw_src_auth": "delliott",
    "tw_text": "These slides have permanently moved to Github. Sorry for the inconvenience this might have caused https://github.com/MultimodalNLP/MultimodalNLP.github.io/raw/master/mlr_tutorial.pdf …",
    "date_logged": "Jan 30",
    "url_set": [
      "https://github.com/MultimodalNLP/MultimodalNLP.github.io/raw/master/mlr_tutorial.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/vnfrombucharest/status/927720281132630016",
    "tw_src_url_id": "927720281132630016",
    "tw_src_auth": "vnfrombucharest",
    "tw_text": "Our #nips17 paper on using structured & sparse penalties (e.g. fused lasso) to induce structure in neural attention! https://arxiv.org/abs/1705.07704  pic.twitter.com/8BuEHN4N3t",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/abs/1705.07704"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nik0spapp/status/936437662210146305",
    "tw_src_url_id": "936437662210146305",
    "tw_src_auth": "nik0spapp",
    "tw_text": "Our paper with @apopescubelis on multilingual representation learning for text classification won the best paper award at IJCNLP 2017! Paper: https://arxiv.org/pdf/1707.00896.pdf … Code and data: https://github.com/idiap/mhan    #NLProc #ml #ijcnlp2017 #ijcnlp2017taipei @IJCNLP2017 @Idiap_ch pic.twitter.com/lvMSdGUGuc",
    "date_logged": "Jan 30",
    "url_set": [
      "https://arxiv.org/pdf/1707.00896.pdf",
      "https://github.com/idiap/mhan"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_cs_cl/status/958513472286883841",
    "tw_src_url_id": "958513472286883841",
    "tw_src_auth": "arxiv_cs_cl",
    "tw_text": "http://ift.tt/2noWm5v  An Attention-Based Word-Level Interaction Model: Relation Detection for Knowledge Base Question Answering. (arXiv:1801.09893v1 [http://cs.CL ]) #NLProc",
    "date_logged": "Jan 30",
    "url_set": [
      "http://ift.tt/2noWm5v",
      "http://cs.CL"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/zacharylipton/status/958546179452792832",
    "tw_src_url_id": "958546179452792832",
    "tw_src_auth": "zacharylipton",
    "tw_text": "Paper most excited to read next: AmbientGAN: \"We show that the true underlying distribution can be provably recovered even in the presence of per-sample information loss for a class of measurement models\" https://openreview.net/pdf?id=Hy7fDog0b … Congrats to Ashish Bora & @AlexGDimakis #iclr2018",
    "date_logged": "Jan 31",
    "url_set": [
      "https://openreview.net/pdf?id=Hy7fDog0b"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/xamat/status/958594542768410625",
    "tw_src_url_id": "958594542768410625",
    "tw_src_auth": "xamat",
    "tw_text": "Google \"Deep Learning for EHR\" paper extended edition now available, including new related work section, 105 references, and hat tip to @zacharylipton https://arxiv.org/abs/1801.07860 ",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.07860"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/muellermartin_/status/958532221752655872",
    "tw_src_url_id": "958532221752655872",
    "tw_src_auth": "muellermartin_",
    "tw_text": "Our paper on Memory-Augmented Monte Carlo Tree Search, by my PhD student\nChenjun Xiao, Jincheng Mei, and myself was selected as the Outstanding Paper for #AAAI2018 ! @UAlbertaCS @ualbertaScience @UofAResearch",
    "date_logged": "Jan 31",
    "url_set": null
  },
  {
    "tw_src_url": "https://twitter.com/ankurhandos/status/958686078675931136",
    "tw_src_url_id": "958686078675931136",
    "tw_src_auth": "ankurhandos",
    "tw_text": "I'm very impressed with @zacharylipton and his recent blog on research writing. I should also point out GAIL's  abstract https://arxiv.org/abs/1606.03476  that I really enjoyed reading - to the point and very clear. Had great chats with Jonathan Ho about it.",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1606.03476"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/HrSaghir/status/958604452524711936",
    "tw_src_url_id": "958604452524711936",
    "tw_src_auth": "HrSaghir",
    "tw_text": "compress word embeddings over 94% w/o hurting performance by approximate matrix factorization and Gumbel-softmax. \"Compressing Word Embeddings via Deep Compositional Code Learning\", Raphael Shu, Hideki Nakayama https://openreview.net/forum?id=BJRZzFlRb …",
    "date_logged": "Jan 31",
    "url_set": [
      "https://openreview.net/forum?id=BJRZzFlRb"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/abursuc/status/958645021288300544",
    "tw_src_url_id": "958645021288300544",
    "tw_src_auth": "abursuc",
    "tw_text": "tempoGAN: nice use of adversarial training for super-resolution of temporally consistent fluid flows using a Volumetric-GAN https://arxiv.org/abs/1801.09710  pic.twitter.com/Sp0teJfXke",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.09710"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958527847169183745",
    "tw_src_url_id": "958527847169183745",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Structured Memory based Deep Model to Detect as well as Characterize Novel Inputs,\" Brahma et al.: https://arxiv.org/abs/1801.09859 ",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.09859"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958523632061419522",
    "tw_src_url_id": "958523632061419522",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Riemannian Walk for Incremental Learning: Understanding Forgetting and Intransigence,\" Chaudhry, Dokania, and Ajanthan et al.: https://arxiv.org/abs/1801.10112 ",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1801.10112"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dbamman/status/888442413601009664",
    "tw_src_url_id": "888442413601009664",
    "tw_src_auth": "dbamman",
    "tw_text": "New work at EMNLP with undergrads Lara McConnaughey & Jennifer Dai: \"The Labeled Segmentation of Printed Books\" http://people.ischool.berkeley.edu/~dbamman/pubs/pdf/emnlp2017_book_segmentation.pdf …",
    "date_logged": "Jan 31",
    "url_set": [
      "http://people.ischool.berkeley.edu/~dbamman/pubs/pdf/emnlp2017_book_segmentation.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/A_Aspuru_Guzik/status/958447824785506304",
    "tw_src_url_id": "958447824785506304",
    "tw_src_auth": "A_Aspuru_Guzik",
    "tw_text": "Check out the @ACSCentSci #liveslides for our #autoencoder paper for #machinelearning for molecular design #compchem http://bit.ly/2DMxnil ",
    "date_logged": "Jan 31",
    "url_set": [
      "http://bit.ly/2DMxnil"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/balajiln/status/958786564733087745",
    "tw_src_url_id": "958786564733087745",
    "tw_src_auth": "balajiln",
    "tw_text": "Slides from my talk today on \"Understanding GANs\" at @SFAImeetup are available at http://www.gatsby.ucl.ac.uk/~balaji/Understanding-GANs.pdf … \nSummarizes some of my recent work with my awesome collaborators including @elaClaudia @shakir_za @dwf @LiamFedus @goodfellow_ian & others :) pic.twitter.com/KZauT2JqhS",
    "date_logged": "Jan 31",
    "url_set": [
      "http://www.gatsby.ucl.ac.uk/~balaji/Understanding-GANs.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/_rockt/status/958810123782193152",
    "tw_src_url_id": "958810123782193152",
    "tw_src_auth": "_rockt",
    "tw_text": "Dear Twitter hive mind, do you know of any implementation of stochastic computation graphs (http://papers.nips.cc/paper/5899-gradient-estimation-using-stochastic-computation-graphs.pdf …) that works on arbitrary graphs, i.e., that creates the surrogate losses automatically? The TF BayesFlow surrogate loss implementation seems to be dead. Thanks!",
    "date_logged": "Jan 31",
    "url_set": [
      "http://papers.nips.cc/paper/5899-gradient-estimation-using-stochastic-computation-graphs.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dpkingma/status/958851218205323264",
    "tw_src_url_id": "958851218205323264",
    "tw_src_auth": "dpkingma",
    "tw_text": "The (theoretical) computational cost of matmul(W,X) is proportional to ||W||_0. ||W||_0 is non-differentiable, but if W is stochastic, then E[||W||_0] can be differentiable and optimizable. See: https://arxiv.org/abs/1712.01312 , with Christos Louizos (while at OpenAI) and Max Welling.",
    "date_logged": "Jan 31",
    "url_set": [
      "https://arxiv.org/abs/1712.01312"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nickfrosst/status/958836269714497536",
    "tw_src_url_id": "958836269714497536",
    "tw_src_auth": "nickfrosst",
    "tw_text": "Sara has released the code for our first capsule paper \"dynamic routing  between capsules\" presented at NIPS \n\ncheck it out :) \n\nhttps://github.com/Sarasra/models/tree/master/research/capsules …",
    "date_logged": "Jan 31",
    "url_set": [
      "https://github.com/Sarasra/models/tree/master/research/capsules"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/957911957713051648",
    "tw_src_url_id": "957911957713051648",
    "tw_src_auth": "arxiv_org",
    "tw_text": "CommanderSong: A Systematic Approach for Practical Adversarial Voice Recognition. http://arxiv.org/abs/1801.08535  pic.twitter.com/j3BStZ4reN",
    "date_logged": "Jan 31",
    "url_set": [
      "http://arxiv.org/abs/1801.08535"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/takeru_miyato/status/958152250135687168",
    "tw_src_url_id": "958152250135687168",
    "tw_src_auth": "takeru_miyato",
    "tw_text": "Our 2 works on GANs are accepted to ICLR2018!\nOne is introducing a new normalization technique (Spectral normalization) on the weight of the discriminator, and we have shown that it enables GANs to be adapted to 1000 category ImageNet dataset. https://openreview.net/forum?id=B1QRgziT- …",
    "date_logged": "Jan 31",
    "url_set": [
      "https://openreview.net/forum?id=B1QRgziT-"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958885508591095808",
    "tw_src_url_id": "958885508591095808",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Generating Wikipedia by Summarizing Long Sequences,\" Liu and Saleh et al.: https://arxiv.org/abs/1801.10198 ",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10198"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958878899919818753",
    "tw_src_url_id": "958878899919818753",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Deep Reinforcement Learning for Programming Language Correction,\" Gupta et al.: https://arxiv.org/abs/1801.10467 ",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10467"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alex_conneau/status/959104794458718208",
    "tw_src_url_id": "959104794458718208",
    "tw_src_auth": "alex_conneau",
    "tw_text": "Nice visualization by @YerevaNN of the unsupervised word alignment of our #ICLR2018 paper (https://arxiv.org/abs/1710.04087 ) with @GuillaumeLample. pic.twitter.com/dxwLYaxSiK",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1710.04087"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/959148474158600192",
    "tw_src_url_id": "959148474158600192",
    "tw_src_auth": "sleepinyourhat",
    "tw_text": "Impressively detailed and careful comparison of recent attention-based sentence encoding methods for SNLI by Tao Shen et al.: https://openreview.net/pdf?id=H1cWzoxA-& …",
    "date_logged": "Feb 1",
    "url_set": [
      "https://openreview.net/pdf?id=H1cWzoxA-&"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/Miles_Brundage/status/958878781812432897",
    "tw_src_url_id": "958878781812432897",
    "tw_src_auth": "Miles_Brundage",
    "tw_text": "\"Pretraining Deep Actor-Critic Reinforcement Learning Algorithms With Expert Demonstrations,\" Zhang and Ma: https://arxiv.org/abs/1801.10459 ",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10459"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/santty128/status/959001119480573952",
    "tw_src_url_id": "959001119480573952",
    "tw_src_auth": "santty128",
    "tw_text": "On the little amount of data that SEGAN needs to transfer English --> Catalan and English --> Korean for #icassp2018 https://arxiv.org/abs/1712.06340  pic.twitter.com/67QXs2Culv",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1712.06340"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alex_conneau/status/959102951510994944",
    "tw_src_url_id": "959102951510994944",
    "tw_src_auth": "alex_conneau",
    "tw_text": "Sentence embeddings are getting better and better at #ICLR2018, from Subramanian et al. https://openreview.net/pdf?id=B18WgG-CZ …. I'm glad they used our #SentEval tool!",
    "date_logged": "Feb 1",
    "url_set": [
      "https://openreview.net/pdf?id=B18WgG-CZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kysucix/status/958974809114804225",
    "tw_src_url_id": "958974809114804225",
    "tw_src_auth": "kysucix",
    "tw_text": "Here it is finally! A new CNN implementation for sparse data like 3D. Faster and less memory than tensorflow + mem can be capped at runtime. Code in few days. https://arxiv.org/abs/1801.10585 ",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10585"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kysucix/status/958974809114804225",
    "tw_src_url_id": "958974809114804225",
    "tw_src_auth": "kysucix",
    "tw_text": "Here it is finally! A new CNN implementation for sparse data like 3D. Faster and less memory than tensorflow + mem can be capped at runtime. Code in few days. https://arxiv.org/abs/1801.10585 ",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1801.10585"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alex_conneau/status/959102951510994944",
    "tw_src_url_id": "959102951510994944",
    "tw_src_auth": "alex_conneau",
    "tw_text": "Sentence embeddings are getting better and better at #ICLR2018, from Subramanian et al. https://openreview.net/pdf?id=B18WgG-CZ …. I'm glad they used our #SentEval tool!",
    "date_logged": "Feb 1",
    "url_set": [
      "https://openreview.net/pdf?id=B18WgG-CZ"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/yoavgo/status/959189171872124928",
    "tw_src_url_id": "959189171872124928",
    "tw_src_auth": "yoavgo",
    "tw_text": "And here’s the paper:\nhttps://arxiv.org/abs/1711.05408 \n\n(TL;DR: many interesting questions about RNNs are undecidable, and some others are merely very very hard. But really, worth reading!)",
    "date_logged": "Feb 1",
    "url_set": [
      "https://arxiv.org/abs/1711.05408"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatsPapers/status/959261209001263105",
    "tw_src_url_id": "959261209001263105",
    "tw_src_auth": "StatsPapers",
    "tw_text": "Greedy Active Learning Algorithm for Logistic Regression Models. http://arxiv.org/abs/1802.00243 ",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1802.00243"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hillbig/status/959266618638348289",
    "tw_src_url_id": "959266618638348289",
    "tw_src_auth": "hillbig",
    "tw_text": "GANs use a generator G and a discriminator D. If we want more an encoder E that maps an input to the latent space, we require 3 NNs. Actually, the discriminator is not necessarily, and only G and E are required to learn data distribution.   https://arxiv.org/abs/1704.02304 ",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1704.02304"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/959351894551420928",
    "tw_src_url_id": "959351894551420928",
    "tw_src_auth": "hardmaru",
    "tw_text": "This is a pretty cool paper. If you want to read more about abstractive summarization, I recommend also reading \"Get To The Point: Summarization with Pointer-Generator Networks\" by @abigail_e_see @peterjliu and @chrmanning https://arxiv.org/abs/1704.04368 ",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1704.04368"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/chriswolfvision/status/959322982349815808",
    "tw_src_url_id": "959322982349815808",
    "tw_src_auth": "chriswolfvision",
    "tw_text": "New work by FAIR: dense pose estimation in RGB images, including a new dataset based on COCO with 50k images. Allows not only recognition but also synthesis applications. https://arxiv.org/abs/1802.00434 , http://densepose.org/  pic.twitter.com/PWvjozYQ8w",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1802.00434",
      "http://densepose.org/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/959214802810822656",
    "tw_src_url_id": "959214802810822656",
    "tw_src_auth": "arxiv_org",
    "tw_text": "FastGCN: Fast Learning with Graph Convolutional Networks via Importance Sampling. http://arxiv.org/abs/1801.10247  pic.twitter.com/00QgtImK5Z",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1801.10247"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/nsaphra/status/959418036045406214",
    "tw_src_url_id": "959418036045406214",
    "tw_src_auth": "nsaphra",
    "tw_text": "A neat exploration from @boknilev et al. of how semantic and syntactic information is built from lower layers and new contextual information within neural mt models, building on their 2017 implicit morphology results. https://arxiv.org/pdf/1801.07772.pdf …",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/pdf/1801.07772.pdf"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/959428246650720256",
    "tw_src_url_id": "959428246650720256",
    "tw_src_auth": "kchonyc",
    "tw_text": "https://arxiv.org/abs/1802.00273  interesting piece by Jorg Tiedemann on multilingual NMT pic.twitter.com/pEejcUt8Dx",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1802.00273"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/marcgbellemare/status/959463090738925572",
    "tw_src_url_id": "959463090738925572",
    "tw_src_auth": "marcgbellemare",
    "tw_text": "Enjoyed reading \"Planning with Pixels in (Almost) Real-Time\" by @WilmerBandres . Catch it at AAAI next week! https://arxiv.org/abs/1801.03354 ",
    "date_logged": "Feb 2",
    "url_set": [
      "https://arxiv.org/abs/1801.03354"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/arxiv_org/status/959214802810822656",
    "tw_src_url_id": "959214802810822656",
    "tw_src_auth": "arxiv_org",
    "tw_text": "FastGCN: Fast Learning with Graph Convolutional Networks via Importance Sampling. http://arxiv.org/abs/1801.10247  pic.twitter.com/00QgtImK5Z",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1801.10247"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/alxndrkalinin/status/959455823817822210",
    "tw_src_url_id": "959455823817822210",
    "tw_src_auth": "alxndrkalinin",
    "tw_text": "#PyTorch implementation of @DeepMindAI's Visual Interaction Networks https://github.com/Mrgemy95/visual-interaction-networks-pytorch …\nBlog: https://deepmind.com/blog/neural-approach-relational-reasoning/ … pic.twitter.com/5nyEzkHOtD",
    "date_logged": "Feb 2",
    "url_set": [
      "https://github.com/Mrgemy95/visual-interaction-networks-pytorch",
      "https://deepmind.com/blog/neural-approach-relational-reasoning/"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/kchonyc/status/959526222513561600",
    "tw_src_url_id": "959526222513561600",
    "tw_src_auth": "kchonyc",
    "tw_text": "finally!! boundary-seeking GAN has been officially accepted. it's been a long journey. https://openreview.net/forum?id=rkTS8lZAb …, https://arxiv.org/abs/1702.08431 ",
    "date_logged": "Feb 2",
    "url_set": [
      "https://openreview.net/forum?id=rkTS8lZAb",
      "https://arxiv.org/abs/1702.08431"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/NataliaNeverova/status/959530358613176320",
    "tw_src_url_id": "959530358613176320",
    "tw_src_auth": "NataliaNeverova",
    "tw_text": "Meet DensePose! We introduce a new computer vision task of dense human pose estimation in the wild, which aims on mapping a RGB image of a person to 3D surface of the human body.\nFirst results are in http://arxiv.org/abs/1802.00434 , data and code are coming soon.\nhttp://densepose.org  pic.twitter.com/WDPVNpHkJk",
    "date_logged": "Feb 2",
    "url_set": [
      "http://arxiv.org/abs/1802.00434",
      "http://densepose.org"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/hardmaru/status/959654587354550273",
    "tw_src_url_id": "959654587354550273",
    "tw_src_auth": "hardmaru",
    "tw_text": "Here’s a TensorFlow implementation of Nested LSTMs: https://github.com/hannw/nlstm  https://twitter.com/evolvingstuff/status/958910029700222978 …",
    "date_logged": "Feb 3",
    "url_set": [
      "https://github.com/hannw/nlstm",
      "https://twitter.com/evolvingstuff/status/958910029700222978"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/GlockerBen/status/959701610640396288",
    "tw_src_url_id": "959701610640396288",
    "tw_src_auth": "GlockerBen",
    "tw_text": "Incorporating shape constraints into CNNs for medical image segmentation. Very nice work by @ozanoktay_ from @BioMedIAICL now published in @IEEE_TMI and freely available as open access, of course. http://ieeexplore.ieee.org/document/8051114 … https://twitter.com/ozanoktay_/status/867419829300600832 …",
    "date_logged": "Feb 3",
    "url_set": [
      "http://ieeexplore.ieee.org/document/8051114",
      "https://twitter.com/ozanoktay_/status/867419829300600832"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/sleepinyourhat/status/960153815591915520",
    "tw_src_url_id": "960153815591915520",
    "tw_src_auth": "sleepinyourhat",
    "tw_text": "Here's an older version. Update coming soonish! https://arxiv.org/abs/1709.01121 ",
    "date_logged": "7h",
    "url_set": [
      "https://arxiv.org/abs/1709.01121"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/StatMLPapers/status/951627913190957061",
    "tw_src_url_id": "951627913190957061",
    "tw_src_auth": "StatMLPapers",
    "tw_text": "A guide to convolution arithmetic for deep learning. (arXiv:1603.07285v2 [stat.ML] UPDATED) http://ift.tt/1SinXNz ",
    "date_logged": "5h",
    "url_set": [
      "http://ift.tt/1SinXNz"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/dchaplot/status/960221697461932032",
    "tw_src_url_id": "960221697461932032",
    "tw_src_auth": "dchaplot",
    "tw_text": "... and Knowledge-based Word Sense Disambiguation using Topic Models\nTue, Feb 6, 10.15am,  Newberry/Asco, #AAAI2018\nhttps://arxiv.org/abs/1801.01900   \nState-of-the-art unsupervised WSD system\n(with @rsalakhu) (2/2) pic.twitter.com/EWwNVLVmfq",
    "date_logged": "3h",
    "url_set": [
      "https://arxiv.org/abs/1801.01900"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/b_niranjan/status/959819885063831554",
    "tw_src_url_id": "959819885063831554",
    "tw_src_auth": "b_niranjan",
    "tw_text": "#NLProc'ers attending #AAAI2018, come see @stonybrooknlp's Noah Weber talk about our work on Tensor-based compositions for Event Representations (https://arxiv.org/abs/1711.07611   ). Room: Fulton When: Sun 11:30 -12:30.",
    "date_logged": "3h",
    "url_set": [
      "https://arxiv.org/abs/1711.07611"
    ]
  },
  {
    "tw_src_url": "https://twitter.com/JAIR_Editor/status/800537538431778816",
    "tw_src_url_id": "800537538431778816",
    "tw_src_auth": "JAIR_Editor",
    "tw_text": "New Article: A Primer on Neural Network Models for Natural Language Processing. http://bit.ly/2gtxiIz ",
    "date_logged": "2h",
    "url_set": [
      "http://bit.ly/2gtxiIz"
    ]
  }
]
```