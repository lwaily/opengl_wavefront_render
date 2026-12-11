# opengl_wavefront_render

does not yet support texture mapping oops

to compile and run:

1. Install the OpenGL development package for your system:

```
sudo apt install libgl-dev libglx-dev #Ubuntu/Debian
sudo dnf install mesa-libGL-devel #Fedora
sudo pacman -S mesa #Arch Linux
```

1. Run `$ cmake -S . -B build`
2. Run `$ cmake --build build/`
3. Instead of steps 2 and 3, you can run setup.sh to run those commands for you.
