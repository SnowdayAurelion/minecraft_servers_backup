# Erika Server — Fabric & Client Mod Reference

Use this guide to cross-check exact Minecraft, Java, Fabric Loader, and mod versions when setting up a player's client to join the **`Erika`** server.

---

## 1. Core Server Environment

| Component | Exact Server Version | Minimum Requirement (Client) | Notes |
| :--- | :--- | :--- | :--- |
| **Minecraft** | **`26.2`** | `26.2` (`~26.2` / `~26.2-`) | Upgraded from Vanilla `1.21.10` on 2026-12-08 |
| **Mod Loader** | **Fabric Loader `0.20.1`** | `>= 0.19.3` | Server launcher: `1.1.2` |
| **Java Runtime** | **Java `25.0.5`** (Temurin LTS) | **Java `>= 25`** | Minecraft `26.2` and all mods below require Java 25+ |
| **Server Launcher JAR** | `fabric-server-mc.26.2-loader.0.20.1-launcher.1.1.2.jar` | *(Client uses Fabric Profile `26.2`)* | Located in `Erika/` |
| **Server Port** | `25565` (TCP) | — | Whitelist enabled (`white-list=true`) |

---

## 2. Installed Server Mods (`Erika/mods/`)

All **10** mods below have `"environment": "*"` (required on **both server and client**). Copy the exact `.jar` files (or install the exact matching versions in your launcher) into the player's `mods/` folder.

| Mod Name | Mod ID | Internal Version (`fabric.mod.json`) | Exact Filename in `Erika/mods/` | Size | Minimum Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Fabric API** | `fabric-api` | `0.161.1+26.2` | `fabric-api-0.161.1-26.2.jar` | `2.5 MB` | `minecraft: ~26.2-`, `fabricloader: >=0.18.4`, `java: >=25` |
| **Macaw's Fences and Walls** | `mcwfences` | `1.2.1` | `mcw-fences-1.2.1-mc26.2fabric.jar` | `689 KB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Furniture** | `mcwfurnitures` | `3.4.1` *(jar: `3.4.2`)* | `mcw-furniture-3.4.2-mc26.2fabric.jar` | `2.3 MB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Holidays** | `mcwholidays` | `1.1.2` | `mcw-holidays-1.1.2-mc26.2fabric.jar` | `1.1 MB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Lights and Lamps** | `mcwlights` | `1.1.5` | `mcw-lights-1.1.5-mc26.2fabric.jar` | `534 KB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Paintings** | `mcwpaintings` | `1.1.0` | `mcw-paintings-1.1.0-mc26.2fabric.jar` | `183 KB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Paths and Pavings** | `mcwpaths` | `1.1.1` | `mcw-paths-1.1.1-mc26.2fabric.jar` | `797 KB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Roofs** | `mcwroofs` | `2.3.2` *(jar: `2.3.3`)* | `mcw-roofs-2.3.3-mc26.2fabric.jar` | `1.9 MB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Stairs and Balconies** | `mcwstairs` | `1.0.2` | `mcw-stairs-1.0.2-mc26.2fabric.jar` | `555 KB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |
| **Macaw's Windows** | `mcwwindows` | `2.4.2` | `mcw-windows-2.4.2-mc26.2fabric.jar` | `1.4 MB` | `minecraft: ~26.2`, `fabricloader: >=0.19.3`, `fabric-api: *`, `java: >=25` |

> **Note on `mcw-furniture` & `mcw-roofs` version numbers:** The upstream `.jar` filenames are `3.4.2` and `2.3.3` respectively, while their internal `fabric.mod.json` metadata reports `3.4.1` and `2.3.2`. That is normal—cross-check using the exact filenames or SHA-256 hashes below.
> **Note on `fabric-api` filename:** In `~/Downloads` from CurseForge this file may be named `fabric-api-0.161.1+26.2.jar` (`+` instead of `-`). It is the exact same file (same SHA-256).

### Official Project Links
- **Fabric Loader / Installer:** <https://fabricmc.net/use/installer/>
- **Fabric API:** <https://fabricmc.net>
- **Macaw's Fences and Walls:** <https://www.curseforge.com/minecraft/mc-mods/macaws-fences-and-walls>
- **Macaw's Furniture:** <https://www.curseforge.com/minecraft/mc-mods/macaws-furniture>
- **Macaw's Holidays:** <https://www.curseforge.com/minecraft/mc-mods/macaws-holidays>
- **Macaw's Lights and Lamps:** <https://www.curseforge.com/minecraft/mc-mods/macaws-lights-and-lamps>
- **Macaw's Paintings:** <https://www.curseforge.com/minecraft/mc-mods/macaws-paintings>
- **Macaw's Paths and Pavings:** <https://www.curseforge.com/minecraft/mc-mods/macaws-paths-and-pavings>
- **Macaw's Roofs:** <https://www.curseforge.com/minecraft/mc-mods/macaws-roofs>
- **Macaw's Stairs and Balconies:** <https://www.curseforge.com/minecraft/mc-mods/macaws-stairs>
- **Macaw's Windows:** <https://www.curseforge.com/minecraft/mc-mods/macaws-windows>

