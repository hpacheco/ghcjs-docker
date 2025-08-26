FROM ubuntu:16.04
MAINTAINER Hugo Pacheco <hpacheco@gmail.com>

# install essential packages
RUN apt-get update
RUN apt-get -qqy install curl python3 locales build-essential autoconf git zlib1g-dev libgmp-dev freeglut3-dev libtinfo-dev wget vim unzip
RUN curl -sL https://deb.nodesource.com/setup_6.x | bash -
RUN apt-get -qqy install -y nodejs

#configure locale
RUN echo "LANG=pt_PT.UTF-8" > /etc/default/locale
RUN echo "pt_PT.UTF-8 UTF-8" > /etc/locale.gen
RUN /usr/sbin/locale-gen
ENV LANG pt_PT.UTF-8
ENV LC_ALL C.UTF-8

#configure path
ENV HOME /home
ENV PATH /home/.cabal/bin:/home/ghcjs/.cabal-sandbox/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
RUN echo "export PATH=/home/.cabal/bin/:/home/ghcjs/.cabal-sandbox/bin:$PATH" >> /root/.profile
RUN . /root/.profile

## Haskell environment
RUN echo 'deb http://ppa.launchpad.net/hvr/ghc/ubuntu xenial main' > \
      /etc/apt/sources.list.d/ghc.list && \
    apt-key adv --keyserver keyserver.ubuntu.com --recv-keys F6F88286 && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
      cabal-install-2.4 \
      ghc-8.4.2   \
      happy-1.19.5 \
      alex-3.1.7 \
      zlib1g-dev \
      libtinfo-dev \
      libsqlite3-0 \
      libsqlite3-dev \
      ca-certificates \
      build-essential \
      libgmp-dev \
      autoconf \
      automake \
      curl \
      g++ \
      python3 \
      git
ENV PATH /root/.cabal/bin:/root/.local/bin:/opt/cabal/bin:/opt/ghc/8.4.2/bin:/opt/happy/1.19.5/bin:/opt/alex/3.1.7/bin:$PATH

#install GHCJS
WORKDIR $HOME
RUN git clone https://github.com/ghcjs/ghcjs.git
WORKDIR $HOME/ghcjs
RUN git checkout ghc-8.4
RUN git submodule update --init --recursive
RUN ./utils/makePackages.sh -j8
RUN ./utils/makeSandbox.sh -j8
RUN cabal update
ADD ghc.config cabal.config
RUN cabal install --disable-documentation
RUN rm cabal.config
RUN ghcjs-boot -s ./lib/boot
RUN find . -not \( -name 'cabal.sandbox.config' -or -name '.cabal-sandbox' -or -path './.cabal-sandbox/*' \) -delete

# install GHCJS extra packages
WORKDIR $HOME
ADD ghcjs.config cabal.config

RUN cabal install --ghcjs ghcjs-base --disable-documentation
RUN cabal install --ghcjs ghcjs-dom-jsffi ghcjs-dom --disable-documentation






