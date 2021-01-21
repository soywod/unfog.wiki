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

- `store-path`: store file location (should be an absolute path, see https://github.com/soywod/unfog/issues/45)

## Example

```toml
store-path = "/home/user/Dropbox"
```

<p align="center">
  <a href="./Installation">&lt;&lt; Installation</a>
  |
  <a href="./Usage">Usage &gt;&gt;</a>
</p>
