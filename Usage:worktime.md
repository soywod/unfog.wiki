```bash
unfog worktime [PROJECT] [-f|--from DATE] [-t|--to DATE] [--more]
```

Show the total amount of time spent on tasks belonging to the given project,
grouped by day. If no project given, the [context](#context) will be used.

You can also filter them with a date range (`--from` and `--to`). Date formats
are the same as [the due date format](#add).

![image](https://user-images.githubusercontent.com/10437171/89777370-dc938500-db0b-11ea-9654-1be7195dd659.png)

The `--more` option will group tasks by day and by task in order to have a more
refined report:

![image](https://user-images.githubusercontent.com/10437171/89777413-ed43fb00-db0b-11ea-8f3a-c8111e3e749a.png)

*The `TOTAL WDAY` is the total in worktime days, where a worktime day is
define by default at 7.5 hours.*

<p align="center">
  <a href="./Configuration">&lt;&lt; Configuration</a>
  |
  <a href="./Interfaces">Interfaces &gt;&gt;</a>
</p>
