Get all Epics:

```
issuetype = Epic AND status in ("In Progress", "To Do") ORDER BY priority, updated DESC
```

Get all tasks for the list of Epics:

```
"Epic Link" in (PD-2772, PD-1446)
```

Get all sub-tasks for the list of tasks:

```
issuetype = Sub-task AND "Parent Link" in (PD-2257, PD-2403, PD-2423)
```
