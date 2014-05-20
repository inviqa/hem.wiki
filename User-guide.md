# Introduction
## What is hobo?

Hobo is a multipurpose command line tool to help developers at Inviqa with day to day tasks. These include setting up new projects, ensuring development machines are configured correctly, starting, stopping and connecting to virtual machines and storing or retrieving project assets. The tool seeks to eliminate common problems by automating workarounds or bugfixes or by providing advice and feedback channels where this is not possible. The automation aspect of the tool also means that developers using it are all doing things the same way so project configurations and tooling are more consistent.

## How do I install hobo?

### System prerequisites

Hobo is a thin wrapper over our commonly used tools and as such they still need to be available. The following commands should be available before installing hobo on any platform. OSX and most linux distributions come with many of these by default but windows requires extra steps to ensure they're present. Please see the [windows](#windows) section for more details.

Here is a list of the tools that need to be on the path:

- ssh
- tar
- git
- ruby
- rubygems
- bundler (rubygem)
- vagrant (1.3.5+)

### Install ruby

Hobo is written in ruby and is distributed via rubygems so these must be installed prior to installing hobo. If you already have ruby installed with one of the methods below, please skip to [Install the hobo gem](#install-the-hobo-gem)

#### OSX / Linux

While OSX and many distributions of linux ship with ruby by default we do not recommend using your system ruby install. Installing gems requires elevated privileges and only one version is easily supported.

The preferred method to use ruby is to use rbenv. You can install rbenv with the following command:

```
curl https://raw.github.com/fesplugas/rbenv-installer/master/bin/rbenv-installer | bash
```

Once installed, execute the following:

```
rbenv install 1.9.3-p545
rbenv global 1.9.3
```

Skip to [Install the hobo gem](#install-the-hobo-gem)

#### Windows

The recommended method for installing ruby on windows is using RubyInstaller from http://rubyinstaller.org/downloads. The 1.9.3 installer will provide the best backwards compatibility for older projects. You will also need to install the DevKit which is available on the same page as the installer. Be sure to get the correct DevKit for 1.9.3.

Detailed instructions for the devkit are available here: https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#wiki-installation-instructions

### Additional windows requirements

Unfortunately windows is a tricky platform to deal with when it comes to utilizing the kind of tools necessary for our day to day tasks. Hobo has been thoroughly tested on windows but requires some key things to work properly:

- You must have git bash installed (http://git-scm.com/downloads)
- You must select "Use git and unix tools everywhere" in the git bash setup
- Ideally you should have ssh-agent running to minimize git password prompts
- You must have your user.name and user.email git config set
- Ideally you will have PHP installed, available on the PATH and capable of running composer

For the most important of these aspects you can use `hobo system check` to see if your setup needs anything.

### Install the hobo gem

Once ruby is installed you can install hobo by executing the following command:

```
gem install hobo-inviqa
```

This will provide you with a `hobo` command executable from anywhere on your system.

## I just want to try it out...

Have a look at the [HOWTO](#howto) section.

# Project templates with `hobo seed`

## Creating a new project

The commands to handle project creation are all under the `seed` namespace of hobo. At the time of writing, there is only one command available: `plant`.

When you plant a project seed you must provide two values:

 - Repository URL
 - Seed name

The repository URL is the URL of your project repository. Hobo only supports git.

The seed name is the name or location of the seed you wish to base your project on. If the seed name looks like a local path then hobo will try to clone the seed from that path. If it does not, hobo will prepend 'hobo-seed-' to the value you specify and attempt to clone it from the Inviqa github repository by that name.

For example:
```
hobo seed plant my-project
```

This will interactively prompt you for the two necessary parameters. Providing empty values to these prompts will cause hobo to use the defaults shown in square brackets.

You can also specify these parameters on the commmand line with the --git-url and --seed options.

```
hobo seed plant my-project --git-url=http://some.custom.url/my-project" --seed="./custom-local-seed"
```

This will attempt to create the project using the seed in the "customer-local-seed" directory located in the current directory.

Once your project seed has been planted hobo will also make the first commit with all of your project files and configure the project origin in git.

## Creating a new seed
Hobo seeds are just git repositories so you can simply create a new git repository and point to it with the "Seed name" parameter when running `hobo seed plant`.

While developing the seed locally you can use the relative or absolute pathname to the seed but you must ensure that you have committed any changes to ensure that they are used when you plant the seed. Hobo utilizies `git clone` and `git pull` to clone and update a cache of the seeds

## Under the hood

During the `plant` process, hobo will perform the following steps:

 - Clone or update the seed repository
 - Export the seed repository to your project directory
 - Initialize and update any submodules the seed uses
 - Export the submmodules to your project directory
 - Execute the "seedinit.rb" file contained in the seed if there is one
 - Perform placeholder string replacements on the exported files
 - Initialize a git repository in the project directory
 - Add all files & make an initial commit
 - Configure the git remote "origin"

### Seed cache

So that the seeds are not re-downloaded every time that you use them they are locally cached to ~/.hobo/seeds. This cache is a bare clone so it does not have a working tree. If you wish to inspect the working tree of a local seed cache, the easiest way is to clone the cached folder:

```
git clone ~/.hobo/seeds/default/ hobo-seed-default
```

The above command will clone the cache for the `default` seed to the "hobo-seed-default" folder in the current directory.

### seedinit.rb

The seedinit.rb file is executed during the seed plant process after the seed and any submodules are exported but before placeholder replacements. This file allows seeds to implement custom logic. As an example, the magento seed uses this file to download the magento sample data as part of the seed plantation process.

### Placeholder replacements

When hobo plants a project seed, it builds a configuration hash that contains any parameters passed in as well as opinionated defaults for things like hostname, vm ip and S3 asset bucket name.

The structure of this config is as follows:

<ul>
  <li>name</li>
  <li>git_url</li>
  <li>hostname</li>
  <li>vm_ip</li>
  <li>asset_bucket</li>
  <li>seed
    <ul>
      <li>name</li>
      <li>url</li>
      <li>version</li>
    </ul>
  </li>
</ul>

Any of these values can be referenced in files as `{{variable_name}}`. For nested structures, a dot is used to separate, e.g. `{{seed.name}}`.

 The entire file tree is searched and replacements performed for these variables.

# Starting, stopping and connecting to VMs with `hobo vm`

The `hobo vm` commands have been written to assist with starting, stopping and connecting to your VMs.

The `hobo vm` commands are "project" commands. This means that you must be within a project folder in order to run them. See [Project directory detection](#project-directory-detection) for more on how this works.

## Starting a VM

Within a project folder you can start a VM with all dependencies handled by running the following command:

```
hobo vm up
```

This command will attempt the following:

- Install gems if a Gemfile is present
- Fetch composer.phar if composer.json is present
- Install composer dependencies if composer.json is present
- Install chef cookbooks if a Cheffile is present
- Download project assets (database dump / images etc)
- Start the VM (without provision)
- Provision the VM
- Apply project assets

The project asset tasks will only execute if you have both configured your AWS credentials and your project has been configured with an S3 bucket. See [Asset synchonisation](#hobo-assets-asset-synchronisation) for more information.

## Stopping a VM

You can stop a VM from anywhere within your project folder by executing the following command:

```
hobo vm stop
```

This will suspend the VM. If you wish to destroy the VM...

## Destroying a VM

You can destroy a VM by executing the following command:

```
hobo vm destroy
```

## Rebuilding a VM

Sometimes you will need to completely rebuild the VM. You can do this easily with hobo using:

```
hobo vm rebuild
```

## Connecting to services in the VM

### SSH
Opens an SSH session on the VM:

```
hobo vm ssh
```

You can also pipe content through SSH and execute arbitrary commands as with he real SSH command:

```
echo "This is a test `hostname`" | hobo vm ssh -- sed -e 's/$/`hostname`'
```

Please note that this command piping feature is experimental and may have buggy escaping.

### MySQL
Opens a MySQL CLI session on the VM:
```
hobo vm mysql
```

You can also pipe SQL directly in to this command as if it were mysql:

```
echo "SHOW DATABASES" | hobo vm mysql
```

# Asset synchronisation using `hobo assets`

Hobo assets functionality allows projects to store, share and retrieve project related asset files. Asset files are things like database dumps, images and any other files that may need to be shared that are not suitable for Github. Please note that sensitive data ___should not___ be stored using the assets mechanism. This includes customer data in database dumps so please ensure that this information is stripped from a dump before it is uploaded.

Hobo asset sync utilizes Amazon S3 as a storage and retrieval mechanism via the API. Because of this fact, you will need an account on Inviqa AWS and you will need to configure hobo with your API credentials.

If you need a login, please contact mike@inviqa.com or  internalsupport@inviqa.com.

You can configure hobo with your credentials with the `hobo host config` command.

Your project will also need to have had an S3 bucket created for it. Please see the [S3 access control](#s3-access-control) section for more information.

## Downloading assets

In order to download project assets from anywhere within the project directory (once your AWS credentials are configured) you can do so with the following command:

```
hobo assets download
```

This will download all assets to tools/assets/development for the development environment. If you wish to download a different set of assets, you can do so by specifying the --env option.

```
hobo assets download --env=uat
```

This will download all assets to tools/assets/uat.

Note that the UAT environment must have assets in a folder called 'uat' in the S3 bucket for this to work. Specifying an invalid env will result in an error.

## Uploading assets

Assets can be uploaded with the following command:

```
hobo assets upload
```

This will sychronize all assets from tools/assets/development to the 'development' folder in the S3 bucket. If the S3 bucket contains files that are not present in the tools/assets/development folder, they will be removed from S3 without warning.

As with downloading, you can specify the environment for asset uploading by passing the --env option.

```
hobo assets upload --env=uat
```

This will upload the contents of tools/assets/uat to the 'uat' folder on S3.

## Applying assets

You can apply assets with the following command:

```
hobo assets apply
```

This will scan assets in the tools/assets/development folder for recognized filename patterns and run the relevant applicator for them.

As with the other asset commands, --env can be used to apply assets from another environment. Please note that by default the vm:up task will apply assets from the development environment and there is presently no way to override the environment. As such applying assets from other environments to your development VM is presently not recommended.

```
hobo assets apply --env=uat
```

## Under the hood

### S3 access control

Hobo expects your project to have its own S3 bucket. Access control is managed using IAM with the following strategy:

- Each project has its own bucket
- Each project has its own group
- The project group grants access only to the project bucket
- Users are added to the project group as required

This scheme means that support can easily delete a user from the AWS account to revoke all asset access. It also allows for client access to assets by means of a client account for AWS. If necessary, clients can be added to a read-only group for the project to prevent any potential mishaps or abuse.

### S3 troubleshooting

New buckets usually require at least 30 minutes for DNS propagation.
When running `hobo assets upload` against a fresh bucket, you might encounter the following error message:
```ruby
(AWS::S3::Errors::TemporaryRedirect) Please re-send this request to the specified temporary endpoint. Continue to use the original request endpoint for future requests.
```
This might be caused by regional config distribution. Simply waiting ~1.5-2 hours normally fixes it.

### Synchronisation

Hobo supports synchronisation both from remote to local and local to remote. It does not support remote to remote so if this is required you'll need to download the assets locally first.

The synchronisation mechanism is very simple. All files within the assets folder (tools/assets/development for the development environment) will be md5-summed and the filenames / hashes compared against those remotely. S3 exposes the md5sum of a file as its etag. A delta is then created containing files to add and files to remove. The S3 synchonisation code simply iterates these deltas to download, upload or delete files as necessary.

At the time of writing there are no prompts or checks for deleting asset files. This may change in the future to prevent accidents.

### Asset application

Hobo knows how to apply some assets based on some filename hints.

Files called something.anythinghere.sql.gz will be treated as mysql dumps. Everything up to the first '.' will be taken as the database name. Everything else is ignored so you may include version strings or such. Hobo blindly applies all asset files matching this patterns so at the time of writing it is not possible to store multiple versions of a database in the assets mechanism.

When applying an SQL dump, hobo will check to see if the database exists. If it does, it is assumed that the file has already been applied and application will be skipped.

Files named something.files.tgz (or .tar.gz or .tar.bz2) will be treated as tarballs containing files to be extracted to the project root. Any file archives should include all directory structure required so, for example, if your archive contains a bunch of images that need to reside at public/uploads/images then this must be the path that they have inside the archive. At the time of writing it is not possible to tell hobo where to extract an archive (they're all extracted to project root).
File archives do not have any re-application checks and will be re-extracted every time they are applied.

### Registering a new asset applicator

If you have need of a custom asset applicator (or wish to override the defaults) you can do so by registering your asset applicator with the `Hobo.asset_applicators.register` method in your Hobofile. An example of such follows:

```ruby
Hobo.asset_applicators.register /.*\.zip/ do |file|
  Dir.chdir Hobo.project_path do
    shell 'unzip', file.shellescape
  end
end
```

This asset applicator will automatically unzip any file ending with '.zip' in the assets folder when assets are applied.

# Installing project dependencies with `hobo deps`

The deps tasks are simple tasks to install project dependencies from tools like librarian-chef, composer and bundler.

Since they are very thin wrappers around the normal commands to perform such tasks they are hidden in the normal hobo command list. However, the commands can still be invoked:

```
hobo deps gems
```

## Composer

Of special note is the composer dependency installer. This is because it will first attempt to leverage your host php installation if you have one to install the dependencies. If that fails or PHP is not available on the host it will retry using PHP in the VM.

Executing composer on the host has the benefit of being able to utilize the composer cache across VM rebuilds but requires that the host PHP install be correctly configured for PHP.

# Fetching common tools using `hobo tools`

The `hobo tools` commands fetch common tools to make them available for the project. At the time of writing, only composer is implemented but n98magerun will be implemented for the hobo magento seed.

# System related tasks - `hobo system`

The `hobo system` tasks are present to provide assistance and additional tooling for host machine configuration.

## Checking system configuration

You can check key aspects of the configuration of your system with the following command:

```
hobo system check
```

This command will run a suite of tests and highlight any potential problem areas. Advice is given on steps to remedy if a problem is encountered.

## Installing shell completions

As hobo is a cli tool designed to make developers lives easier shell completions are essential. At the time of writing only Fish completions have been implemented. PRs are welcome for your shell of choice, especially Bash or ZSH.

To install fish shell completions:

```
hobo system completions install --fish
```

This should make completions available immediately. Hobo completions are cached based on directory name under /tmp/fish_hobo_completion_cache/ because they're generated utilizing the same mechanisms as the help formatter and a small but noticeable
delay will be encountered when this happpens.

Completions are cached based on directory as each project may have a different set of tasks but the cache is not smart enough to use the same cache for different directories in the project (yet).

# Configureing hobo - `hobo config` 

Hobo needs very little manual configuration but for what information is required this command exists.

At the moment only AWS credentials are configurable here. These are required to plant a magento seed or utilize project asset functionality. If you have the variables set in your ENV for the AWS cli client (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_TOKEN) then hobo will try to use those if you don't have any specifically configured for hobo.

```
hobo config
```

This command will interactively prompt you for configuration. Leaving a response blank will use the default shown in square brackets.

# Misc

## Project directory detection

Hobo will attempt to automatically determine the root of your project folder structure. It does so by attempting to locate some files in common locations. It will traverse up the directory tree searching for these files until it either finds one or hits the root folder of the filesystem.

The files searched for are:
- Hobofile
- tools/hobo
- tools/vagrant/Vagrantfile

If your project does not have any of these files, create an empty file called "Hobofile" at the root of your project.


# HOWTO

## Create a new project with hobo

```
hobo seed plant my-super-project
```

## Make sure hobo knows where the project root is

Add a file called 'Hobofile' to the root of your project and add it to git.

## Configure an existing project for asset synchronization

Per project configuration is expected to be in tools/hobo/config.yaml.

The asset synchronization will look at the 'asset_bucket' key in the root config to determine which S3 bucket to use. This bucket must be created in S3 along with the appropriate group policy and the name of the bucket set in this key. e.g.

```
---
:asset_bucket: inviqa-assets-redbull
```

The S3 bucket name should match that of the project for discovery and admin reasons.

## Configure an existing project for `hobo vm mysql` support

By default hobo will assume that the VM has been configured to allow passwordless mysql login. If this is not the case, as is likely for 99% of existing projects then you must specify the username / password in tools/hobo/config.yaml.

If the username is root it can be omitted as this is the default.

```
---
:mysql:
  :password: my-root-password
```

## Add a task to hobo for my project

Hobo was designed with project extensibility in mind. As such it is trivial to add new commands to your project. See the [Hobofile DSL](#) page for more detailed information on the DSL in use.

An example task in the project Hobofile:

```
desc "My project"
namespace :myproject do
  desc "My task"
  task :mytask do
    puts "Do some stuff"
  end
end
```

This task will now appear in the hobo command list and can be invoked as follows:

```
hobo myproject mytask
```

Top level tasks are also support.

Please note that tasks must have a description to appear in the hobo command list output. If you do not see your command, try `hobo --all`.

## Replace an existing task in hobo

Sometimes it is necessary to override built-in hobo behaviour.
This is easily accomplished using 'repalce' in the Hobofile.

```
replace 'deps:composer' do
  Hobo.ui.warning "Didn't want composer deps anyway"
end
```

This will cause the message to be displayed whenever the "deps:composer" task is invoked. This includes from the command line with `hobo deps composer` or as part of a dependency chain (i.e. during `hobo vm up`).

## Run a task before / after an existing task

Adding project specific tasks to existing hobo tasks is trivial...

```
before 'deps:composer' do
  puts 'Yay! Getting some composer deps!'
end

after 'deps:commands' do
  puts 'Yay! Got some composer deps!'
end
```

Unfortunately the capistrano style `before 'deps:composer', 'some:other:task'` syntax is not supported at this time.

# HALP!

## Hobo doesn't detect my Vagrantfile / Cheffile / Gemfile

Make sure the files in question are at least staged in the git index; that is to say `git status` should not show them as 'Untracked files'.

For speed reasons hobo uses git ls-files which means that git must at least know about the files before hobo will locate them.

## Something pretty funky is going on. How to get more info?

If hobo is misbehaving or you need more information to diagnose a problem, hobo will happily spew debug information at you with the `--debug` flag.

```
hobo vm up --debug
```

Debug output is both sent to terminal and to /tmp/hobo_debug.log.

In the event of an error, error details will be stored in /tmp/hobo_error.log.

If you report an issue with hobo, we'll probably ask you for either or both of these files.

## Bundler issues

Hobo 0.0.10-rc10 requires Bundler 1.5.2+. Using a system-wide different version (e.g. 1.6.2) might generate some issues, like not being able to install all necessary dependencies. 

The Bundler requirements might be loosen in a future release. As a temporary fix, you can install Bundler 1.5.3: 
```
gem uninstall bundler
gem install bundler -v 1.5.3
```

# Docs TODO
## Restructure docs to multiple pages
Docs were dumped in to a single page for ease of editing. Now that the guts of them are here we should split them up.

## User configuration using ~/.hobo/Hobofile
### Modifying configuration not otherwise exposed
### Adding system wide tasks
### Changing color scheme
### Extension by monkey patch

## Useful libs for project automators
The basic DSL is documented at [Hobofile DSL](#wiki-hobofile-dsl) but supporting libraries are not (S3Sync, HostCheck, Hobo::Ui etc).