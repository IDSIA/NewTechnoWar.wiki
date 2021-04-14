The match structure can be described by the following psudocode:

```python
For each Turn:​
    do {​
        Red activates a unit (red always first of Turn to move)​
            Blue can choose to respond​
        Blue activates a unit​
            Red can choose to respond​
    } Until: all units have been activated​

    At the end: update the status of the game​
        All the units can be activated again​
        Reset all the STAT to their default​
```
