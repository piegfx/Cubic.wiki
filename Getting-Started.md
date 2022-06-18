Let's write our first program with Cubic!

In this guide, you will learn how to and create a basic program with Cubic.

## Adding Cubic to your project
If you are already familiar with adding stuff to your project, feel free to skip this chapter.

If you haven't downloaded Cubic already, there are three ways to get it.
* [Install the nuget package (recommended)](https://www.nuget.org/packages/Cubic/).
* [Directly download the master ZIP](https://github.com/IsometricSoftware/Cubic/archive/refs/heads/master.zip), and extract it.
* Install [git](https://git-scm.com/download/win) and run `git clone https://github.com/IsometricSoftware/Cubic.git` in your chosen folder (for example a folder called `Programming`).

Let's add it to our project!

#### Nuget (Recommended)
This is the recommended way to add Cubic to your project.

As mentioned above, [install the nuget package](https://www.nuget.org/packages/Cubic/) first. If you are using an IDE, please make sure you have prerelease packages enabled, otherwise the engine won't show up.

To get the latest version, simply type `dotnet add package Cubic` into your project's directory.

#### Using git
If your project doesn't have a solution, type `dotnet new sln` to add one to your project.

Now type `dotnet sln add <cubic location>/Cubic`, where the cubic location is wherever you extracted the cubic folder to. In our case, it's just `../Cubic`. The reason you need to add the `/Cubic` to the end is because the project file itself is located within the Cubic subdirectory.

Finally, we need to add a reference. Type `dotnet add reference <cubic location>/Cubic`, where the cubic location is the same location as you entered before.

If there are no errors, you've successfully added Cubic to your project!

## Writing your first program
At the end of this chapter you will have a simple black window.

To create a basic window, all you need is the following code:
```cs
using Cubic.Windowing;

GameSettings settings = new GameSettings();

using CubicGame game = new CubicGame(settings);
game.Run();
```

That's seriously all you need. ....*Almost.* Try running it, don't worry, it won't bite.

You may have noticed that an exception has been thrown, complaining about scene stuff. This is because Cubic always requires at least **one scene** to be present in your game for it to start. So let's create one!

Create a new class called `MyScene`, and add `using Cubic.Scenes;` to the top. Finally, just derive off the `Scene` class. Your file should look like this:

```cs
using Cubic.Scenes;

namespace MyFirstCubicApp;

public class MyScene : Scene
{

}
```

Next, let's add it to our game.

Back in our `Program.cs` file, import two new namespaces: `using Cubic.Scenes;` and `using MyFirstCubicApp;` (or whatever your project is called).

Next, you need to add the scene to the `SceneManager`, like such:
```cs
SceneManager.RegisterScene<MyScene>("my scene");
```

Make sure you do this **before** you call `game.Run()`, and personally I like to place it just after I call `using CubicGame game ...`, although it doesn't actually matter.

So finally, our file should look like this:
```cs
using Cubic.Windowing;
using Cubic.Scenes;
using MyFirstCubicApp;

GameSettings settings = new GameSettings();

using CubicGame game = new CubicGame(settings);
SceneManager.RegisterScene<MyScene>("my scene");
game.Run();
```

If you run it, you should get a blank window without any errors! Awesome stuff!

<img src="https://user-images.githubusercontent.com/52220544/173183699-57df4552-3607-4ee0-8da0-a4cc44ff63b2.png" title="Cubic Window" alt="Cubic Window" width="512" />


Try fiddling around with some stuff, adjust some of the default `GameSettings`, or, just move onto the [next tutorial]().