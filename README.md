# Bedrock server / Bedrock + Java crossplay server

## Tavs Dedicated Bedrock Server Launcher

An all-in-one Minecraft Bedrock Dedicated Server management platform designed to make hosting, customising and managing a Minecraft server easier, while expanding accessibility across multiple platforms.

Unlike traditional crossplay servers that use Minecraft Java Edition as their foundation, this project is designed around Minecraft Bedrock Edition as the core server.

## Why use this launcher?

### 1. Bedrock-first crossplay and addon support

Most Minecraft crossplay solutions require you to run a Java Edition server and translate Bedrock player connections into Java Edition.

Tavs Dedicated Bedrock Server Launcher takes the opposite approach, using Minecraft Bedrock Edition as the foundation of your server.

This provides several benefits:

- Native Minecraft Bedrock addon support.
- Behaviour pack and resource pack support.
- Addons that can combine functionality traditionally associated with both plugins and mods.
- Custom blocks, items, entities, textures and gameplay mechanics.
- Server-side scripting and custom gameplay systems.
- A consistent Bedrock-based world for all supported players.

Traditional Java servers often require choosing between plugin-based server software and modded server software. Although hybrid solutions exist, they can introduce additional compatibility issues and don't work with geyser (Bedrock x Java crossplay).

Bedrock addons provide a unified system for implementing many of these features.

The experimental Tavs JavaBridge translation engine aims to allow Java Edition players to join these Bedrock-powered servers without replacing the underlying server.

### 2. Xbox, PlayStation and Nintendo Switch support

Minecraft console editions generally do not provide an official interface for adding arbitrary external multiplayer servers.

The launcher addresses this limitation by running a Microsoft account bot that advertises your dedicated server through the Minecraft friends system.

Players can add the server's Microsoft account as a friend and join through their Minecraft Friends tab.

Supported Bedrock platforms include:

- Xbox One
- Xbox Series X/S
- PlayStation 4
- PlayStation 5
- Nintendo Switch
- Windows
- Android
- iOS

Features include:

- Automatic friend acceptance.
- Server advertisement through the Minecraft Friends tab.
- Persistent Microsoft account authentication.
- Automatic server session management.
- Configurable server visibility.
- Support for players connecting from outside your local network.
- No traditional router port forwarding required when using the supported relay system.

Console players do not need to modify their consoles, install custom Minecraft clients or change their DNS settings.

A compatible Minecraft version, Microsoft account and any required console multiplayer subscription are still necessary.

### 3. Integrated Discord bot

The launcher includes Discord integration, allowing you to connect your Minecraft community directly with your Discord server.

Discord integration is designed to provide:

- Live Minecraft player counts.
- Minecraft server status information.
- Minecraft-to-Discord chat bridging.
- Discord-to-Minecraft chat bridging.
- Centralised community management.
- Server information without needing to launch Minecraft.

This allows your community to remain connected even when members are not actively playing on the Minecraft server.

The Discord bot is managed alongside the Minecraft server, reducing the need to operate multiple independent applications.

### 4. Complete server management through a modern interface

Manage your Minecraft server through a sleek, centralised graphical interface instead of manually editing configuration files, navigating folders and operating multiple command-line applications.

The launcher features a modern dark interface with purple accents, designed to make server administration accessible to both beginners and experienced server owners.

Management features include:

- Server startup and shutdown.
- Live server console.
- Server command execution.
- Server configuration management.
- Server file and folder access.
- World management.
- Addon management.
- Behaviour pack management.
- Resource pack management.
- Player management.
- Server performance monitoring.
- Microsoft account bot management.
- Discord integration management.
- JavaBridge management.
- Server updates and backups.

Manage your entire server from one application.

---

## Additional features

### Automatic server management

Reduce the amount of manual work required to operate your Minecraft server.

The launcher provides tools for:

- Starting and stopping your dedicated server.
- Managing associated background processes.
- Automatically starting enabled integrations.
- Monitoring server availability.
- Accessing server installation directories.
- Managing server updates.
- Restoring supported backups.
- Keeping server components organised.

### Advanced addon manager

Install and manage Minecraft Bedrock addons without manually extracting archives and editing world configuration files.

Supported package formats include:

- `.mcaddon`
- `.mcpack`
- `.zip`
- Compatible ZIP-based addon packages

The addon manager provides:

- Addon installation and removal.
- Behaviour pack detection.
- Resource pack detection.
- Addon version information.
- Addon searching and sorting.
- Installed addon browsing.
- World pack activation management.
- Local Minecraft pack importing.
- Nested addon archive support.
- Hidden addon filtering.

