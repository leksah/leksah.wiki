cabal install gtk2hs-buildtools cabal-meta darcs
  git clone https://github.com/leksah/leksah.git
  cd leksah
  git submodule update --init --recursive
  cabal-meta install

You can run the server separately with (good for debugging):
  leksah-server --server
Otherwise the server starts when leksah is started.

Both leksah and leksah-server can be made to output more logging with
  leksah --verbosity=DEBUG