# EntityLOD Optimizer

## Overview

**EntityLOD Optimizer** is a performance optimization mod for Minecraft servers running on _**Fabric 1.20.x**_. It dynamically adjusts entity AI processing based on the distance from players, significantly reducing CPU load in busy or large worlds.

## Features

- **Dynamic AI Adjustment**: Entities' AI complexity is adjusted in real-time based on their distance from players.
- **Three-Tier System**:
  1. Full AI (< 10 blocks from player)
  2. Simplified AI (10-100 blocks from player)
  3. Disabled AI (> 100 blocks from player)
- **CPU Performance Boost**: Reduces unnecessary AI calculations for distant entities, leading to improved server performance.
- **Seamless Integration**: Works automatically without requiring player input or commands.

## Performance Impact

- **CPU Usage**: Significant reduction in CPU load, especially in worlds with many entities or on servers with multiple players spread out.
- **Memory Usage**: Potential reduction in memory usage due to simplified entity states.
- **Network Traffic**: Possible decrease in network load for multiplayer servers due to less frequent entity updates.

## Installation

1. Ensure you have _**Fabric Loader**_ installed for Minecraft _**1.20.x**_.
2. Ensure you have _**Fabric API**_ installed for Minecraft _**1.20.x**_
3. Download the **EntityLOD Optimizer** .jar file.
4. Place the .jar file in your server's `mods` folder.
5. Restart your Minecraft server.

## Configuration

Currently, **EntityLOD Optimizer** does not have a configuration file. All optimizations are handled automatically.

## Compatibility

**EntityLOD Optimizer** is designed to be compatible with most other Fabric mods. However, as with any mod, conflicts may occur. Please report any incompatibilities on my [issue tracker](https://github.com/Kubik-Modder/EntityLOD-Optimizer-fabric/issues).

## Warning

⚠️ **Important**: This mod may affect the behavior of certain automated farms or redstone contraptions that rely on consistent entity AI processing. Farms located far from players may not function as expected. Always backup your world before installing new mods.

## Support and Contributions

For support, bug reports, or feature requests, please use my [GitHub issue tracker](https://github.com/Kubik-Modder/EntityLOD-Optimizer-fabric/issues). If you want to contribute to the mod, then check out the mod's [contribution guidelines](https://github.com/Kubik-Modder/EntityLOD-Optimizer-fabric/blob/master/CONTRIBUTING.md).

## License

**EntityLOD Optimizer** is released under the _**GNU General Public License v3**_ License. See the [LICENSE](https://github.com/Kubik-Modder/EntityLOD-Optimizer-fabric/blob/master/LICENSE) file for more details.