Bedrock addons can provide functionality such as:

- Economy systems.
- Player shops.
- Homes and teleportation.
- Custom commands.
- Land protection.
- Permissions and ranks.
- Custom weapons and tools.
- New mobs and entities.
- Custom blocks and items.
- Entirely new gameplay mechanics.

Addon compatibility depends on the Minecraft server version and the individual addon.

### World management

Manage Minecraft worlds without manually moving files between multiple directories.

Features include:

- Browsing available worlds.
- Importing compatible local Minecraft worlds.
- Viewing world information.
- Managing world-specific addons.
- Accessing world directories.
- Managing world backups.

### Player management

Manage players directly from the launcher interface.

Available management functions include:

- Viewing online players.
- Kicking players.
- Granting operator permissions.
- Removing operator permissions.
- Adding players to the allowlist.
- Removing players from the allowlist.
- Changing player game modes.
- Executing server commands.

### Real-time performance monitoring

Monitor the resources being used by your server and hosting computer.

Performance information includes:

- CPU utilisation.
- RAM utilisation.
- Disk storage utilisation.
- Server running status.
- Connected player count.
- Integration status.

This makes it easier to identify performance problems and determine whether your hardware can support additional players or addons.

### Live server console

Access your Minecraft Dedicated Server console directly through the launcher.

The console allows administrators to:

- View server startup information.
- Monitor player connections.
- Identify server errors.
- Execute Minecraft commands.
- Monitor addon and script output.
- Change server settings using commands.
- Troubleshoot server problems.

Dedicated integration logs help separate Minecraft server output from other background services.

### Server updates and backups

Keep your Minecraft Bedrock Dedicated Server up to date without manually rebuilding your entire server installation.

The launcher includes server update and backup management tools designed to help preserve existing server data.

This includes:

- Minecraft worlds.
- Installed addons.
- Behaviour packs.
- Resource packs.
- Server configuration.
- Player data.

Creating an additional manual backup before major Minecraft updates is strongly recommended.

---

## Tavs JavaBridge

**Development status: Experimental**

Tavs JavaBridge is a custom Java-to-Bedrock protocol translation project designed to allow Minecraft Java Edition players to connect to a Minecraft Bedrock Dedicated Server.

Unlike conventional crossplay solutions such as Geyser, which allow Bedrock players to join Java servers, Tavs JavaBridge is designed to translate connections in the opposite direction.

### Development goals

- Genuine Java-to-Bedrock protocol translation.
- Native Bedrock Dedicated Server compatibility.
- Independent authenticated Java player identities.
- Simultaneous multiplayer connections.
- Persistent player identities and inventories.
- Java Edition authentication.
- Compatibility with Bedrock addons where translation is possible.
- Playit.gg tunnel compatibility.
- Automatic integration with the server launcher.
- No requirement for players to share a Microsoft account.

### Target versions

| Component | Target version |
|---|---|
| Minecraft Bedrock Dedicated Server | 1.26.70.3 |
| Minecraft Java Edition | 26.3 and 26.4 |
| Java Runtime | Java 25 |

These are development targets and do not represent guaranteed compatibility.

JavaBridge is being developed using existing open-source protocol translation technologies, including ViaBedrock, ViaProxy and StackAnvil.

The objective is to implement genuine protocol compatibility rather than simply changing advertised Minecraft version numbers.

### JavaBridge installation management

The launcher is designed to support separately distributed JavaBridge packages.

Management functionality includes:

- Manual ZIP package installation.
- Configurable GitHub release downloads.
- Installation progress monitoring.
- Package verification.
- Existing installation backups.
- Automatic startup and shutdown.
- Dedicated JavaBridge console output.
- Enable and disable controls.

This allows the translation engine to be updated independently of the main server launcher.

### Important crossplay limitations

Minecraft Java Edition and Bedrock Edition are fundamentally different games at the protocol and implementation level.

Some Bedrock-specific features may require additional translation or may not be fully supported by Java clients.

These can include:

- Custom addon interfaces.
- Custom blocks and items.
- Custom entities.
- Bedrock-specific animations.
- Resource pack functionality.
- Certain gameplay mechanics.

Full compatibility with every Bedrock addon is not guaranteed.

---

## How the server works

