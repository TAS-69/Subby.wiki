# Get your first subscriber book

## 1. Install Subby

Download [Subby 1.1.1](https://github.com/TAS-69/Subby/releases/tag/v1.1.1). Choose one JAR matching Minecraft and Fabric, NeoForge or Paper. Fabric also needs the matching Fabric API. Put mods in `mods` or the Paper plugin in `plugins`, then restart Minecraft or the server.

Minecraft 1.21.x uses Java 21; 26.x uses Java 25. For multiplayer, install on the server. The menus use vanilla inventories, so players do not need a separate client installation just to use them.

## 2. Set the Companion host

[Host Companion](https://github.com/TAS-69/Subby-Companion/wiki/Hosting), or get the service address from your server operator. Self-hosting is expected.

In Minecraft, open `/subby` → **Advanced → Connection settings → Companion address**. Enter your service's HTTPS origin **before pairing**. The default `http://localhost:3030` works only when Minecraft can reach Companion on the same computer. Changing the host does not require enabling optional interactions.

The maintainer provides [https://subby.falix.org](https://subby.falix.org) as a **test/development server**, with **no assurances of reliability**. It is not a production service.

## 3. Pair Twitch

Run `/subby connect`. Open the private link, match the code, sign in with your broadcaster account and confirm the channel. Twitch passwords and tokens stay outside Minecraft.

## 4. Get your book

Open `/subby` and choose **Get your subscriber book**. New subscribers, gift recipients and shared resub messages are recorded as events arrive. Pages and volumes grow automatically.

Carry the live book, or look at an empty lectern and choose **Put it on a lectern**. Recover a lost book from the menu. Sounds, mobs and other interactions start switched off.

## Check it works

Use the [Companion console test](https://github.com/TAS-69/Subby-Companion/wiki/Console-commands) to send a marked `[TEST]` subscriber without buying a subscription. This records a test entry and can run matching enabled rules.

[Book settings and visual rules →](User-guide)
