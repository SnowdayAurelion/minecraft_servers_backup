# Erika Server — Fabric & Client Mod Reference

Use this guide to cross-check exact Minecraft, Java, Fabric Loader, and mod versions when setting up a player's client to join the **`Erika`** server.

---

## 1. Core Server Environment

| Component | Exact Server Version | Minimum Requirement (Client) | Notes |
| :--- | :--- | :--- | :--- |
| **Minecraft** | **`26.2`** | `26.2` (`~26.2-`) | Upgraded from Vanilla `1.21.10` on 2026-12-08 |
| **Mod Loader** | **Fabric Loader `0.20.1`** | `>= 0.19.3` | Server launcher: `1.1.2` |
| **Java Runtime** | **Java `25.0.5`** (Temurin LTS) | **Java `>= 25`** | Minecraft `26.2` and all 3 mods require Java 25+ |
| **Server Launcher JAR** | `fabric-server-mc.26.2-loader.0.20.1-launcher.1.1.2.jar` | *(Client uses Fabric Profile `26.2`)* | Located in `Erika/` |
| **Server Port** | `25565` (TCP) | — | Whitelist enabled (`white-list=true`) |

---

## 2. Installed Server Mods (`Erika/mods/`)

All **3** mods below have `"environment": "*"` (required on **both server and client**). Copy the exact `.jar` files (or install the exact matching versions in your launcher) into the player's `mods/` folder.

| Mod Name | Mod ID | Exact Version | Filename in `Erika/mods/` | Size | Minimum Dependencies (from `fabric.mod.json`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Fabric API** | `fabric-api` | **`0.161.1+26.2`** | `fabric-api-0.161.1-26.2.jar` | `2.5 MB` (`2,574,576` B) | `minecraft: ~26.2-`, `fabricloader: >=0.18.4`, `java: >=25` |
| **Framework** | `framework` | **`0.13.26`** | `framework-fabric-26.2-0.13.26.jar` | `1.8 MB` (`1,804,448` B) | `minecraft: ~26.2-`, `fabricloader: >=0.19.3`, `fabric-api: >=0.152.1+26.2`, `java: >=25` |
| **MrCrayfish's Furniture Mod: Refurbished** | `refurbished_furniture` | **`1.0.25`** | `refurbished_furniture-fabric-26.2-1.0.25.jar` | `7.0 MB` (`7,264,418` B) | `minecraft: ~26.2-`, `fabricloader: >=0.19.3`, `fabric-api: >=0.152.2+26.2`, `framework: >=0.13.26`, `java: >=25` |

### Official Project Links
- **Fabric Loader / Installer:** <https://fabricmc.net/use/installer/>
- **Fabric API:** <https://fabricmc.net>
- **Framework:** <https://mrcrayfish.com/mods?id=framework> ([Source](https://github.com/MrCrayfish/Framework))
- **MrCrayfish's Furniture Mod: Refurbished:** <https://mrcrayfish.com/mods/furniture_refurbished> ([Source](https://github.com/MrCrayfish/MrCrayfishFurnitureMod-Refurbished))

---

## 3. Compatibility & Conflict Notes

From `refurbished_furniture-fabric-26.2-1.0.25.jar` (`fabric.mod.json`):
- **Breaks with:** `jei` older than `30.4.0.25` (`<30.4.0.25`). If you add JEI on the client for recipe viewing, use JEI **`>= 30.4.0.25`** for MC `26.2` Fabric.
- **Conflicts with:** `mighty_mail` (`*`). Do not install Mighty Mail alongside this version.
- **Client-side-only mods (optional):** Performance/visual Fabric mods for **MC `26.2`** (such as Sodium, Iris, or Mod Menu) can be added on the player's client without modifying the server, as long as they are built for Fabric `26.2` and Java `25`.

---

## 4. SHA-256 Checksums (For Exact File Verification)

If you want to verify that the `.jar` files on a player's computer are byte-for-byte identical to the server's files:

```text
4dbe153d1e672beaf14fd8f78f6df6a47060dfbe698b772ca7b6dd476457de6c  Erika/fabric-server-mc.26.2-loader.0.20.1-launcher.1.1.2.jar
5bd61be5aa37c9e6849813a2c880a717d5f283ea0aa4053cd3d087fc3f326099  Erika/mods/fabric-api-0.161.1-26.2.jar
71a3790ae072073c93367722e94c3d91b8463ac35f576cb0d1ec9bf909faae4c  Erika/mods/framework-fabric-26.2-0.13.26.jar
78b98c20be2158a625a34eef116096a9bc4de3af37918ffebde678d30750e695  Erika/mods/refurbished_furniture-fabric-26.2-1.0.25.jar
```

---

## 5. Quick Client Setup Checklist

1. Install **Java 25** (or let a launcher like Modrinth/Prism manage Java 25 automatically).
2. Create a **Minecraft `26.2`** profile using **Fabric Loader `0.20.1`** (any Fabric Loader `>= 0.19.3` works, matching `0.20.1` is ideal).
3. Put these 3 `.jar` files into the client's `mods/` folder:
   - `fabric-api-0.161.1-26.2.jar`
   - `framework-fabric-26.2-0.13.26.jar`
   - `refurbished_furniture-fabric-26.2-1.0.25.jar`
4. Launch the Fabric `26.2` profile and connect to the `Erika` server.
