# Connect to Companion

**Twitch → Companion → Minecraft**

Companion handles Twitch sign-in, event listening and delivery. Subby handles the book, menus, rules and world interactions. Use [Companion 0.1.1](https://github.com/TAS-69/Subby-Companion/releases/tag/v0.1.1) with [Subby 1.1.1](https://github.com/TAS-69/Subby/releases/tag/v1.1.1).

Self-hosting is expected. Follow the [Companion hosting guide](https://github.com/TAS-69/Subby-Companion/wiki/Hosting), or ask your server operator for their service URL.

Before `/subby connect`, open **Advanced → Connection settings → Companion address** and change the host. The default localhost address works only when Minecraft can reach Companion on the same computer. Optional interactions can remain off.

The maintainer's [https://subby.falix.org](https://subby.falix.org) is a **test/development server** with **no assurances of reliability**. It is not a production service.

Each profile gets its own private installation credential. Minecraft connects outward, so Companion does not need an extra inbound Minecraft port. An existing library cannot silently switch to another Twitch channel.

| Need | Guide |
| --- | --- |
| Run Companion locally | [Local setup](https://github.com/TAS-69/Subby-Companion/wiki/Local-setup) |
| Deploy your own public host | [Hosting](https://github.com/TAS-69/Subby-Companion/wiki/Hosting) |
| Test without buying a sub | [Console commands](https://github.com/TAS-69/Subby-Companion/wiki/Console-commands) |
| Enable extra events or chat | [Optional events and chat](https://github.com/TAS-69/Subby-Companion/wiki/Optional-events-and-chat) |
| Understand outages and recovery | [Delivery and recovery](https://github.com/TAS-69/Subby-Companion/wiki/Delivery-and-recovery) |
| Sign-in problems | [Troubleshooting](https://github.com/TAS-69/Subby-Companion/wiki/Troubleshooting) |
