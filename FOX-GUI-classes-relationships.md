## GslShellApp

It inherits from FXApp so it is essentially an FXApp.

### Function

To be written.

### Contains

Includes the following member variables:

- fox_gsl_shell m_engine
- FXGUISignal* m_signal_request
- lua_request m_request
- LuaConsole* m_console
- io_redirect m_redirect

## LuaConsole

Inherits from Notebook.

Includes, most notably, the following variables:

- gsl_shell_thread* m_engine
- lua_io_thread* m_lua_io_thread

## GslShellWindow

Inherits from FXMainWindow.

Includes, most notably, a pointer to a LuaConsole.

### Function

Manage a FXMainWindow that contains a LuaConsole Window. this latter it is a Notebook that in turns is a FXPacker.

## Notebook

Inherits from FXPacker.

## Other

gsl_shell_threads inherits from gsl_shell. Add methods to execute the gsl_shell state in a separate thread. Overrides the methods before_eval(), restart_callback(), quit_callback().

The method start() starts a new thread. It basically calls init() methods from gsl_shell and run() from gsl_shell_thread.

The method run() execute a loop:

- wait for a request
- execute before_eval()
- process the request using process_request() method

Overall the system uses locks to synchronize the gsl_shell thread with the main thread performing the request.

There are some "special" requests: exit and restart.