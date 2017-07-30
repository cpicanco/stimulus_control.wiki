1. follow the [zeromq installation instructions](http://www.zeromq.org), section "To build on UNIX-like systems";

```
git clone https://github.com/zeromq/libzmq.git
cd libzmq
./autogen.sh
./configure --enable-static
make
sudo make install
ldconfig
```

2. to install the python bindings (necessary to the Pupil Server side), use a command that will not mess up with your custom zeromq setup:

```bash
# https://github.com/zeromq/pyzmq
pip install --no-use-wheel pyzmq
```