# Cooldown
Add a **Cooldown** to any command

```JAVA
commands:
  furnace:
    cooldown:
      use: true
      time: 60
```
| Parameter | Type | Possibilities | Default | Description |
| --- | --- | --- | --- | --- |
| use | boolean | true / false | true | You can **enable**/**disable** Cooldown |
| time | integer |  | 60 | Cooldown time in **seconds** |