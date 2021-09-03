The mod contains a small amount of useful commands to configure and use the mod properly.

As a sidenote, all these commands are only accesible on **server-side**, this might be changed later.


***


### "dstime":

This command may be used to set the despawn-cooldown of items while the server is running! Due to this it is not possible to switch beween completly disabling the item despawn and enabling it. That's why switching the despawning time, if despawning is actually enabled, is the main function of this command.

 

### "dsconfig":

This command has the same purpose as the command above with a special different thing: This command only changes the config, not the running game's options.

As a consequence, changes done with this command will only apply after a restart of the server.

 

### "count":

You ever wanted to see how many items are actually laying around on all your server's worlds? Then this command might help. It just displays the count of all dropped items. A radius might be set optional (/nid count 5).

 

### "updateTime":

One general aim of the mod is to not modify dropped items which were there before the mod was installed. If you want to change this you may use this command. It applies the latest despawn-cooldown to all laying items.

But use it carefully! This might cause a small lag with tons of items laying around. A radius might be set optional (/nid updateTime 5).

 

### "despawn":

This command lets a operator on a server delete items laying around on the ground easily. But if they have been deleted, they are gone, so use it carefully! A radius has to be set (/nid despawn 5).