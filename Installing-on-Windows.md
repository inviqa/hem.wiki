# Installing on Windows

The recommended method for installing ruby on windows is using RubyInstaller from http://rubyinstaller.org/downloads. The 1.9.3 installer will provide the best backwards compatibility for older projects. You will also need to install the DevKit which is available on the same page as the installer. Be sure to get the correct DevKit for 1.9.3.

Detailed instructions for the devkit are available here: https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#wiki-installation-instructions

## Additional windows requirements

Unfortunately windows is a tricky platform to deal with when it comes to utilizing the kind of tools necessary for our day to day tasks. Hobo has been thoroughly tested on windows but requires some key things to work properly:

- You must have git bash installed (http://git-scm.com/downloads)
- You must select "Use git and unix tools everywhere" in the git bash setup
- Ideally you should have ssh-agent running to minimize git password prompts
- You must have your user.name and user.email git config set
- Ideally you will have PHP installed, available on the PATH and capable of running composer

For the most important of these aspects you can use `hobo system check` to see if your setup needs anything.

## Install the hobo gem

Once ruby is installed you can install hobo by executing the following command:

```
gem install hobo-inviqa
```

This will provide you with a `hobo` command executable from anywhere on your system.