```text
                 MINECRAFT PLAYERS
                         |
         +---------------+---------------+
         |               |               |
    Java Edition    Bedrock Edition    Consoles
         |               |               |
    Playit.gg       Direct / Relay   Friends Tab
         |               |               |
  Tavs JavaBridge        |         Microsoft Bot
  (Experimental)        |               |
         |               |               |
         +---------------+---------------+
                         |
             BEDROCK DEDICATED SERVER
                         |
         +---------------+---------------+
         |               |               |
       Worlds          Addons        Player Data
                         |
              TAVS SERVER LAUNCHER
                         |
                  Discord Integration
```

The Minecraft Bedrock Dedicated Server remains the central component of the entire system.

All supported connection methods are designed to connect players to the same underlying server and world.

---

## Supported platforms

### Server hosting

The launcher is designed for Windows computers.

| Operating system | Support |
|---|---|
| Windows 10 | Supported |
| Windows 11 | Targeted |
| Linux | Not currently supported |
| macOS | Not currently supported |

### Minecraft clients

| Platform | Connection method |
|---|---|
| Windows Bedrock Edition | Direct connection or relay |
| Android | Direct connection or relay |
| iOS | Direct connection or relay |
| Xbox One | Microsoft Friends tab |
| Xbox Series X/S | Microsoft Friends tab |
| PlayStation 4 | Microsoft Friends tab |
| PlayStation 5 | Microsoft Friends tab |
| Nintendo Switch | Microsoft Friends tab |
| Java Edition | Experimental Tavs JavaBridge |

---

## Comparison with traditional server hosting

| Feature | Traditional Bedrock Server | Traditional Java Server | Tavs Launcher |
|---|---|---|---|
| Bedrock server foundation | Yes | No | Yes |
| Native Bedrock addons | Yes | No | Yes |
| Java player support | No | Yes | Experimental |
| Bedrock player support | Yes | Requires translation | Yes |
| Console Friends tab integration | External setup | External setup | Integrated |
| Graphical server management | External software | External software | Integrated |
| Discord integration | External setup | External setup | Integrated |
| Addon management interface | External software | Not applicable | Integrated |
| World management interface | External software | External software | Integrated |
| Player management interface | External software | External software | Integrated |
| Performance monitoring | External software | External software | Integrated |
| Relay-based remote connectivity | External setup | External setup | Supported |

Traditional servers can achieve many of these features through third-party tools. Tavs Dedicated Bedrock Server Launcher aims to bring them together into one centralised application.

---

## Getting started

### 1. Download the launcher

Download the latest available version of Tavs Dedicated Bedrock Server Launcher from the GitHub Releases section.

### 2. Launch the application

Run the Windows executable and configure your Minecraft Bedrock Dedicated Server installation.

You can use a dedicated server installation directory on a separate storage drive.

### 3. Configure your server

Configure your preferred server settings, including:

- Server name.
- Maximum players.
- Default game mode.
- Difficulty.
- View distance.
- Simulation distance.
- Allowlist settings.
- Operator permissions.
- World selection.
- Addons and resource packs.

### 4. Configure console connectivity

Enable the Microsoft account bot and authenticate using the provided Microsoft device login process.

A separate Microsoft account dedicated to server advertisement is recommended.

Once configured, players can add the server account as a Minecraft friend and join through their Friends tab.

### 5. Configure Discord integration

Create a Discord bot through the Discord Developer Portal and configure its credentials and required permissions within the supported integration.

Configure the desired Discord channels and available integration features.

Never share your Discord bot token publicly.

### 6. Configure Java crossplay (optional)

Install a compatible Tavs JavaBridge package using the launcher's JavaBridge management interface.

Configure the Java listener and an appropriate public TCP tunnel if external Java players need to connect.

Playit.gg can be used to provide a public connection address without traditional router port forwarding.

JavaBridge should currently be treated as an experimental feature.

### 7. Start your server

Start the Minecraft server through the launcher.

Enabled integrations can be managed alongside the server, allowing you to operate your Minecraft community from a single application.

---

## Recommended system requirements

Actual resource requirements depend on player count, world size, addons, simulation distance and enabled integrations.

| Component | Suggested minimum | Recommended |
|---|---|---|
| Operating system | Windows 10 64-bit | Windows 10/11 64-bit |
| Processor | 4-core CPU | 6-core CPU or better |
| RAM | 8 GB | 16 GB or more |
| Storage | 10 GB available | 50 GB or more |
| Storage type | HDD | SSD |
| Internet | Stable broadband | Stable wired broadband |
| Java runtime | Not required for Bedrock-only hosting | Java 25 for JavaBridge |

These are general recommendations rather than benchmarked minimum requirements.

A dedicated graphics card is not normally required to host the server.

---

## Hosting without port forwarding

Traditional Minecraft server hosting often requires configuring router port forwarding and obtaining a publicly accessible IP address.

