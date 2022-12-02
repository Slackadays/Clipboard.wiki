Clipboard uses CMake to compile. You will also need a compiler that supports the C++20 standard to compile Clipboard. There are no external dependencies to install. If you installed CMake and a suitable compiler, you likely have all the other build tools needed to compile. 

# Clone the Clipboard repo

`git clone https://github.com/slackadays/Clipboard`

# Setup CMake files

Apply CMake to the `src` directory. If you just cloned Clipboard...

`cmake Clipboard/src`

# Compile with CMake

`cmake --build .`

This will let CMake automatically find a compatible build system.

# Install Clipboard

This will copy the `clipboard` binary file to `/usr/bin` and automatically create a symlink to this new file with name `cb`, also in `/usr/bin`. TODO: Change this behavior for Windows and other platforms without `/usr/bin`.