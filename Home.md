== Setup on MacOS

* Install [Homebrew](http://brew.sh/)

    xcode-select --install
    brew install rbenv ruby-build
    echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    rbenv install 2.3.0
    rbenv global 2.3.0
    gem install bundler
