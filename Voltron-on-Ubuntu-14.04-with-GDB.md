# Voltron on Ubuntu with GDB

Ubuntu (at least 14.04) comes with Python versions 2 and 3. GDB is linked with Python 3, but `/usr/bin/python` points to Python 2 (and always will, apparently). In order to get Voltron to work you'll need to install Voltron to the Python 3 packages directory as follows:

    $ sudo apt-get install libreadline6-dev python3-dev python3-setuptools python3-yaml
    $ cd voltron
    $ sudo python3 setup.py install
