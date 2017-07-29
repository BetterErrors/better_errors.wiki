# Editor links

Place this in `config/environments/development.rb`:

```ruby
BetterErrors.editor='x-mine://open?file=%{file}&line=%{line}' if defined? BetterErrors
```
