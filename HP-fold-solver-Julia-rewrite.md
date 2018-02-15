- [HP solver](http://hpcuniversity.org/students/weeklyChallenge/57/)
- [via](http://biochemistri.es/post/104075339131/ants-snakes-and-the-hydrophobic-polar-model)
- [`src`](https://gist.github.com/lmmx/1a2415bff8b89a90a6980a359c6a677f)

- rewriting the above script, `folding.py` into Julia, to see what the speedup is
- for the string `HHPPHHPPHHPH` it takes 14 seconds [Python 2]
  - [growth is exponential as documented, stopped `HHPPHHHPPHHPH` after 45s]

- edit: actually just going straight to the actual problem
  - see: [The complexity of the puzzle game Net: rotating wires can drive you crazy](https://scholar.google.com/scholar?&q=The%20complexity%20of%20the%20puzzle%20game%20Net%3Arotating%20wires%20can%20drive%20you%20crazy)
  - [`src`](https://github.com/lmmx/netwalk)