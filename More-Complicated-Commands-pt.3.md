Alright so in this next module let's look at something that adds a bit more to part 2. Since I've always wanted to be a discord bot, let's make a command that let's admins control Jarvis. Eg. "!say channel I'm a robot!" should force Jarvis to say "I'm a robot" in the specific channel provided. That way as an admin you can sit in an alternate channel throwing commands at a different one, and no one can see how it's being generated. Quite fun till people figure it out. Let's start with the usual, this time I'm gonna add that extra check in the beginning if block to make sure the channel being sent is a valid one:

    else if (input.startsWith("!SAY") && (parsed[1] === "developers" || parsed[1] === "guild-chat") { }

So here Jarvis is looking for the !say somewhere in the server, and parsed[1] needs to contain either "developers" or "guild-chat" (CASE MATTERS). Similar to how we found the role.id we need to obtain the channel.id:

    channel = channels.get("name", parsed[1]).id; // get channel id

Keep in mind our variables:

    var channels = message.channel.server.channels;
    var channel;

And now I want to add the functionality of only allowing our admins (which are named "Officers") to have the ability for this command. Because my first if statement is super-long (I shortened it for the wiki) I decided to do this in a different if block, but could easily go in the same one. 

    role = roles.get("name", "Officers").id; // gets the role.id of officers

Now that we have the officer.id we can complete our comparison before we send out the message.

But wait we haven't even touched the message yet!!! Good point, let's do that real quick. I'm gonna set a reserved var equal to the third item that way we get a start of our message. So if the command was "!say guild-chat hello world" parsed[2]="hello" so we can do something like this:

    reserved = parsed[2];

Well that was simple. Now the loop to handle everything else.

    for (var i = 3; i < parsed.length; i++) {
      reserved = reserved + " " + parsed[i];
    }

This will take the starting point at the 4th string separated by spaces and append it to reserved. Now that we have our message we can then use a built-in function to send it to the channel of our choice:

        if (bot.memberHasRole(user, role)) {
            bot.sendMessage(channel, reserved);
        } else {
            bot.reply(message, "You don't have valid permissions to do that.");
        }

So this checks if the user's role matches whatever we set role to, in my case "Officers" and then if they are an officer it will use the sendMessage command to send the message to the channel of our choice, with the string being whatever is inside the reserved variable.

Here's the finished product:
    
    // !say channel message
    else if (input.startsWith("!SAY") && (parsed[1] === "developers" || parsed[1] === "guild-chat" || parsed[1] === "senior-raiders" || parsed[1] === "officers" || parsed[1] === "overwatch" || parsed[1] === "challengemodes" || parsed[1] === "theorycrafting" || parsed[1] === "welcome" || parsed[1] === "healing" || parsed[1] === "mages" || parsed[1] === "hunters" || parsed[1] === "hot-button-issues")) {
        channel = channels.get("name", parsed[1]).id; // get channel id
        role = roles.get("name", "Officers").id;
        reserved = parsed[2];
        for (var i = 3; i < parsed.length; i++) {
            reserved = reserved + " " + parsed[i];
        }
        if (bot.memberHasRole(user, role)) {
            bot.sendMessage(channel, reserved);
        } else {
            bot.reply(message, "You don't have valid permissions to do that.");
        }
    }


