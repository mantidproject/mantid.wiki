1. Install Xcode from AppStore
2. Install Xcode command line tools 

    ```xcode-select --install```

3. Install home-brew package manager

    ```ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"```

4. Add the necessary 'taps'

```
brew tap homebrew/science
brew tap mantidproject/mantid
brew tap caskroom/cask
brew tap cartr/qt4
brew tap-pin cartr/qt4
``` 
5. Install the necessary dependencies in the right sequence

```
brew cask install mactex
brew install openssl
```