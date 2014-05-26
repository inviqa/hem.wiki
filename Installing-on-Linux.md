Hobo is written in ruby and is distributed via rubygems so these must be installed prior to installing hobo. If you already have ruby installed with one of the methods below, please skip to [Install the hobo gem](#install-the-hobo-gem)

While many distributions of linux ship with ruby by default we do not recommend using your system ruby install. Installing gems requires elevated privileges and only one version is easily supported.

The preferred method to use ruby is to use rbenv. You can install rbenv with the following command:

```
curl https://raw.github.com/fesplugas/rbenv-installer/master/bin/rbenv-installer | bash
```

Once installed, execute the following:

```
rbenv install 1.9.3-p545
rbenv global 1.9.3
```
## System prerequisites

Hobo is a thin wrapper over our commonly used tools and as such they still need to be available. Most linux distributions come with many of these by default and the ruby related commands (ruby, gem & bundler) should be taken care of by the rbenv install but you should double check they available to be sure. Specific distribution instructions are beyond the scope of this guide.

Tools that need to be on the path:

- ssh
- tar
- git
- ruby
- gem
- bundler (rubygem)
- [vagrant (1.3.5+)](http://www.vagrantup.com/downloads.html)

## Install the hobo gem

Once ruby is installed you can install hobo by executing the following command:

```
gem install hobo-inviqa
```

This will provide you with a `hobo` command executable from anywhere on your system.