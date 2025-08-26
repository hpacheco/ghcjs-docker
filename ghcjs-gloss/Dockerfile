FROM hugopacheco/ghcjs:8.4

WORKDIR /home

RUN git clone https://github.com/google/codeworld
RUN cabal install --ghcjs codeworld/codeworld-game-api/codeworld-game-api.cabal codeworld/codeworld-prediction/codeworld-prediction.cabal --disable-documentation && rm -rf codeworld

RUN git clone https://github.com/hpacheco/codeworld-api-gloss --depth=2
RUN cabal install --ghcjs codeworld-api-gloss/codeworld-api-gloss.cabal --disable-documentation && rm -rf codeworld-api-gloss

RUN git clone https://github.com/hpacheco/gloss-window
RUN cabal install --ghcjs gloss-window/gloss-window.cabal --disable-documentation && rm -rf gloss-window

