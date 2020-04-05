## lua-gsl

The lua-gsl.h and lua-gsl.c implements support for the gsl_shell_state struct.

In lua-gsl.c essentially we:

- create a lua_State (gsl_shell_open function)
- manage the two mutexes that are included in the gsl_shell_state struct
- call the gsl_set_error_handler_off() function (in the function luaopen_gsl)
- set an extern reference to a gdt function so that the gdt static library is not discarded at link time