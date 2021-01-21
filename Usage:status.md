Shows the status of the first active task found (desc + active duration):

```bash
unfog status
```

Useful for interface integration. Example with
[polybar](https://github.com/polybar/polybar):

```
[module/unfog]
type = custom/script
exec = unfog status
interval = 10
```

![image](https://user-images.githubusercontent.com/10437171/89777230-96d6bc80-db0b-11ea-8b57-f120059d561d.png)

<p align="center">
  <a href="./Configuration">&lt;&lt; Configuration</a>
  |
  <a href="./Interfaces">Interfaces &gt;&gt;</a>
</p>