---

## 3. Client-Side Optional Mods
- **Client-side-only mods (do NOT install on server):** Performance, shader, lighting, or UI Fabric mods for **MC `26.2`** can be added on the player's client without modifying `Erika/mods/`, as long as they target Fabric `26.2` and Java `25`.

| Mod Name | Mod ID | Exact Version | Filename | Size | Requirements & Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LambDynamicLights** | `lambdynlights` | `4.12.5+26.2` | `lambdynamiclights-4.12.5+26.2.jar` | `1.3 MB` | `"environment": "client"` only. Requires `fabricloader >= 0.19.5`, `minecraft ~26.2-`, `java >= 25`, and `fabric-api 0.161.1+26.2`. Bundles `lambdynlights_api`, `pridelib`, `spruceui`, and `yumi_mc_core`. Recommends `modmenu >= 20.0.4`; conflicts with `optifabric`, `sodiumdynamiclights`, `ryoamiclights`. |

**SHA-256 (client-only):**
```text
ce3b66a968e1afc87067467c84b2433a89aa5a0ba71ee373e5665cb18082b9e2  lambdynamiclights-4.12.5+26.2.jar
```

---

## 4. SHA-256 Checksums (For Exact File Verification)

If you want to verify that the `.jar` files on a player's computer are byte-for-byte identical to the server's files:

```text
4dbe153d1e672beaf14fd8f78f6df6a47060dfbe698b772ca7b6dd476457de6c  Erika/fabric-server-mc.26.2-loader.0.20.1-launcher.1.1.2.jar
5bd61be5aa37c9e6849813a2c880a717d5f283ea0aa4053cd3d087fc3f326099  Erika/mods/fabric-api-0.161.1-26.2.jar
d21843f9195f20e50bd4e938b00a94107c98adabc62fb5b1e6f431a2560a4dad  Erika/mods/mcw-fences-1.2.1-mc26.2fabric.jar
0bc76491e4219c60089f6e8ef0b69d7c9593385dd3b7f39e6eb231f8a71b97df  Erika/mods/mcw-furniture-3.4.2-mc26.2fabric.jar
a4f34a2fbc931d4a7710d6d5c3633b5606d405ddd8d8b266ff86f2d93a36452a  Erika/mods/mcw-holidays-1.1.2-mc26.2fabric.jar
ed6224962f822f40d5d56fd5b08a6eb220ba9c6ad01af35281f9f9fdafe97f7e  Erika/mods/mcw-lights-1.1.5-mc26.2fabric.jar
d6a85ebbcf6c0bed788af494d32ec71fec43d5a9b4c1d90f3b1ac80a6d4f080d  Erika/mods/mcw-paintings-1.1.0-mc26.2fabric.jar
39128a12cb64fd61286b631714da742d7b6ea0fa8d4573c103081d01e4993bc2  Erika/mods/mcw-paths-1.1.1-mc26.2fabric.jar
bbd7dabc28c2071d587d44b7f131e8f478b4ad3577121e03e02e4baa8f3eb1e6  Erika/mods/mcw-roofs-2.3.3-mc26.2fabric.jar
6c3166b325af8898a1a4b9be59cd28dbe9c787a88797304cfdab464ee84e6622  Erika/mods/mcw-stairs-1.0.2-mc26.2fabric.jar
40ba9c55f191f8bd4758293683ed2bcf6d0c76c8f54f9fc8a0dccabdbcfd36ad  Erika/mods/mcw-windows-2.4.2-mc26.2fabric.jar
```

---

## 5. Quick Client Setup Checklist

1. Install **Java 25** (or let a launcher like Modrinth/Prism manage Java 25 automatically).
2. Create a **Minecraft `26.2`** profile using **Fabric Loader `0.20.1`** (any Fabric Loader `>= 0.19.3` works, matching `0.20.1` is ideal).
3. Put all **10 `.jar` files** listed above (`fabric-api` + the 9 `mcw-*` mods) into the client's `mods/` folder.
4. Launch the Fabric `26.2` profile and connect to the `Erika` server.
