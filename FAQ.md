## Common Questions
**Q:** How to install ParkourPack?  
**A:** ParkourPack is a datapack. Please refer to [Minecraft Wiki: Tutorials/Installing a data pack](https://minecraft.fandom.com/wiki/Tutorials/Installing_a_data_pack). If you are asking how to load ParkourPack's resourcepack for parkour buttons, please refer to [Minecraft Wiki: Tutorials/Loading a resource pack](https://minecraft.fandom.com/wiki/Tutorials/Loading_a_resource_pack).  

**Q:** There are already a lot of datapacks featuring parkour utility. Why do you still make one new?  
**A:** Many of them didn't take it seriously; they provide few functions. What's more, most of them are not multiplayer friendly. There indeed exist some great datapacks featuring parkours however, they didn't combine all features in one datapack, making their functions less integrated and users have to download more than one of them.  

## Technical Questions
**Q:** Why do you use vanilla spawnpoint as checkpoints instead of other good approaches?  
**A:** There exist various approaches, but problem remains:
1. Minecraft disallows modification of NBTs in entity format;
2. If attach each player a unique UID and summon a marker scored with that UID, there exist a teleportation issue if more than one players teleport in the same tick. And, it's no good summoning too many entities in a world. What's more, if use an entity to mark the checkpoint, /forceload should be used, and it undoubtedly is a potential lag in a server.
3. If use binary, there will be too many commands attempting to match the coordinates, which may be a potential lag when using the datapack in a server;

**Q:** Why `FireDeath` is determined by player touching fire instead of player on fire?  
**A:** Sometimes if player passes fire too quickly, though they are on fire in a very short time but Minecraft cannot detect it.  