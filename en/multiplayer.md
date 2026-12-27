---
title: Multiplayer
description: Different ways to play with friends
published: true
date: '2024-07-08T21:23:21.215Z'
tags:
  - guide
editor: visual
dateCreated: '2023-02-13T01:39:29.723Z'
---

Multiplayer in Heroes of Umbra is played over a network. There are two methods of playing with friends: Game Server (default) and IP Address (advanced). Modes can be configured in the game settings.

# Game Server (Default)

Selecting a previously-created character gives you the option of **Starting** or **Joining** a game

### Starting a Server

Start Game creates a private game server. Upon successfully starting the game, you'll be given a 4-letter code. To invite friends, share the 4-letter code and have them select Join Game, entering the 4-letter code.

You may also share the server with the [Alcuria Games discord](http://discord.heroesofumbra.com) by typing the `/share` command in-game along with an optional message.

Shared game progress (switches pressed, bosses defeated) is not saved between games. Please avoid repeatedly creating games within a short period of time, otherwise you won't be able to create or join games for a bit.

### Joining a Game

Ensure your connection mode is **Game Server** (this is the default setting) and from the character select screen, choose **Join Game**. Enter the provided 4-letter code and have fun!

# IP Address

### Local Multiplayer

If you are playing with friends and you are all on the same network, simply note the local (or internal) IP displayed when the game begins and have your friends enter that IP under the "Join Game" section of the character select screen.

Note: The game will display the internal IP from the first network adapter it finds, which is usually but not always the correct IP. If it is not, you can find out the IP by using **Windows + R > "cmd" > "ipconfig"** and searching for an active IPv4 address there.

### Online Multiplayer

To invite friends over the internet, you'll need to [forward the required port](http://www.pcworld.com/article/244314/how_to_forward_ports_on_your_router.html) (TCP and port 24234 by default). If you have a firewall, you'll also need to ensure an exception is made for the corresponding port. Then, give friends your [public IP](http://www.whatismyip.com/). Your public/external IP is not displayed in-game.

To change the port, edit it within the in-game Options. Note, this port is used for hosting *and* connecting to games.

#### Dedicated Servers

You can host your own dedicated servers by running the included **heroes-of-umbra.jar** file! Just run the following command from command-line:

**java -jar heroes-of-umbra.jar server slot=\<slot>**

Where \<slot> is a number corresponding to the character slot you want to load for the purposes of game progress.

# Troubleshooting

If you are unable to connect to a server, here are a few common solutions:

1.  Ensure the ports match. If you're trying to connect to a server on a custom port, the default settings are insufficient.
2.  Ensure your firewall is not blocking either outbound (for joining) or inbound (for hosting) connections from the configured port (default 24234). An easy way to rule if your firewall is the culprit behind connection issues is to simply temporarily disable it and see if you are able to connect.
3.  Ensure you're running the same version of the game as the host.
4.  Ensure you've typed the IP correctly. ;\)
5.  If you're still unable to get things working, shoot an email to **support@alcuria.net** with steps you've tried, any relevant error messages, and so on.
