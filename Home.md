## Security

See the [[Security]] page.

## View last error

Better Errors saves the most recent error page displayed at `/__better_errors`.

This can be handy if you aren't able to see the error page served up when the exception occurred, eg. if the errored request was an AJAX or curl request.

## Adjusting the project base path for the editor link

If your Rails app is running from a shared folder in a VM, the path to your source files from Rails' perspective could be different to the path seen by your editor.

You can adjust the path used to generate open-in-editor links by putting this snippet of code in an initializer:

```ruby
if defined? BetterErrors
  BetterErrors.editor = proc { |full_path, line|
    full_path = full_path.sub(Rails.root.to_s, your_local_path)
    "my-editor://open?url=file://#{full_path}&line=#{line}"
  }
end
```

If you're working on a project with other developers, your base path may be not be the same as the other developers'.

You can use an environment variable to work around this by replacing `your_local_path` in the snippet above with `ENV["BETTER_ERRORS_PROJECT_PATH"]` and starting your Rails server like this:

```shell
$ BETTER_ERRORS_PROJECT_PATH=/path/to/your/app rails server
```

## Opening files in RubyMine

RubyMine on OS X:  
1. Grab the Zip file attached to the post [here](http://devnet.jetbrains.com/message/5477503)  
2. Place the app from the zip file on your machine  
3. In RubyMine go to Tools -> Create Command-line Launcher; Name: RubyMine Url Handler; Path: /path/to/where/you/put/script/from/zip/file  
4. In development.rb put `BetterErrors.editor='rubymine://open?url=file://%{file}&line=%{line}'`  

_Note: only confirmed with RubyMine 5.4_  
Additional information can be found in [this thread](http://devnet.jetbrains.com/message/5477503) out on Jetbrains message boards   

```ruby
if defined? BetterErrors
  BetterErrors.editor = proc { |full_path, line|
    "x-mine://open?file=#{full_path}&line=#{line}"
  }
end
```

## Opening files in iTerm+vim

Users of iTerm and vim (cli version) on OS X can follow the instructions provided at https://github.com/phallstrom/urlscheme_vim_in_iterm to configure Better Errors to open files in a new iTerm session using vim.

## Opening files in emacs via firefox

You need to register the emacs:// protocol in firefox. Also, ffox will pass a lot of junk to the command, here's a suggestion for your bin/ folder: https://gist.github.com/nofxx/6987409

## Opening files in sublimetext

Install a sublimetext handler: https://github.com/dhoulb/subl

Set this in .bashrc:

```export EDITOR=subl```

If you use Pow and it doesn't detect that, just add the same line to .powconfig

You can also set this per project, in initializer (```config/initializers/better_config.rb```):

```BetterErrors.editor = :sublime if defined? BetterErrors```

## Better Errors with Vagrant

To open the files when using Vagrant use the [vagrant-host-path](https://github.com/MOZGIII/vagrant-host-path) gem.

The complete example will look like this:
```ruby
# Allow usage on Vagrant
if defined? BetterErrors
  # Opening files
  BetterErrors.editor = proc { |full_path, line|
    full_path = full_path.sub(Rails.root.to_s, ENV["VAGRANT_HOST_PATH"])
    "subl://open?url=file://#{full_path}&line=#{line}"
  }

  # Allowing host
  host = ENV["SSH_CLIENT"] ? ENV["SSH_CLIENT"].match(/\A([^\s]*)/)[1] : nil
  BetterErrors::Middleware.allow_ip! host if [:development, :test].member?(Rails.env.to_sym) && host
end
```