[Pow](http://pow.cx) is a great tool for running multiple projects on your development Mac.

Pow runs each application in its own process.
In some cases, your environment variables are not copied to each application's process.

To fix this, you can add the following line to `~/.powconfig`:

```sh
export EDITOR=mate
```

(Or replace `mate` with your preferred editor.)
