Let's make function `hello` in minqlx module. At first lets assume, that it does not take any arguments.

Open `python_embed.c` and find definition of `minqlxMethods[]`.

```
static PyMethodDef minqlxMethods[] = {
    {"player_info", PyMinqlx_PlayerInfo, METH_VARARGS,
     "Returns a dictionary with information about a player by ID."},
    // ...
    {NULL, NULL, 0, NULL}
};
```

In Python definitions it is called `method table`. It defines methods, that will be implemented in minqlx module. Every item in this table has next fields:
1. name of the method
2. pointer to the C implementation
3. flag bits indicating how the call should be constructed
4. points to the contents of the docstring
