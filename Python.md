
## Virtual environments

There is no need to use Python virtual environments for this project.

avoid using `sudo` with `pip` to avoid making a big mess, to where you may have to wipe and reinstall the operating system.

## Numpy

Error:

> libf77blas.so.3 cannot open shared object file

This means that Numpy was installed (probably via `pip`) without BLAS development libraries installed first.
The easiest way to handle this is to:

1. `pip uninstall numpy`
2. `apt install python3-numpy`
