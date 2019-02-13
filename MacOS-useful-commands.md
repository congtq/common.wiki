```sh
# MacOS: 10.14.3
# Timestamp: 2019-02-13 11:30 UTC+7

# Bash
touch ~/.bash_profile
touch ~/.bashrc
(cat <<- TEMP_BASH_HERE_DOCUMENT
if [ -r ~/.bashrc ]; then
   source ~/.bashrc
fi
TEMP_BASH_HERE_DOCUMENT
) >> ~/.bash_profile
clear && cat ~/.bash_profile
clear && cat ~/.bashrc

# Homebrew
# https://docs.brew.sh/Installation
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# search homebrew package
brew search "/java/"

# Google Chrome
clear && brew search "/chrome/"
brew cask install google-chrome

# Firefox
clear && brew search "/firefox/"
brew cask install firefox

# Thunderbird
clear && brew search "/thunderbird/"
brew cask install thunderbird

# Java 8
clear && brew search "/java/"
brew cask install java8
which java javac
java -version
javac -version

# NodeJS
clear && brew search "/node/"
brew install node
which node
node -v
npm -v

# Yarn
clear && brew search "/yarn/"
brew install yarn
which yarn
yarn -v

# Mattermost
clear && brew search "/mattermost/"
brew cask install mattermost
```