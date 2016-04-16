1. Enable debug logging by putting the following in `~/.voltron/config`:

    ```
    general:
        debug_logging: true
    ```

2. Start some views:

    ```
    $ voltron v r
    $ voltron v d
    $ voltron v s
    ```

3. Run a session with the test inferior included in the Voltron package.

    ```
    $ lldb tests/inferior
    (lldb) voltron init
    (lldb) b main
    (lldb) run
    (lldb) stepi
    (lldb) stepi
    (lldb) stepi
    ```

4. Collect the log files generated at `~/.voltron/debugger.log` and `~/.voltron/main.log` and [open an issue](https://github.com/snare/voltron/issues) including the logs.
