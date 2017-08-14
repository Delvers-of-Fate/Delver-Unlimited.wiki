The mod manager is found within Main Menu > Options > Mods

There must be a `mod.json` file inside your mod folder, or else it wont load!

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
