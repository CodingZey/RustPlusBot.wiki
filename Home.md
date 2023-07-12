Welcome to the RustPlusBot wiki!


*AUTOSTART*

To make a function auto start when running main.py remove `@rust_socket.command()` and `command: Command` from `def xy(command: Command)`

Finaly add `asyncio.create_task(xy())` at the end of the function it should look like this 

Without auto start: https://imgur.com/a/QW2oov4
With auto start: https://imgur.com/a/QW2oov4