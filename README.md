# CISC471 Compiler Project

## Description
This is part of the compiler project for cisc471.
The project lowers from a lisp-like syntax to llvm ir.

## Running the compiler

Running an indivigual file
```console
python "src/main.py" "file.txt" --run
```

All options
```console
usage: 471c [-h] [-o OUTPUT] [--run] [--args [ARGS ...]] input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT
  --run
  --args [ARGS ...]
```

## Examples

Divides the input number by 4
```lisp
(program (n) (/ 4 n))
```

Calculates the first n numbers of fibannacci
```lisp
(program (n)
  (let ((x n)
        (a (cell 0))   
        // F(0)
        (b (cell 1))
        // F(1)   
        (i (cell 0)))
    (begin
      (while (< (^ i) x)
        (let ((temp (^ b)))
          (begin
            (:= b (+ (^ a) (^ b)))  
            // b = a + b
            (:= a temp)             
            // a = old b
            (:= i (+ (^ i) 1))
          )
        )
      )
      (^ a)
    )
  )
)
```

## Prerequisites

1. Install `git`: https://git-scm.com/downloads

2. Install `uv`: https://docs.astral.sh/uv/getting-started/installation/

3. Install `python`: 

    ```console
    uv python install
    ```

## Installation

1. Clone the repository

2. Install pre-commit hooks
    ```console
    471c$ uv run pre-commit install
    ```

3. Install dependencies:
    ```console
    471c$ uv sync
    ```

# Usage

* Run tests

    ```console
    471c$ uv run pytest
    ```

    Test report is in `report.html`.
    Coverage report is in `htmlcov/index.html`.
