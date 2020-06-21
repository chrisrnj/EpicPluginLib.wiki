## Command Runnables
A [CommandRunnable](https://github.com/Epicnicity322/EpicPluginLib/blob/master/src/main/java/com/epicnicity322/epicpluginlib/bukkit/command/CommandRunnable.java) is an interface with run method that runs when a command is executed. `CommandRunnable#run(String label, CommandSender sender, String[] args)`.

## Command
A [Command](https://github.com/Epicnicity322/EpicPluginLib/blob/master/src/main/java/com/epicnicity322/epicpluginlib/bukkit/command/Command.java) is a CommandRunnable with a name and few other things. The name will be used to check when your sub command is executed and to auto complete. To use commands you need to extend them:
```java
public final class MySubCommand extends Command {
    @Override
    public String getName() {
        return "mysubcommand";
    }

    @Override
    public String[] getAliases() {
        // The command will run for these and the tab completer will also suggest these.
        return new String[]{"my", "command"};
    }

    @Override
    public boolean isCaseSensitive() {
        // If you want the command to run only if it has the same case as the name or aliases.
        return true;
    }

    @Override
    public int getMinArgsAmount() {
        // The runnable will run only when there are two args.
        return 2;
    }

    @Override
    public CommandRunnable getNotEnoughArgsRunnable() {
        // This will run when the amount of args is lower than the min amount.
        return (label, sender, args) -> sender.sendMessage("Not enough args!");
    }

    @Override
    public String getPermission() {
        // The runnable will run only when the sender has this permission and the auto-tabcompleter will check for this permission before suggesting this command.
        return "maincommand.mysubcommand";
    }

    @Override
    public CommandRunnable getNoPermissionRunnable() {
        // This will run when the sender has no permission.
        return (label, sender, args) -> sender.sendMessage("No permission!");
    }

    @Override
    public void run(String label, CommandSender sender, String[] args) {
        // No need for case checking.
        // No need for permission checking.
        // No need for args size checking.
        sender.sendMessage("Hello " + args[1] + "!");
    }
}
```

## Registering Sub Commands

After you created a sub command you need to register it to the main command.
```java
CommandManager.registerCommand(Bukkit.getPluginCommand("maincommand"), Collections.singleton(new MySubCommand()));
```
You can also set command runnables to run when the main command has no arguments or no sub commands with the name prompted by the user.
`CommandManager#registerCommand(PluginCommand mainCommand, Collection<Command> subCommands, CommandRunnable descriptionRunnable, CommandRunnable unknownCommandRunnable)`