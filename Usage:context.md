```bash
unfog context [PROJECT]
```

Define a project as context. Once set up:

- The [list](#list) command will show only tasks belonging to this project
- When you [add](#add) a new task, it will automatically be attached to this
  project (except if you override it with the option `--project`)
- The [worktime](#worktime) will use this project by default if none is given

![image](https://user-images.githubusercontent.com/10437171/89776452-35621e00-db0a-11ea-91a0-3061b763eb37.png)

*Note: giving an empty context will clear it.*

<p align="center">
  <a href="./Configuration">&lt;&lt; Configuration</a>
  |
  <a href="./Interfaces">Interfaces &gt;&gt;</a>
</p>
