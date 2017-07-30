# Middleman

Add the following to `config.rb`:

```ruby
require "better_errors"
require "binding_of_caller"

set :show_exceptions, false
configure :development do
  use BetterErrors::Middleware
  BetterErrors.application_root = __dir__
end
```

There is currently a bug that keeps context information from loading using Middleman.

# Sinatra

Add the following to the top of your Sinatra application:

```ruby
require "better_errors"

configure :development do
  use BetterErrors::Middleware
  BetterErrors.application_root = __dir__
end
```
