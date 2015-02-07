Welcome to the validation_project wiki!

## Compiling from Source.

### Linux

1) Install [Lazarus 1.2.6](http://www.lazarus.freepascal.org/);

2) Install the bass library:

- take note of your cpu bits (32 or 64)
- find the location of the bass library (see 'dependency/lbass' folder)
- choose the 32 or the 64 bit version
- to copy the bass library to the local system you can type in terminal:
 
> cd 'bass lib location'

> sudo cp libbass.so /usr/local/lib

- gives permissions to the library

> sudo chmod a+rx /usr/local/lib/libbass.so

- configuration

> sudo ldconfig

3) Done!


