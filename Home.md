## Setup Ruby on MacOS

* Make sure XCode tools are installed:

        xcode-select --install

* Install [Homebrew](http://brew.sh/)

        brew install rbenv ruby-build
        echo 'eval "$(rbenv init -)"' >> ~/.bashrc
        brew install libpqxx

* Install Ruby and Bundler

        rbenv install 2.3.0
        rbenv global 2.3.0
        gem install bundle

## Setup PwSafe

        git clone https://github.com/workflo/pwsafe.git
        cd pwsafe
        bundle install
        rake db:create
        rake db:migrate
        rails s
