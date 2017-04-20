Welcome to the Stimulus Control wiki!

# Compiling from Source.

## Linux

- Install [Lazarus 1.6.2] 64 bits (http://www.lazarus.freepascal.org/);
- Download the zip source or clone the repository;
- [Install](https://github.com/cpicanco/validation_project/wiki/How-to-install-the-bass-library-on-linux%3F) the bass library;

- [Install](https://github.com/cpicanco/validation_project/wiki/How-to-install-zeromq-on-linux%3F) zeromq;

- Done!

## Windows 8 or later

### Compiling
- Create an account on Github;
- Install `GitHub Desktop` for windows: https://desktop.github.com/.
- Associate your account to `Github Desktop`.
- Open `GitHub Shell` (it came with `Github Desktop`);
- Clone the repository by writing the following command in the `Github Shell` prompt:
```
git clone --recursive https://github.com/cpicanco/stimulus_control.git
```
- go to the `stimulus_control` cloned folder.
- Copy plataform specific (64 or 32 bits) `*.dll` files (you can find them inside the `dependency` folder) to the `.exe` folder, for example:
  - from `stimulus_control/dependency/lbass/windows/64/bass.dll` to `stimulus_control/bass.dll`
  - from `stimulus_control/dependency/libzmq/win10-64/libzmq.dll` to `stimulus_control/libzmq.dll`
  - from `stimulus_control/dependency/inpout32.dll` to `stimulus_control/inpout32.dll` (optional)
- Install [Lazarus 1.6.4](http://www.lazarus.freepascal.org/);
- Open Lazarus
- Choose the Build Mode of your platform (for example, `Windows64 release`);
- press the play button or F9;
- Done!

### Synchronizing

To synchronize your source code and be updated with recent changes:

- Open `GitHub Shell`;
- Write:
```
cd .\stimulus_control
git pull
```

**NOTE:** Install [Visual C++ redistributable 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) if necessary (libzmq dependency).

## Optional for all systems

- Install [VideoLan Player](http://www.videolan.org/vlc/index.html)
- Install `EpikTimer` package and rebuild Lazarus, instructions here: http://wiki.freepascal.org/EpikTimer
