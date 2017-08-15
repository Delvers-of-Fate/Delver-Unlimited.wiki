## `mod.json`

```
{
  "class": "net.cotd.delverunlimited.helper.Mod",
  "name": "Example Mod",
  "author": "Hawaii_Beach",
  "description": "Wait, is this a joke?",
  "version": "1.0.0",
  "url": "https://example.org"
}
```
| Metadata | Explanation | 
| -------- |:-----------:|
| `class` | don't alter, required by the serializer |
| `name` | name of the mod |
| `author` | author(s) of the mod |
| `description` | quick desc of mod |
| `version` | the version of mod |
| `url` | (optional) link to the mod |
| `modState` | (do **NOT** specify) state of the mod (`Enabled` or `Disabled`) |
| `modPath` | (do **NOT** specify) path to mod |

Be aware that when the mod manager parses the file it will modify its content, and this modified content is NOT what you want to use for distribution!

## Client
The mod manager is found within **Main Menu** > **Options** > **Mods**

<img title="Mod Manager Screen" alt="Mod Manager Screen" src="https://council-of-the-delverers.github.io/Delver-Unlimited/images/wiki/mm/mods_screen.png">

## Offically supported mods
- [DMC](https://github.com/Council-of-the-Delverers/Dungeons-and-Delving)