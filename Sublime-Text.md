# Editor links

Install [a sublimetext handler](https://github.com/dhoulb/subl).

Set this in `.bashrc`:

```export EDITOR=subl```

If you use Pow and it doesn't detect that, just add the same line to your `.powconfig`.

You can also set this per project, in `config/environments/development.rb`

```BetterErrors.editor = :sublime if defined?(BetterErrors)```

