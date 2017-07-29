# Editor links
If your Rails app is running from a shared folder in a virtual machine (Vagrant or Docker for exaample), the path to your source files from Rails' perspective will be different to the path seen by your editor.

You can adjust the path used to generate open-in-editor links by putting this snippet of code in an initializer:

```ruby
if defined?(BetterErrors)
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
