Add a new task:

```bash
unfog add DESC [-p|--project PROJECT] [-d|--due DATE]
```

- The description is a list of words
- The project can be a word
- The due date can be a date, following one of this format:
  - A full ISO datetime string `YYYY-MM-DD HH:MM`
  - A ISO date string `YYYY-MM-DD` (the time will be set at `00:00`)
  - A ISO time string `HH:MM` (the date will be set at `now`)

![image](https://user-images.githubusercontent.com/10437171/89775172-8de3ec00-db07-11ea-9843-b654953c5892.png)

<p align="center">
  <a href="./Configuration">&lt;&lt; Configuration</a>
  |
  <a href="./Interfaces">Interfaces &gt;&gt;</a>
</p>
