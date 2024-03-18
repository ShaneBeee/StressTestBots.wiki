# COMMANDS:
## Create Random:
```vb
/stress create random [<amount>] [<delay-ticks>]
```  
This will create a randomly named bot.    
Names are pulled from the `nicks.txt` file.    
`<amount>` = How many bots to create at once (optional).     
`<delay-ticks>` = How many ticks between each join of a new bot.

## Create Named:
```vb
/stress create named <name>
```
This will create a bot with the name of your choosing.    
`<name>` = The name of the player to spawn.

## Remove:
```vb
/stress remove <players>
```
Remove a bot or a bunch of bots.   
`<players>` = All the bots you want to removed, supports Minecraft command selectors like @a and @r.