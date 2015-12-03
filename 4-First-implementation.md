We created our first running prototype, which simulating random movement from ants. This basic implementation shows a 2D environment, which was programmed in C++ with the SFML graphics library. With this basic approach, we can start quickly realising our ideas, testing algorithms but expand it in the future.

The installation of the library via Debian is
`sudo apt-get install libsfml-dev`

For compiling main.cpp
`g++ -c main.cpp`
`g++ main.o -o sfml-app -lsfml-graphics -lsfml-window -lsfml-system`

You will find the code in this repository.

Starting the program with
`./sfml-app`

## Windows

There's also a Windows version of the sfml library, downloadable on their [web page](http://www.sfml-dev.org/download/sfml/2.3.2/). Using Visual Studio and the correct library version, the code can also be compiled and run on Windows.