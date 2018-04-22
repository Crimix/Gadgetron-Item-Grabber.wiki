# Welcome to the Gadgetron-Item-Grabber wiki!
On this page the two ways of integration can be seen, one depends on the having the mod in your dev environment, the other depends on nothing but you the developer setting an NBTTag on an EntityItem. The second way is less powerfull than the first, in terms of what it can achive.

## Easy usage
The easy way of preventing the grabbers from picking up items, is to give them the `nbt.setBoolean("PreventRemoteMovement",true);` NBTTag, this is also what ImmersiveEngineering conveyor belts does.

## The API
The API makes it possible to do
1. Register items that will never be grabbed, an example is Crystal seeds from AE2
2. Register a predicate that when true will prevent an item from being grabbed, used to make other mods blocks act as an anti grabber
3. Register a predicate that when true will turn of a players grabber temporarily.

**Very important, do not under any circumstances write a predicate that allways return true**

### Using the API
Here you will find details about using the GrabberAPI.

Steps to get the mod into your dev environment
1. Add this to build gradle repositories
```
repositories {  
  maven {
        name = "CurseForge"
        url = "https://minecraft.curseforge.com/api/maven/"
  }
}
```
2. Add this to dependencies `compile "gadgetron-itemgrabber:GadgetronItemGrabber:${mcversion}:${grabber_version}"` Where mcversion can be either 1.11.2 or 1.12.2. 
3. Refresh dependencies 

Now you can use the GrabberAPI using its class. Remember to check if this mod is present before making a call to the API.
This can be done using Loader.isModLoaded("gadgetronig")

Here is an example of how to use the API
```java
public void GrabberIntegration(){
   try{
      if(Loader.isModLoaded("gadgetronig")){
         GrabberApi.addEntityItemHandler((x) -> MethodThatTakesEntityItemAndReturnsBool(x));
      }
   } catch (Exception e){ //If the mod version is too old the class will not be found
   }
}
```
Then call it in init.