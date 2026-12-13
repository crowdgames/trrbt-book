# Scoph as a C Library

`scoph-ffi` is a subcrate in the repository meant to expose Scoph's API to the C programming language.
To compile scoph-ffi with `make`, first install [cbindgen](https://github.com/mozilla/cbindgen) as a binary in your PATH, clone the repository and run:
```sh
make scoph
```
This builds the static library and creates the header file with cbindgen.

## Using the C API
We assume that you have a build system set up to compile `libscoph.a` and a single source file `main.c`. 
In `main.c`, you can use this template code:
```c
#include "scoph.h"
#include <stdio.h>

#define DEFAULT_LAYER "main"

#define TRY(s)                                                                 \
  do {                                                                         \
    ScophError code = s;                                                       \
    if (code) {                                                                \
      printf("Scoph Error (%s:%d): %s\n", __FILE__, __LINE__,                  \
             scoph_strerror(code));                                            \
      scoph_intrp_free(&ttt);                                                  \
      exit(1);                                                                 \
    }                                                                          \
  } while (0);


int main() {
    return 0;
}
```

The `TRY` macro acts as our default handler for when scoph encounters an error. 
Because we're in C, we cannot handle errors the same way as rust. So when we encounter an error, we'll print the error's location and type, perform some cleanup, 
and exit with an error code.

## Running Your Program

At the top of `main.c`, write:
```c
ScophIntrp *intrp;
TRY(scoph_intrp_load(&intrp, "path/to/game.json"))
```

A `ScophIntrp` is a wrapper type over a `scoph::prelude::Interpreter` so we can use it in C. 
Using the function `scoph_intrp_load`, we instantiate an interpreter into the pointer we provided. We wrap this in `TRY` so we can see where it fails.

There's also `scoph_intrp_load_json` which will instantiate the interpreter directly from text:
```c
TRY(scoph_intrp_load_json(&intrp, "{ /* your game's JSON code here */ }"))
```

You'll need to startup the interpreter before you attempt to run your program:
```c
ScophIntrp *intrp;
TRY(scoph_intrp_load(&intrp, "path/to/game.json"))

const char *name;
const char *desc;
TRY(scoph_intrp_startup(intrp, &name, &desc))
```
The name and description of your program will be put into these pointers should you need them. 
Now that we've called startup on the interpreter, we can begin running the program. Add this to `main.c`:
```c
ScophIntrp *intrp;
TRY(scoph_intrp_load(&intrp, "path/to/game.json"))

const char *name;
const char *desc;
TRY(scoph_intrp_startup(intrp, &name, &desc))

while (1) {
    ScophIntrpResult res;
    TRY(scoph_intrp_step(intrp, &res))
    
    if (res == Finished) {
        break;
    }
}
```
Here we've added a loop that will run our program until it finishes. We check this via the enum `ScophIntrpResult`:
```c
/**
 * The current status of a scoph interpreter
 */
typedef enum ScophIntrpResult {
  /**
   * The default state of an interpreter, means the program hasn't started running yet
   */
  Unstarted,
  /**
   * The interpreter is still running and hasn't finished
   */
  InProgress,
  /**
   * The interpreter encountered an error and can no longer run
   */
  Failed,
  /**
   * The interpreter is finished running the game. Either by completing running the tree or
   * finding a winner.
   */
  Finished,
  /**
   * The interpreter has stepped into a "player" node, and the user must help the player make a
   * choice. See [scoph_view_choices] and [scoph_make_choice]
   */
  WaitingForChoice,
} ScophIntrpResult;
```

## Viewing The Board's State

To view the board's contents, you can first start by getting its size.
In the while loop from before, add this before the if statement:
```c
unsigned int width, height;
TRY(scoph_board_size(intrp, &width, &height))
```

Then you can iterate through the board's cells like so:
```c
for (int y = 0; y < height; y++) {
    for (int x = 0; x < width; x++) {
        const char *cell;
        TRY(scoph_get_board_cell(intrp, "main", &cell, x, y))
        printf("%s ", cell);
    }
    printf("\n")
}
```

`scoph_get_board_cell` will get the cell at the provided layer (in this case `"main"`), coordinate (`x` and `y`), and place it into a pointer variable (`cell`).
Then you can read the contents like any other C string.
