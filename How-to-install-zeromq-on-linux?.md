1. follow the [zeromq installation instructions](zeromq.org/area:download), section "To build on UNIX-like systems";

2. to install the python bindings (necessary to the Pupil Server side), use a command that will not mess up with your custom zeromq setup:

```bash
# https://github.com/zeromq/pyzmq
pip install --no-use-wheel pyzmq
```