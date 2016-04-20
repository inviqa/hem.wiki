Hem can be installed on recent OSX releases.

You will need to have [Homebrew](http://brew.sh/) installed beforehand.

```
brew update
brew cask install inviqa/tools/hem
```

## After installation

After installation, follow [Adding Ruby and Hem installed Gems to the path](https://github.com/inviqa/hem/wiki/Adding-Ruby-and-Hem-installed-Gems-to-the-path)

## Upgrading

Homebrew Cask sadly doesn't have an upgrade command, but you can just upgrade by running the install command again:

```
brew update
brew cask install inviqa/tools/hem
```

## System prerequisites

Hem is a self-contained install for it's language-specific requirements, however
additional tools need to be available, which should be installed separately.

Tools that need to be on the path:

- homebrew
- ssh
- tar
- git
- **[vagrant (1.5.0+)](http://www.vagrantup.com/downloads.html)**
