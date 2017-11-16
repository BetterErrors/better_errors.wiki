Better Errors includes a link to the source code when you're looking at any exception.

![link directly to the line and file in your editor](https://github.com/charliesome/better_errors/blob/master/feature-screenshots/5-open-editor.jpg)

## Configuring

By default, your `EDITOR` environment variable is used to determine which editing application you prefer.
If you haven't set `EDITOR`, that would be a good first step for making development easier.

Some editors require you to take steps to install their command-line tool, and then you'll need to modify your `~/.bashrc` (stock macOS) or `~/.zshconfig` (if you use [ZSH](http://www.zsh.org)).

If you are using Pow, a tool for managing multiple web applications on Mac, [see these instructions](Running-in-Pow) to configure Pow.

If you are using Vagrant, Docker, or another virtualization mechanism, you may need to configure it to have the correct location of the source files on your machine.
See [[Running on virtual machines]].

### Forcing your preference upon your team

You can configure your Ruby project to force Better Errors to link to a specific editor, but this is not recommended, since each developer on your project may prefer a different editor.

If you want to do this even though it is not recommended, in a Rails project, place this in `config/environments/development.rb`:

```rb
if defined? BetterErrors
  # Force all developers on this project to use Textmate, even if they prefer something else.

  BetterErrors.editor = :txmt
end
```

or if you are using an editor that is not supported directly by Better Errors, you can use:

```rb
if defined? BetterErrors
  # Force all developers on this project to use VS Code, even if they prefer something else.
  BetterErrors.editor = "vscode://open?url=file://%{file}&line=%{line}"
end
```

## Supported editors

Better Errors supports the following editors:

### Emacs

This is enabled if `$EDITOR` contains "emacs".
The URL is `emacs://open?url=file://%{file}&line=%{line}`.

#### Using Firefox

You'll need to register the `emacs://` protocol in Firefox.
Also, Firefox will pass a lot of junk to the command, here's a suggestion for your `bin/` folder: https://gist.github.com/nofxx/6987409

### IntelliJ IDEA

This is enabled if `$EDITOR` contains "idea".
The URL is `idea://open?file=%{file}&line=%{line}`.

### MacVIM

This is enabled if `$EDITOR` contains "vim".
The URL is `mvim://open?url=file://%{file}&line=%{line}`.

#### In iTerm

Instructions are in [phallstrom/urlscheme_vim_in_iterm](https://github.com/phallstrom/urlscheme_vim_in_iterm).

### RubyMine

This is enabled if `$EDITOR` contains "rubymine".
The URL is `rubymine://open?file=%{file}&line=%{line}`.

### Sublime Text

This is enabled if `$EDITOR` contains "subl".
The URL is `subl://open?url=file://%{file}&line=%{line}`.

You'll need to install [subl handler](https://github.com/inopinatus/sublime_url) or something similar.

**If you installed a sublime URL handler before August 2017, please see [this security advisory](https://inopinatus.org/2017/08/02/shell-command-execution-vulnerability-in-subl-a-third-party-sublime-text-url-handler/) and remove your old URL handler.**

Add the following to your shell config:

```sh
export EDITOR="subl -w"
```

(The `-w` causes the command line tool to wait until you close the file before it continues.
This is necessary for tools like git, where it must wait for you to edit the file before continuing.)

### TextMate

This is enabled by default, or if `$EDITOR` contains "mate".
The URL is `txmt://open?url=file://%{file}&line=%{line}`.

Add the following to your shell config:

```sh
export EDITOR="mate -w"
```

(The `-w` causes the command line tool to wait until you close the file before it continues.
This is necessary for tools like git, where it must wait for you to edit the file before continuing.)

## Editors not natively supported

Support for these should be added to Better Errors soon.

### Atom

#### v1.23

Atom 1.23 (currently in beta) [added support for open/file URLs](https://github.com/atom/atom/pull/15935).
At the current time though, it has not been released so support has not been added directly to Better Errors.

In the meantime, add the following to `config/environments/development.rb`:

```ruby
if defined? BetterErrors && ENV['EDITOR'].include?('atom')
  BetterErrors.editor = proc { |file, line|
    "atom://core/open/file?filename=#{CGI.escape(file)}&line=#{line-1}"
  }
end
```

Install the Shell Commands from within Atom and add the following to your shell config:

```sh
export EDITOR="atom"
```

(If you're using the beta version of Atom, that will need to be `atom-beta` instead of `atom`.)

#### Previous versions

Atom v1.22 added support for packages to perform [URI Handling](https://blog.atom.io/2017/11/07/atom-1-22.html#uri-handling)

You'll need to add the [`open` package](https://atom.io/packages/open) to Atom and add the following to `config/environments/development.rb`:

```ruby
if defined? BetterErrors && ENV['EDITOR'].include?('atom')
  BetterErrors.editor='atom://open?url=file://%{file}&line=%{line}'
end
```

Install the Shell Commands from within Atom and add the following to your shell config:

```sh
export EDITOR="atom"
```

Unfortunately there is no way for a project to support URLs for both 1.23 and older versions at the same time.

### Visual Studio Code

You'll need to install the [vscode-handler](https://github.com/shengyou/vscode-handler) extension and add the following to `config/environments/development.rb`:

```ruby
if defined? BetterErrors && ENV['EDITOR'].include?('code')
  BetterErrors.editor = "vscode://open?url=file://%{file}&line=%{line}"
end
```

[Install the command-line tools](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line) and add the following to your shell config:

```sh
export EDITOR="code"
```
