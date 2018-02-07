Finally made a Python module, qu⠶arx⠶[inf](https://github.com/qu-arx/arx-inf), to write tweets in a standard format for naiveoculus (but this needn't be restricted to that bot)

- used pathlib (so nice!) and typed Python (also nice!) and wrote unit tests for everything
- used something close to Kenneth Reitz's preferred style for [tests](https://github.com/kennethreitz/samplemod/blob/master/tests/test_basic.py), but couldn't get relative import with `.context` in the tests so just ended up [removing the `.`]()? but it still stayed relative? this is being called by `__main__` and I don't plan on using this interactively (I don't think) so... 😕 no problem for now
  - this style really benefits from pathlib as opposed to huge `os.path` monstrosities