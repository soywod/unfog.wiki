By default, only the bash completion is installed (in
`/etc/bash_completion.d/`).

If you are on [zsh](https://www.zsh.org/) or [fish](https://fishshell.com/),
you can get the completion file by running one of this command:

```bash
# For zsh users
unfog --zsh-completion-script `which unfog`

# For fish users
unfog --fish-completion-script `which unfog`
```

*You will have to source manually those generated files.*
