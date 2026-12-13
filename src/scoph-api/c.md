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

ScophIntrp *intrp;

#define TRY(s)                                                                 \
  do {                                                                         \
    ScophError code = s;                                                       \
    if (code) {                                                                \
      printf("Scoph Error (%s:%d): %s\n", __FILE__, __LINE__,                  \
             scoph_strerror(code));                                            \
      scoph_intrp_free(&intrp);                                                \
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
TRY(scoph_intrp_load(&intrp, "path/to/game.json"))

const char *name;
const char *desc;
TRY(scoph_intrp_startup(intrp, &name, &desc))
```
The name and description of your program will be put into these pointers should you need them. 
Now that we've called startup on the interpreter, we can begin running the program. Add this to `main.c`:
```c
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

## Making Player Choices
Add another branch to the if statement in the loop:
```c
    if (res == Finished) {
        break;
    } else if (res == WaitingForPlayerChoice) {
        ScophPlayerChoices p;
        TRY(scoph_intrp_check_choices(intrp, &player_choices));
    }
```

Here, when the interpeter's status says that it's waiting for the player to make a choice,
we load it intro a `ScophPlayerChoices`.

```c
/**
 * Represents the set of choices that the interpreter is waiting for the player to pick
 */
typedef struct ScophPlayerChoices {
  const char *player_id;
  const struct PlayerChoices *choices;
} ScophPlayerChoices;
```
We have a field `player_id` telling us the id of the player making the choice. Then we have `choices` which is a special wrapper struct that contains
the patterns of our rewrites, and the coordinates of their matches.

Your rewrites will be in the same order as they are in the tree. If it was not matched on the board it will be excluded.
You can iterate through them like so:
```c
for (unsigned int choice_index; choice_index < scoph_choices_count(p); choice_index++) {
    Pattern lhs, rhs;
    scoph_choices_rewrites(&p, choice_index, &lhs, &rhs);

    // pattern viewing methods, same as the board viewing methods
    unsigned int pwidth, pheight;
    scoph_pattern_size(lhs, &pwidth, &pheight);

    const char *bottom_right_cell;
    TRY(scoph_pattern_cell(lhs, pwidth - 1, pheight - 1, "main", &bottom_right_cell))
    printf("Bottom right cell of the lhs pattern in rewrite %d: %s", choice_index, bottom_right_cell);

    // checking the matches of a rewrite
    for (unsigned int match_index = 0; 
        match_index < scoph_choices_match_count(&p.choices, choice_index); 
        match_index++) {
        unsigned int match_x, match_y;
        scoph_choices_coords(p.choices, choice_index, match_index, &match_x, &match_y);

        if (match_x == pwidth - 1 && match_y == pheight - 1) {
            // will apply this rewrite to the board and allow the game to continue
            TRY(scoph_intrp_player_choose(intrp, choice_index, match_index))
        }
    }
}
```

> [!NOTE]
> Rewrite nodes will only appear in your `PlayerChoices` iff their left-hand side matches at least once on the board.

## Viewing Outcomes

Finally, we need to view the outcome and associated player ID of the game when we get a `Finished` status.
To do this we'll initialize the struct `ScophOutcome`:
```c
typedef enum ScophOutcomeType {
  Win,
  Lose,
  Tie,
} ScophOutcomeType;

typedef struct ScophOutcome {
  enum ScophOutcomeType outcome;
  /**
   * Id of the player related to the outcome. Will be "nobody" if it's a tie
   */
  const char *player_id;
} ScophOutcome;
```

In the loops if statement with the branch, we'll add:
```c
    if (res == Finished) {
        ScophOutcome o;
        TRY(scoph_get_outcome(intrp, &o));
        
        if (o.outcome != Tie) {
            printf("Associated player ID is %s\n", o.player_id);
        }

        break;
    } else if (res == WaitingForPlayerChoice) {
        ScophPlayerChoices p;
        TRY(scoph_intrp_check_choices(intrp, &player_choices));
    }
```

## Conclusion

The C library is meant to make TRRBT more bindable to other platforms. However this comes at the cost of memory safety and more manual manipulation
of the interpreter. We are biased because Scoph is written in Rust, but we do recommend using it.

Happy coding!
