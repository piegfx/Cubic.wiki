Initial settings for the [CubicGame](https://github.com/ohtrobinson/Cubic2D/wiki/Class-CubicGame) on startup.

## Fields
| Name | Type | Default | Description |
| ---- | ---- | ------------- | ----------- |
| Size | [Size](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.size) | 1280x720 | The initial size in pixels (resolution) of the window. |
| Title | [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) | "Cubic2D Window" | The initial title of the window. |
| WindowMode | [WindowMode](https://github.com/ohtrobinson/Cubic2D/wiki/Enum-WindowMode) | Windowed | The initial [WindowMode](https://github.com/ohtrobinson/Cubic2D/wiki/Enum-WindowMode) of the window.
| Resizable | [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean) | false | If true, the window will be resizable. |
| VSync | [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean) | true | If true, the graphics device will attempt to sync to vertical refresh. |
| TargetFps | [UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32) | 60 | The FPS (frames per second) the game will attempt to run at. If the value is 0, the game will **not** limit the FPS |
| Location | [Point](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.point) | Centered | The starting location of the window. If you **do not** set this value, the window will start centered on the primary monitor. |
| StartVisible | [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean) | true | If false, the window will remain closed until GameWindow.Visible is set to true. |
| Api | [GraphicsApi](https://github.com/ohtrobinson/Cubic2D/wiki/Enum-GraphicsApi) | Default | Set the graphics API Cubic should use. If you don't know which, leave this value, and Cubic will work out which one to use for you.
| AudioChannels | [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32) | 32 | The number of channels the [AudioDevice](https://github.com/ohtrobinson/Cubic2D/wiki/Class-AudioDevice) will have.
