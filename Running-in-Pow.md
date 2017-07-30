[Pow](http://pow.cx) is a great tool for running multiple projects on your development Mac.

Pow runs each application in its own process.
In some cases, your environment variables are not copied to each application's process, which can break the [auto-detection of your preferred editor](Link-to-your-editor).

To fix this, you can add the following line to `~/.powconfig`:

```sh
export EDITOR=mate
```

(Or replace `mate` with your preferred editor's command-line tool.)

Note that the command you provide here will not affect your terminal sessions, since it only sets the environment variable inside of the Pow environment.
