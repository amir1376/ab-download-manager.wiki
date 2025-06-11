On some systems, you might experience UI-related issues such as lag, flickering, or a black screen.

One possible cause of these issues is your system’s graphics environment.
This app uses [Compose Multiplatform](https://github.com/JetBrains/compose-multiplatform) for its graphical interface. You can try switching the rendering backend by setting the `SKIKO_RENDER_API` environment variable.

possible values for are
- `OPENGL` (default for Windows, Linux)
- `DIRECT3D` (uses DirectX, it only available in Windows)
- `METAL` (default for macOS, it only available in macOS)
- `SOFTWARE` (Software rendering)
- `SOFTWARE_COMPAT`
- `SOFTWARE_FAST`


For example 
```
SKIKO_RENDER_API=SOFTWARE_FAST
```

After setting the variable, make sure the app is fully closed before launching it again.