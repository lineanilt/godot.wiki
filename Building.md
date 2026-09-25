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

Make sure to read the [original documentation](https://docs.godotengine.org/en/3.6/development/compiling/index.html).

And [this](https://docs.godotengine.org/en/3.6/development/compiling/compiling_with_mono.html) for Mono.