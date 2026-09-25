### Building

You can build this just like a regular Godot build, as stated in the README.

For future builds, I'm going to compile in a Ubuntu 20 container. 
If you just want to use the engine, you can just download pre-builts.

If you actually want to compile, it'll be roughly the same as vanilla.

Here's an easy way to build it in a container (Distrobox):
1. Run `distrobox create -i ubuntu:20.04 -n builder-20` to create the container. 
###### You might get an error related to perms. Try running `sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 $USER` before trying to create the container. 
2. Run `distrobox enter builder-20` to, well, enter the container.
3. Inside the container, install the dependencies: 
```bash
sudo apt update
sudo apt install -y scons build-essential pkg-config libx11-dev libxcursor-dev \
    libxinerama-dev libgl1-mesa-dev libglu-dev libasound2-dev libpulse-dev \
    libudev-dev libxi-dev libxrandr-dev clang lld ccache git 

# For Mono
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

sudo apt update
sudo apt install -y pkg-config mono-devel dotnet-sdk-8.0 libmonosgen*
```
4. You can now build it. Here's an example for the Linux editor: `scons -j4 platform=x11 target=release_debug use_llvm=yes linker=lld use_ccache=yes module_mono_enabled=yes mono_glue=yes mono_static=yes copy_mono_root=yes`

---
### Mono

If you compile Mono, you'll likely face a problem involving the 16-bit shadows thing on Viewports (this is a one-time issue, however).

Specifically, this:
```plaintext
  /home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/Generated/GodotObjects/Viewport.cs(1786,47): error CS1001: Identifier expected [/home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/GodotSharp.csproj]
  /home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/Generated/GodotObjects/Viewport.cs(1786,47): error CS1003: Syntax error, ',' expected [/home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/GodotSharp.csproj]
  /home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/Generated/GodotObjects/Viewport.cs(1786,49): error CS1003: Syntax error, ',' expected [/home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/GodotSharp.csproj]
  /home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/Generated/GodotObjects/Viewport.cs(1786,53): error CS1001: Identifier expected [/home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/GodotSharp.csproj]
  /home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/Generated/GodotObjects/Viewport.cs(1788,81): error CS1003: Syntax error, ',' expected [/home/runner/work/godot/godot/modules/mono/glue/GodotSharp/GodotSharp/GodotSharp.csproj]
```
This occurs due to a syntax error from the 16-bit shadows PR.
###### I _could_ just change the ClassDB declaration of it but I'm lazy, and this is, like I said, a one-time error. But you'll likely face another problem with it when generating the API `json` for `godot-cpp`. You can solve it similarly, though, and it's _also_ a one-time error.

You can fix it by doing the following.
1. Open `modules/mono/glue/GodotSharp/GodotSharp/Generated/GodotObjects/Viewport.cs` in a script editor.
2. Find `public void SetShadowAtlas16Bits()`.
3. Change `(bool 16Bits)` to `(bool _16Bits)` or really just any variable name that doesn't start with a number or special character.
4. Swap `16Bits` inside `NativeCalls.godot_icall_1_16(method_bind_83, Object.GetPtr(this), 16Bits);` for the new variable name.
5. Save it and rebuild.


You have to do this again when you rebuild Glue.