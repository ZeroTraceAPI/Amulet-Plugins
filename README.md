# Amulet-Plugins (Community-Maintained Fork)

An independent community-maintained fork of [PREMIEREHELL/Amulet-Plugins](https://github.com/PREMIEREHELL/Amulet-Plugins), focused on keeping the plugins functional and available through bug fixes, compatibility improvements, and ongoing maintenance.

Maintenance primarily focuses on **Multi Tools**. Other included utilities and older versions may receive less frequent updates.

This fork preserves credit to the original maintainer and contributors. It is not an official upstream project, but improvements remain available for possible upstream reuse if the original maintainer returns.

For an overview of the available Multi Tools features, see [Multi Tools Features](Multi%20Tools%20Features.md).

## Original Project

- [Original Repository](https://github.com/PREMIEREHELL/Amulet-Plugins)
- [Original Demonstration Video](https://youtu.be/6siUoN8_9zg)

## Usage and Safety

> [!WARNING]
> Back up your Minecraft worlds before making changes. Some tools write directly to the world and cannot be undone.

## Plugin Installation and Compatibility

1. Download one Multi Tools `.py` file and `item_atlas.json` from the repository or its [Releases](https://github.com/ZeroTraceAPI/Amulet-Plugins/releases) page.
2. Move the files into:

```text
%LOCALAPPDATA%\AmuletTeam\AmuletMapEditor\plugins\operations
```

3. Restart Amulet Editor.
4. Open a world, navigate to the Operations tab, and refresh the plugin list if necessary.

Create the folders manually if they do not already exist.

The Item Atlas is required for all three editions of Multi Tools. Keep `item_atlas.json` in the same folder as the plugin.

<details>
<summary>Plugin files</summary>

Multi Tools is available in three editions. All three are designed to work the same way in Amulet.

* **Uncommented:** Smaller than the commented edition. Recommended for normal use. This is the edition included in release assets.
* **Commented:** Largest file. It includes explanations for anyone who wants to read, learn from, or edit the code.
* **Compressed:** Smallest file. It is a losslessly compressed copy of the uncommented edition for users who want to save storage space. No extra software or manual extraction is needed.

The uncommented edition can load faster than the other editions. The compressed edition takes longer to load because Python has to unpack and compile the code each time Amulet loads or reloads it. Once loaded, it runs the same code as the other editions. Install only one edition of Multi Tools at a time. Installing more than one can make the same plugin appear multiple times in the Operations tab.

</details>

## Availability, Contact, and Contributing

The plugins in this community-maintained fork are available free of charge, with no required payment or paywall.

The maintained source for this fork is the [ZeroTraceAPI Amulet-Plugins repository](https://github.com/ZeroTraceAPI/Amulet-Plugins). When sharing, forking, modifying, packaging, or redistributing these plugins, please link back to this repository so users can find a current maintained copy. Preserve credit to the original maintainer and contributors, along with applicable license notices.

Contributions are welcome. Use [GitHub Issues](https://github.com/ZeroTraceAPI/Amulet-Plugins/issues) for public questions, bug reports, feature requests, and compatibility reports when possible.

If you do not want to create a GitHub account, or a message should not be public, contact the maintainer at:

`ZeroTraceAPI@proton.me`

Include the affected plugin or tool and its version, Amulet version, Minecraft edition and version, operating system, and a clear description when relevant.

Maintenance and support are provided on a best-effort basis and are not guaranteed.
