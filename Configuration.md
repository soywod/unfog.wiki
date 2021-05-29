Unfog is customizable via a [TOML](https://toml.io/en/) file. The file can be
located at:

* `$XDG_CONFIG_HOME/unfog/config.toml`
* `$HOME/.config/unfog/config.toml`
* `/tmp/unfog/config.toml`

The file should follow this format:

```
{
  store-path: string
}
```

## Global properties

- `store-path`: store file location (absolute file path, and not directory. See https://github.com/soywod/unfog/issues/45 and https://github.com/soywod/unfog/issues/53)

## Example

```toml
store-path = "/home/user/Dropbox/unfog"
```

<p align="center">
  <a href="./Installation">&lt;&lt; Installation</a>
  |
  <a href="./Usage">Usage &gt;&gt;</a>
</p>
