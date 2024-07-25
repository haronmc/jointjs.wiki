Together with JointJS, you can conveniently create teams!
Here is an example of creating commands with JointJS:
```ts
// plugin.ts

import Command from "@joint-js/modules/commands"

const command = new Command("gm", "ru.smokingplaya.example.gm") // First argument - command name, the second one - permission for that command
    .setDescription("Changes player's gamemode")
    .setUsage("/gm <state> <player?>")
    .setArguments(
        new Argument("state") // necessary argument
        new Argument("player", true) // optional argument
    )
    .setMessage("§d§l> §7%s") // Message format for **sendMessage** method, where %s text of the message
    .onExecute((executor, args) => {
        command.sendMessage(executor, "You execute the command")
        command.sendMessage(executor, "You wanna set your gamemode to " + args[0]);
        // etc
    })

command.register();
```