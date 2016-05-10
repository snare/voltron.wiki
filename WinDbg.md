Voltron support for WinDbg is implemented by way of the [PyKD](https://pykd.codeplex.com/) module.

1. Install WinDbg via Windows SDK

2. Download the zip of the latest release of [PyKD](https://pykd.codeplex.com/releases/view/614442)

3. Install the PyKD module. If you know how to do this properly (install it to the WinDbg extensions dir, which I gave up on because it didn't want to work on my system), then do it. I just load it in WinDbg by absolute path.

4. Install the PyKD Python wheel with pip:

    > pip install /path/to/pykd-0.3.0.38-py2-none-win_amd64.whl

5. Start WinDbg or CDB

6. Load PyKD:
    
    > .load C:\path\to\pykd.pyd

7. Initialise Voltron:

    > !py --global C:\path\to\voltron\entry.py

Or launch CDB, load PyKD and init Voltron in one command:

    > cdb -c '.load C:\pykd.pyd ; !py --global C:\Users\admin\voltron\voltron\entry.py' calc

## Troubleshooting

1. Make sure you have the same bitness versions of Python and PyKD (possibly WinDbg but I don't think there's an option).

2. Make sure you've installed the PyKD Python wheel.

3. You will need [curses](http://www.lfd.uci.edu/~gohlke/pythonlibs/#curses) for Windows