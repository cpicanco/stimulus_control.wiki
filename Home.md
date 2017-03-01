Welcome to the Stimulus Control wiki!

### Compiling from Source.

#### All systems

- Install [VideoLan Player](http://www.videolan.org/vlc/index.html)

#### Linux

- Install [Lazarus 1.6] 64 bits (http://www.lazarus.freepascal.org/);
- Download the zip source or clone the repository;
- [Install](https://github.com/cpicanco/validation_project/wiki/How-to-install-the-bass-library-on-linux%3F) the bass library;

- [Install](https://github.com/cpicanco/validation_project/wiki/How-to-install-zeromq-on-linux%3F) zeromq;

- Done!

#### Windows 8 or later

- Install [Lazarus 1.6](http://www.lazarus.freepascal.org/) **32 bits** ;
- Install `EpikTimer` package and rebuild Lazarus, instructions here: http://wiki.freepascal.org/EpikTimer
- Install `GitHub Desktop` for windows: https://desktop.github.com/.
- Clone the repository using the `GitHub Desktop` (search google if you don't know what git clone is);
- go to the `stimulus_control` folder cloned.
- Copy the 32bits `*.dll` files (you can find them inside the `dependency` folder) to the `.exe` folder:
  - from `stimulus_control/dependency/lbass/windows/32/bass.dll` to `stimulus_control/bass.dll`
  - from `stimulus_control/dependency/libzmq/win10-32/libzmq.dll` to `stimulus_control/libzmq.dll`
  - from `stimulus_control/dependency/inpout32.dll` to `stimulus_control/inpout32.dll`

- Open Lazarus and press the play button or F9;
- Done!
