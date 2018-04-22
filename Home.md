Welcome to the Gadgetron-Item-Grabber wiki!

Here you will find details about using the GrabberAPI.

Steps to get the mod into your dev enivorment
1. Add this to build gradle repositories
```
repositories {  
  maven {
        name = "CurseForge"
        url = "https://minecraft.curseforge.com/api/maven/"
  }
}
```
2. Add this to dependencies `compile "gadgetron-itemgrabber:GadgetronItemGrabber:release""`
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