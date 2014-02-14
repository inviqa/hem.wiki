**Table of Contents**

- [Rake DSL examples](#rake-dsl-examples)
	- [Invoking a rake task in code](#invoking-a-rake-task-in-code)
- [Hobo augmentations](#hobo-augmentations)
	- [CLI related augmentations](#cli-related-augmentations)
		- [long_desc](#long_desc)
		- [option](#option)
		- [hidden](#hidden)
	- [Task related](#task-related)
		- [replace](#replace)
		- [before](#before)
		- [after](#after)
	- [Utility](#utility)
		- [shell](#shell)
		- [locate](#locate)

Hobo has been designed to easily allow project specific task creation by providing a DSL to be used in a project level "Hobofile". All tasks provided by Hobo are written in this same DSL so the full power of it is exposed to project task automators.

Since Hobo tasks are Rake tasks under the hood, all Rake DSL features are supported. In context, some may be more useful than others.

## Rake DSL examples

The most useful tools provided by the Rake DSL are the `desc`, `namespace` and `task` methods. Here is an example of all three in use:

```ruby
desc 'A namespace example'
namespace 'my-namespace' do

  desc 'A task example'
  task 'my-task' do
    puts 'do things'
  end

  task 'my-task-without-description' do
  end
end
```

In this example, we define a namespace called `my-namespace` with a description of 'A namespace example'. Hobo will use the namespace name to allow invocation from the command line and the description will be used in help text to describe the namespace.

Executing a namespace using the Hobo CLI (e.g. `hobo my-namespace`) will list all visible subtasks. By default, namespaces and tasks that do not have descriptions are hidden. These can be shown by passing the `--all` flag as such: `hobo my-namespace --all`.

In addition to the namespace, we have also defined a task called 'my-task' with a description of 'A task example'. This task can be invoked by executing `hobo my-namespace my-task`.

### Invoking a rake task in code
It is possible and in some cases necessary to invoke rake tasks in code. The current `before` and `after` implementations may require this for dependencies for example.

You can invoke a rake task as follows:

```ruby
Rake::Task['my-namespace:my-task'].invoke
```

## Hobo augmentations

Hobo augments the basic Rake DSL in several ways. These enhancements are grouped in to "cli related", "task management related" and "utility".

### CLI related augmentations

CLI related hobo augementations all assist with providing additional CLI related functionality centered around options and help.

#### long_desc
`long_desc` allows task automators to provide additional help for namespaces or tasks. When help for a task is invoked with `hobo my-namespace my-task --help` the `long_desc` content will be prepended to the help output.

##### Example
```ruby
namespace 'my-namespace' do
  long_desc "This is a long description\n\nWeeeeeee!"
  task 'my-task' do
    puts 'stuff'
  end
end
```

When `hobo my-namespace my-task --help` is executed, the help output looks as follows:

```
> hobo my-namespace my-task --help

This is a long description

Weeeeeee!

Usage:
  hobo my-namespace my-task [options]

Global options:
      --debug                  Enable debugging
      --ansi                   Enable / disable ansi output
      --log-level=LOG-LEVEL    Set log level
  -a, --all                    Show hidden commands
  -h, --help                   Display help
      --non-interactive        Run non-interactively. Defaults will be automatically used where possible.
  -v, --version                Print version information
```

#### option
`option` allows task automators to accept command line options to their rake tasks. The option parser in use is called slop (https://github.com/leejarvis/slop) and we are simply proxying to the `on` method on a slop instance. This means that all parameters valid for a slop option are valid for a Hobo option.

##### Example
```ruby
namespace 'my-namespace' do
  option '-t', '--test', 'Do some test things'
  option '-a=', '--arg=', 'Some arg'
  task 'my-task' do |task|
    puts "Test: #{task.opts[:test].to_s}"
    puts "Arg: #{task.opts[:arg]}"
  end
end
```

In this example, we define an option with both short `-t` and long `--test` options. This option does not accept arguments which means it will be presented to the task as a boolean flag. We also define the `-a` / `--arg` option which will accept an argument. This is indicated by the trailing '='.
Both options are available in the `task.opts` hash by their long option name.

Help for these options appears as so:

```
> hobo my-namespace my-task --help

... SNIP ...

Command options:
  -t, --test                   Do some test things
  -a, --arg=ARG                Some arg
```

Invoking the command:

```
> hobo my-namespace my-task -t --arg=test
Test: true
Arg: test
```

#### hidden
The `hidden` method simply tells Hobo that you wish to hide the following namespace or task even though it would normally be visible in help. This is useful for tasks for which you want to provide descriptions but are not generally useful.

##### Example
```ruby
desc 'A namespace'
hidden
namespace 'my-namespace' do
  desc 'A hidden task'
  hidden
  task 'my-hidden-task' do
  end

  desc 'A task'
  task 'my-task' do
  end
end
```

When invoking `hobo --help` the 'my-namespace' namespace will not appear in the command list. Equally when invoking `hobo my-namespace --help` the 'my-hidden-task' task will not be visible. Visibility is overridden with the '--all' flag so `hobo my-namespace --help --all` would show both the 'my-hidden-task' and 'my-task'  tasks.

### Task related

Task related augmentations provide additional functionality to manipulate rake tasks. These are generally useful where an existing task needs per-project or per-user customization.

#### replace

The `replace` method is to be used to entirely replace an existing task. As with all task related DSL methods you must use the 'namespace:task' notation to reference the task to replace. Nested namespaces are possible and accessible with the 'ns1:ns2:task' notation. `replace` should be used sparingly where the existing functionality is deeply embedded in an existing task but problematic or completely inadequate for some reason. Please do bear in mind that if you completely change the implementation, tasks that depend upon the one you're replacing may break.

##### Example
```ruby
namespace :ns do
  task :test do
    puts "test"
  end

  task :dependency do
    puts "dependency"
  end
end

replace 'ns:test' => [ 'ns:dependency' ] do
  puts "Completely replaced test"
end
```

In this example we're completely replacing the task 'test' in the 'ns' namespace with a custom block of code. The replace block can act just like a 'task' block so it is possible to define dependencies as normal. Since we're entirely replacing the old task, all old dependencies are cleared.

```
> hobo ns test
dependency
Completely replaced test
```

#### before

The `before` DSL method is implemented in the rake-hooks gem and is present to allow hooking custom functionality in before an existing task. Unfortunately it is not possible to use the capistrano style `before 'task', 'other_task'` style invocation although this enhancement is on the cards.

##### Example
```ruby
namespace :test do
  task :test do
    puts "test"
  end
end

before 'test:test' do
  puts "before"
end
```

In this example we're simply hooking up a custom block before the 'test:test' task.

```
> hobo test test
before
test
```

#### after
The `after` DSL method is implemented in the rake-hooks gem and is present to allow hooking custom functionality in after an existing task. Unfortunately it is not possible to use the capistrano style `after 'task', 'other_task'` style invocation although this enhancement is on the cards.

##### Example
```ruby
namespace :test do
  task :test do
    puts "test"
  end
end

after 'test:test' do
  puts "after"
end
```

In this example we're simply hooking up a custom block after the 'test:test' task.

```
> hobo test test
test
after
```

### Utility

Utility DSL methods are present to assist with common tasks. Unlike all of the other DSL enhancements they are designed for use inside tasks (though they will work outside too).

#### shell

The `shell` method is present to assist with running shell commands on the host machine. It handles non-zero exit codes, will automatically log command output to a file in case of error, can capture command output and stream command output to the terminal with optional line filtering and indenting. Output from the command sent to STDERR will automatically be coloured with the :error style defined by Hobo::Ui.

In the event of an error, `shell` will raise a `Hobo::ExternalCommandError` exception. If you do not catch this error, the top level error handler will handle graceful error reporting & logging for you.

##### Simple example
```ruby
namespace :test do
  task :test do
    puts shell "ls -l", :capture => true
  end
end
```

The above command simply runs `ls -l` and returns the captured output.

##### Realtime
```ruby
namespace :test do
  task :test do
    shell "ls -l && sleep 2 && ls -l", :realtime => true, :indent => 2
  end
end
```

The above will run `ls -l` twice with a 1 second sleep between to highlight the fact that output is in realtime and will indent output by two characters.

##### Line filtering
```ruby
namespace :test do
  task :test do
    shell "ls -l", :realtime => true, :indent => 2 do |line|
      next if line =~ /^d/
      line.reverse.strip
    end
  end
end
```

The above example will run `ls -l`, filter out lines starting with 'd' (i.e. directories) and reverse the line. While contrived, this example shows how you can easily implement both filtering and mangling.

##### Error handling

```ruby
namespace :test do
  task :test do
    shell "ls -l /this/directory/probably/doesnt/exist"
  end
end
```

Running this command results in the following output:

```
> hobo test test

  The following external command appears to have failed (exit status 2):
    ls -l /this/directory/probably/doesnt/exist

  The output of the command has been logged to /tmp/hobo_error.log
```

If you need to handle the command failure yourself, catch the `Hobo::ExternalCommandError`. It exposes the exit code, the command run and any output the command had. Please note that the `output` property of the exception is the file handle of the temporary log file used by hobo so you must use IO operations to read the contents.

#### locate

The `locate` command is to be used to locate a desired file in the current project repository. Internally it uses `git ls-files` which is very fast but will not show up files not in the git index. The method accepts a glob-like file pattern which it will look for. The method can only be used in conjunction with a block at present.

The `locate` DSL method will automatically chdir to the directory containing the file. This will allow you to run the command 

##### Example
```ruby
namespace :test do
  task :test do
    locate '*Vagrantfile' do |file, full_file|
      puts "Pwd: #{Dir.pwd}"
      puts "Full: #{full_file}"
      puts "File: #{file}"
    end
  end
end
```

The above command attempts to locate the "Vagrantfile" in the current project and displays the various paths as a result.

```
> hobo test test
Pwd: /home/mike/inviqa/projects/redbull/tools/vagrant
Full: tools/vagrant/Vagrantfile
File: Vagrantfile
```