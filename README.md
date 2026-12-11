# opengl_wavefront_render

Does not yet support texture mapping oops

to compile and run:

1. Install the OpenGL development package for your system:
```
$ sudo apt install libgl-dev libglx-dev #Ubuntu/Debian
$ sudo dnf install mesa-libGL-devel #Fedora
$ sudo pacman -S mesa #Arch Linux
```
2. Run `$ cmake -S . -B build`
3. Run `$ cmake --build build/`
4. Instead of steps 2 and 3, you can run setup.sh to run those commands for you.
