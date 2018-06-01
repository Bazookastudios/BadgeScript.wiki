# 1. What you'll need
These prerequisites need to be installed on your system only once
> Homebrew

> Homebrew: rbenv

> Homebrew: ruby-build

> Homebrew: fastlane

> rbenv: 2.4.1

> fastlane: badge

# 2. Steps to install prerequisites
> /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

> xcode-select --install

> ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
> brew update

> brew install openssl

> brew install rbenv

> brew install ruby-build

> rbenv init

> RUBY_CONFIGURE_OPTS="--with-lib-dir=$(brew --prefix openssl)/lib --with-include-dir=$(brew --prefix openssl)/include" rbenv install 2.4.1

> rbenv global 2.4.1


Add following lines to $HOME/.bash_profile, this way the system ruby is masked:
> export PATH="$HOME/.rbenv/bin:/usr/local/opt/openssl/bin:$PATH"

> eval "$(rbenv init -)"

**Reboot your machine**

> gem update

> gem install fastlane

> fastlane add_plugin badge