For the most up to date build instuctions see: [travis.yml](https://github.com/leksah/leksah/blob/master/.travis.yml)

Building:
```bash
cabal install gtk2hs-buildtools cabal-meta darcs
  git clone https://github.com/leksah/leksah.git
  cd leksah
  git submodule update --init --recursive
  cabal-meta install
```
Normally the server starts when leksah is started, but you can run the server separately with this command (good for debugging):
```bash
  leksah-server --server
```

Both leksah and leksah-server can be made to output more logging with
```bash
  leksah --verbosity=DEBUG
```