This can be difficult or impossible for users behind Carrier-Grade NAT (CGNAT).

The launcher supports alternative connectivity methods through:

- Microsoft account Friends tab advertisement.
- Compatible Bedrock relay services.
- Playit.gg tunnelling for supported connections.

This makes the project particularly useful for users hosting servers through:

- Mobile broadband.
- 4G and 5G home internet.
- CGNAT connections.
- Shared internet connections.
- Networks without router administration access.

Third-party relay and tunnelling services may have their own limitations, pricing and availability requirements.

---

## Security and privacy

Server administrators are responsible for securing their server installations and account credentials.

Never publicly distribute:

- Microsoft account authentication tokens.
- Discord bot tokens.
- GitHub personal access tokens.
- Playit.gg agent credentials.
- Private server configuration containing credentials.
- Personal player information.
- Authentication cache files.

Always review server backups and configuration files before uploading them to GitHub.

Only download launcher releases and JavaBridge packages from trusted sources.

---

## Project goals

The long-term goal of Tavs Dedicated Bedrock Server Launcher is to provide a complete Minecraft hosting ecosystem that removes the need to manage numerous separate applications.

The project aims to make Minecraft Bedrock server hosting:

- Easier to configure.
- Easier to customise.
- More accessible across platforms.
- Easier to maintain.
- More expandable through addons.
- Less dependent on traditional networking configurations.
- More accessible to console players.
- Capable of supporting both Java and Bedrock players.

The ultimate objective is to allow server owners to create highly customised Minecraft communities while keeping Bedrock Edition at the core of their server.

---

## Development roadmap

### Core server management

- [x] Graphical server management interface
- [x] Bedrock Dedicated Server management
- [x] Live server console
- [x] Server command execution
- [x] Player management
- [x] World management
- [x] Addon management
- [x] Resource pack management
- [x] Behaviour pack management
- [x] Performance monitoring
- [x] Server update management
- [x] Backup management

### Connectivity and integrations

- [x] Microsoft account bot integration
- [x] Minecraft Friends tab server advertisement
- [x] Automatic friend acceptance
- [x] External Bedrock relay connectivity
- [x] JavaBridge package management
- [ ] Complete Java-to-Bedrock protocol compatibility
- [ ] Verified simultaneous Java and Bedrock multiplayer
- [ ] Expanded JavaBridge addon compatibility

### Future improvements

- [ ] Automated addon compatibility checking
- [ ] Scheduled server backups
- [ ] Scheduled server restarts
- [ ] Expanded Discord administration commands
- [ ] Remote server administration
- [ ] Additional performance diagnostics
- [ ] Expanded crossplay compatibility
- [ ] Improved server automation
- [ ] Additional customisation options

---

## Contributing

Contributions, suggestions, bug reports and feature requests are welcome where repository access permits.

When reporting an issue, please include:

- Launcher version.
- Minecraft server version.
- Operating system.
- Relevant console output.
- Steps to reproduce the issue.
- Installed addons, if relevant.
- Enabled integrations.

Remove all private credentials and authentication tokens before submitting logs.

---

## Third-party technologies and acknowledgements

This project uses or integrates with technologies developed by other developers and organisations.

These include:

- Minecraft Bedrock Dedicated Server
- Microsoft and Xbox network services
- Beacon Proxy
- ViaBedrock
- ViaProxy
- ViaVersion
- StackAnvil
- Playit.gg
- Discord

Credit belongs to the respective developers and maintainers of these technologies.

Third-party components remain subject to their respective licences and terms of service.

Proprietary Minecraft game assets are not intended to be redistributed as part of the JavaBridge source code.

---

## Licence

The original launcher source code is subject to the licence published in this repository.

Third-party software and dependencies remain subject to their respective licences.

Access to this repository does not automatically grant permission to redistribute proprietary components, credentials or other restricted material.

---

## Disclaimer

Tavs Dedicated Bedrock Server Launcher is an independent community project.

It is not an official Minecraft product and is not affiliated with, endorsed by or sponsored by Mojang Studios, Microsoft, Xbox, Nintendo, Sony, Discord or Playit.gg.

Minecraft updates may temporarily affect server functionality, addon compatibility, relay connectivity or protocol translation.

JavaBridge is experimental and should not be relied upon for production crossplay until compatibility has been verified.

Always maintain backups of important Minecraft worlds and server data.

---

## Developed by Tavs

**One launcher. One server. Multiple platforms.**

Host your world your way.

Bedrock at its core. Cross-platform by design.
