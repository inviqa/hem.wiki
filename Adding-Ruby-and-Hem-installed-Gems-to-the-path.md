Hem, as an omnibus installation, contains ruby binaries stored in
`/opt/hem/embedded/bin`.

Additionally, gems installed via rubygems and bundler via Hem tasks are stored
in `~/.hem/gems/2.2.0/`, with the binary scripts stored in `~/.hem/gems/2.2.0/bin`.

You can access these binaries either by:

## Including the binary paths using `hem shell-init ...`

You can use `hem shell-init` to add the paths to the PATH environment variable
by:

for `bash`, add the following to `~/.bash_profile`:

```
if which hem > /dev/null; then eval "$(hem shell-init bash --skip-host-checks)"; fi
```

for `zsh`, add the following to `~/.zshrc`:

```
if which hem > /dev/null; then eval "$(hem shell-init zsh --skip-host-checks)"; fi
```

for `fish`, add the following to `~/.config/fish/config.fish`

```
. (hem shell-init fish --skip-host-checks|psub)
```

### Using `hem exec ...`

You can execute them by prepending `hem exec` before the command you want to run

e.g.

for running `irb`:

```
hem exec irb
```

for installing a gem and running it's binary:

```
hem exec gem install sass
hem exec sass
```