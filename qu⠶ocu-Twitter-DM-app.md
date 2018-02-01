- nice motivating example is the very simple replication of the recent NYT Twitter analysis - see [blog post](https://rinzewind.org/blog-en/2018/replicating-the-new-york-times-bot-twitter-analysis-with-r-and-python.html) describing the code ([via](https://github.com/qu-reeds/edu-log/wiki/18%E2%A0%B6Jan#28))
  - uses `import twitter` not `tweepy`
  - handles secrets by making a python file `config.py` and adding it to the `.gitignore`

- [this intro to `tweepy`](https://www.pythoncentral.io/introduction-to-tweepy-twitter-for-python/) notes that to access DMs you need to allow read/write/access DMs [default = read/write] in the _Permissions_ tab of the app management console (https://apps.twitter.com)
  - wait a few minutes before getting the tokens, apparently there's a lag while the page updates

> I thought you're supposed to use a special module to manage secrets (consumer API keys etc.) in Python since I've seen `import secrets` - it turns out this is a new module in Python 3.6 for _generating_ cryptographically secure OAuth tokens (i.e. server side, as opposed to being the client in this program)

- the NYT replication blog calls its secrets script `config.py` (as opposed to e.g. [this guide](https://scotch.io/tutorials/build-a-tweet-bot-with-python) which calls it `secrets.py`), which is better now that `secrets` is an actual module
  - note the [`.gitignore` file](https://github.com/rinze/nygraph_twitter/blob/master/.gitignore)

- Generating an access token gave an error, but on refreshing the page it had worked