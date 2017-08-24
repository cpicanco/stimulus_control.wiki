1. follow the [zeromq installation instructions](http://www.zeromq.org), section "To build on UNIX-like systems";

```bash
sudo apt-get install libtool-bin
git clone https://github.com/zeromq/zeromq3-x
cd zeromq3-x
./autogen.sh
./configure --enable-static
make
sudo make install
sudo ldconfig
```

2. to install the python bindings (necessary to the Pupil Server side), use a command that will not mess up with your custom zeromq setup:

```bash
# https://github.com/zeromq/pyzmq
pip install --no-use-wheel pyzmq
```