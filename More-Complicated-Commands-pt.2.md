Alright so now that I've explained basic parsing we can get into something a bit more complicated. What if I wanted to change my role with a command? I initially wanted a bot to do this because the mobile app doesn't let you change roles (at least not at the time of writing this). So the idea is simple, if I want to add a role I should be able to send "!add rolename" and that rolename would get added. For my discord server we use roles to give users access to the various channels. So this is super helpful. 

To start we'll begin with the usual format:

    else if (input.startsWith("!ADDROLE") || input.startsWith("!ADD")) { }

So now we know Jarvis is looking for the string that matches "!ADDROLE" or "!ADD" at the beginning. Now with adding roles, this next bit gets tricky so I need to be careful how I handle this. The idea is for the user to send a string say "Developers" and then Jarvis needs to take that string and convert it into the proper role.id to then add it to the user. The way that I've set this up handling errors is weird, so to prevent errors all together I've decided to add a check. This check looks at parsed[1] and if it doesn't match the roles users' can add, it notifies the user. This is what that looks like:

    if (parsed[1] == "Developers" || parsed[1] == "CMs" || parsed[1] == "Healers" || parsed[1] == "Theorycrafting" || parsed[1] == "Overwatch" || parsed[1] == "HBI") {

Note: you could append this with the top if statement (I didn't here because in mine I have a double layered add based on role (see part 3 for an example of this).

So now that we have made sure that parsed[1] is a valid role, we can then begin to fetch the role.id

    role = roles.get("name", parsed[1]).id; // get roleid of channel

The syntax here is super delicate, make sure you have your role/roles variables setup like so:

    var role;
    var roles = message.channel.server.roles;

Unpacking this a bit more, we are essentially asking Jarvis to find the role.id of the role whose name matches parsed[1]. Then we store this id in the role variable. Next we can go ahead and take that id and add that role to the user that sent the message:

    bot.addMemberToRole(user, role);
    bot.reply(message, "Added you to the " + parsed[1] + " channel!");

you can also use the similar setup to create a !REMOVE command as well
           
    bot.removeMemberFromRole(user, role);
    bot.reply(message, "Removed you from " + parsed[1] + "!");

So all together we have:

    var role;
    var roles = message.channel.server.roles;
    
    else if (input.startsWith("!ADDROLE") || input.startsWith("!ADD")) {
          if (parsed[1] == "Developers" || parsed[1] == "CMs" || parsed[1] == "Healers" || parsed[1] == "Theorycrafting" || parsed[1] == "Overwatch" || parsed[1] == "HBI") {
            role = roles.get("name", parsed[1]).id; // get roleid of channel
            bot.addMemberToRole(user, role);
            bot.reply(message, "Added you to the " + parsed[1] + " channel!");
          } else {
            bot.reply(message, "Role does not exist, or you cannot remove that role.");
          }
    }
 
