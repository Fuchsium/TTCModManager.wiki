<i>This tutorial assumes you already have TTCMM correctly installed</i>

# Creating your first mod
<i>For TTCMM v0.1.0</i><br><br>

The whole point of a mod loader is so that people can make their own modifications to the game. However, nobody can do that if they don't know how! That is the purpose of this wiki and this tutorial.

## Getting everything set up

Open Visual Studio 2019 (other versions <b>may</b> work) and create a new <b>Class Library (.NET Standard)</b> C# project. Give it a unique name and click <b>Create</b>.

To add all the dependencies, right-click <b>Dependencies</b> (In the Solution Explorer under your project) and click "Add Reference...". In the window that pops up, click "Browse..." and select all of the assemblies you need for your mod. For the sake of the tutorial, we will choose `0Harmony.dll` (\<TTC dir>/BepInEx/core), `UnityEngine.CoreModule.dll` (\<TTC dir>/To The Core_Data/Managed), and `TTCModManager.dll` (\<TTC dir>/BepInEx/plugins/TTCModManager).

Finally, rename the class Visual Studio creates to reflect the name of your mod, and make it inherit `TTCModManager.Lib.TTCMod`. For example:
```cs
using TTCModManager.Lib;

namespace TutMod {
	public class TutMod : TTCMod {
		
	}
}
```

## The `Preload()` method

If you try and compile your mod now you will get an error. This is because you have not yet implemented the `Preload()` method. This method is called on all `TTCMod`s during the mod loading process after the mod data is added to `TTCModManagerMain.Mods` and `TTCModManagerMain.ModAssemblies`. This method can contain any code you want, as long as it exists:
```cs
public override void Preload() {

}
```
Adding the above code to your mod class will remove the error and allow you to compile.

## `Logger`
<i>For versions 0.0.1 and older, use `TTCMod.LogInfo()` instead.

The `Logger` property allows mods to interface with the BepInEx logging system. It can be used for things like debug and conveying information to the user.
```cs
Logger.LogInfo("Hello, World!");
Logger.LogInfo(4); // supports all types that inherit System.Object
Logger.LogInfo(new int[] {1,2,3,4}); // will use the object's .ToString() method, use your own method for better control
Logger.LogInfo($"Instruction {instrID} does not exist!"); // you can use standard string features
Logger.LogError("Error on line 91021"); // supports more than LogInfo. see more: https://docs.bepinex.dev/master/api/BepInEx.Logging.ManualLogSource.html
```

## Compiling and distributing

Once you are happy with your mod, it is time to compile. To compile your mod, right-click the solution in the Solution Explorer and click "Build Solution". You cannot compile if there are compiler errors in your code. Once it has compiled successfully, go to the directory where it was compiled and copy the generated DLL file. (If there are multiple, choose the one with the same name as your project file). Paste it in \<TTC dir>/Mods/TTCModManager/\<DLL name without the ".dll" at the end>. If you run To The Core and look at the BepInEx console, you should see your mod successfully loaded. If not, it was probably a bug with TTCMM anyway.

To distribute your mod, simply put your mod DLL and any other supplementary things (like an Assets folder) in a zip file and share it with anyone. <b>DO NOT distribute files like `0Harmony.dll` and `TTCModManager.dll`.</b> Not only is it unnecessary, but you can also get into legal trouble with the assemblies' copyright holders.

## What next?

Why not try [[Editing in-game logic with Harmony]]?