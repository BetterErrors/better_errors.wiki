Add the following to the top of your Sinatra application:

```ruby
require "better_errors"

configure :development do
  use BetterErrors::Middleware
  BetterErrors.application_root = __dir__
end
```
