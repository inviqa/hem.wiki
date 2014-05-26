# Installing on OSX

Hobo is written in ruby and is distributed via rubygems so these must be installed prior to installing hobo. If you already have ruby installed with one of the methods below, please skip to [Install the hobo gem](#install-the-hobo-gem)

OSX ships with ruby but there are a few a reasons why we do not recommend its use. Firstly, hobo needs to install and manage gems which requires elevated privileges for the OSX ruby. OSX 10.9 also ships with a version of ruby that is compiled with flags incompatible with XCode 5.1+; this causes native gem builds to fail with invalid compiler flag errors.

The preferred method to use ruby is to use rbenv installed via homebrew. [Follow this guide](http://blog.zerosharp.com/installing-ruby-with-homebrew-and-rbenv-on-mac-os-x-mountain-lion/) to install homebrew & rbenv. If you already have homebrew installed you can skip to the "Install rbenv" section.

Once installed, execute the following:

```
rbenv install 2.1.1
rbenv global 2.1.1
```

# Install the hobo gem

Once ruby is installed you can install hobo by executing the following command:

```
gem install hobo-inviqa
```

This will provide you with a `hobo` command executable from anywhere on your system.