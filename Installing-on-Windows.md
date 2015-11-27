The recommended method for installing ruby on windows is using RubyInstaller from http://rubyinstaller.org/downloads. The 1.9.3 installer will provide the best backwards compatibility for older projects. You will also need to install the DevKit which is available on the same page as the installer. Be sure to get the correct DevKit for 1.9.3.

Detailed instructions for the devkit are available here: https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#wiki-installation-instructions

## Additional windows requirements

Unfortunately windows is a tricky platform to deal with when it comes to utilizing the kind of tools necessary for our day to day tasks. Hem has been thoroughly tested on windows but requires some key things to work properly:

- You must have git bash installed (http://git-scm.com/downloads)
- You must select "Use git and unix tools everywhere" in the git bash setup
- You must also select "Checkout as-is, Commit as-is" when prompted by Git Bash setup
- Ideally you should have ssh-agent running to minimize git password prompts
- You must have your user.name and user.email git config set
- C:\Windows\System32\Drivers\etc\hosts must be writable by everyone until UAC support is implemented

For the most important of these aspects you can use `hem system check` to see if your setup needs anything.

## System prerequisites

Hem is a thin wrapper over our commonly used tools and as such they still need to be available. The following commands should be available before installing hem on windows. The ssh, tar and git commands should be provided by the Git bash installer and the ruby related commands (ruby, gem & bundle) by RubyInstaller. Vagrant will need to be installed too.

Here is a list of the tools that need to be on the path:

- ssh
- tar
- git
- ruby
- rubygems
- bundler (rubygem)
- [vagrant (1.5.0+)](http://www.vagrantup.com/downloads.html)

## Install the hem gem

Once ruby is installed you can install Hem by executing the following command:

```
gem install hem
```

This will provide you with a `hem` command executable from anywhere on your system.

## After installation

After installation, follow [Adding Ruby and Hem installed Gems to the path](https://github.com/inviqa/hem/wiki/Adding-Ruby-and-Hem-installed-Gems-to-the-path)