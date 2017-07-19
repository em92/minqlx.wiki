## Requirements
These packages are required to compile minqlx library:
* `gcc`
* `make`
* `python3.5-dev`
* minqlx source (`git clone https://github.com/MinoMino/minqlx.git`)

Assuming that qlds is installed in `~/qlds/` directory.

## Implementing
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

In Python definitions it is called `method table`. It defines methods, that will be implemented in minqlx module. Every item in this table has next fields ([source](https://docs.python.org/3.5/c-api/structures.html#c.PyMethodDef)):
1. name of the method
2. pointer to the C implementation
3. flag bits indicating how the call should be constructed
4. points to the contents of the docstring

In our case we are going to implement method in `PyMinqlx_Hello` add this entry in `minqlxMethods`:

```
static PyObject* PyMinqlx_Hello(PyObject* self, PyObject* args) {

    SV_SendServerCommand(NULL, "print \"hello world!\"");

    Py_RETURN_NONE;
}

// ...

static PyMethodDef minqlxMethods[] = {
    // ...
    {"hello", PyMinqlx_Hello, METH_NOARGS,
    "Hello world function for minqlx"},
    // ...
    {NULL, NULL, 0, NULL}
};
```

## Compiling
```
make && cp -u ./bin/* ~/qlds/
```

## Testing
Make sure that:
* your steam_id has server owner privileges
* raw plugin is loaded

Spawn server, connect to it, in game chat enter `!eval minqlx.hello()` and if everything is ok, you will see hello world message.