- Proton 3.16-6
- Gallium Nine (https://github.com/sarnex/wine-d3d9-patches)
- Path of Exile dx11 patch (https://bugs.winehq.org/show_bug.cgi?id=42695)
- Force wined3d11 if there's no Vulkan support ([#1749](https://github.com/ValveSoftware/Proton/pull/1749))
- Enable ffmpeg by default and build FAudio with it : ([#2082](https://github.com/ValveSoftware/Proton/pull/2082))
- GLSL toggle to disable GLSL shaders and use ARB shaders instead (to reduce stuttering with wined3d)
- Environment variables : 
  + `PROTON_USE_GALLIUM_NINE=1`
  + `PROTON_GALLIUM_NINE_MODULEPATH="/usr/lib32/d3d/d3dadapter9.so.1:/usr/lib64/d3d/d3dadapter9.so.1"`
    + to optionally set the path to the `d3dadapter9.so.1`
  + `PROTON_NO_GLSL=1`