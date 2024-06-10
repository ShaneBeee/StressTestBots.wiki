# COMMANDS:
## Create Random:
```vb
/stress create random [<amount>] [<delay-ticks>]
```  
This will create a randomly named bot.    
Names are pulled from the `nicks.txt` file.    
`<amount>` = How many bots to create at once (optional) (This will be capped at your server's max players).     
`<delay-ticks>` = How many ticks between each join of a new bot.    
**Permission**: `stresstestbots.command.create`

## Create Named:
```vb
/stress create named <name>
```
This will create a bot with the name of your choosing.    
`<name>` = The name of the player to spawn.     
**Permission**: `stresstestbots.command.create`

## Remove:
```vb
/stress remove <players>
```
Remove a bot or a bunch of bots.   
`<players>` = All the bots you want to removed, supports Minecraft command selectors like @a and @r.     
Can be one bot, can be all, can be whatever.     
**Permission**: `stresstestbots.command.remove`
> [!TIP]
> You can remove all by using `/stress remove @a`

## Chat:
```vb
/stress chat <players> <message>
```
You can make a bot chat.   
`<players>` = All the bots you want to chat. (See "remove" command for more details on players).    
`<message>` = The message you want the bot to say or a command if prefixed with "/" to run.    
**Permission**: `stresstestbots.command.chat`
> [!TIP]
> You can make all bots chat using `/stress chat @a some message`    
> Or you can make a random bot chat using `/stress chat @r some message`