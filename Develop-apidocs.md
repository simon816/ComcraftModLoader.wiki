# 1.3 API Documentation [Mod Development]
Lets get straight in to the API. Be sure to check out [examples](https://github.com/simon816/ComcraftModLoader/tree/master/examples) as well!

### Global Objects
**Console**
```javascript
    void  log(String message)
     Prints message to System.out, useful for debugging
```
**EventHandler**
```javascript
    void  bindEvent(String eventID, Function callback)
     Binds a callback to an event ID
     Possible eventIDs are "World.Generate", "Render.Init"
     arguments passed to the callback depend on what event it is

     For "World.Generate" , callback is called with the following arguments:
       callback(Boolean isFlat, ChunkGenerator chunkGenerator)
       If isFlat == true then chunkGenerator is a ChunkGeneratorFlat
       Otherwise it is ChunkGeneratorNormal

     For "Render.Init" , callback is called with the following arguments:
       callback(Background background)

     For "Game.Command" , callback is called with the following arguments:
       callback(String command)

     For "Language.List", no arguments are given but the callback must return a 2 element array of
        [String languageName, String pathToLangFile]
```
### Objects found in EventHandler callbacks
**ChunkGenerator**
```javascript
    void  addGenerateRule(Function generate_callback)
      add a function that returns a blockID or null for the given parameters

      If  ChunkGenerator is ChunkGeneratorFlat then generate_callback is called:
        generate_callback(int level, int x, int y, int z, int chunkX, int chunkZ)

      If ChunkGenerator is ChunkGeneratorNormal then it is called:
        generate_callback(int biome, int level, int x, int y, int z, int chunkX, int chunkZ)

      The function must return int BlockID or null
```
**Background**
```javascript
    void  setColor(int RGBColor)
      Sets the background to RGBColor, which should be in the format 0xRRGGBB
    int   getColor()
      Gets the current color
```
***
**Mod Development Trail**  
**[[Home|Home]] -> [[Getting Started|develop-get-started]] -> [[Using The IDE|develop-using-ide]] -> View the API docs**  
**Next Steps**  
**[[Compile your mod|test-compile]]**