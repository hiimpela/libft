*This project has been created as part of the 42 curriculum by mwisniew.*

# Libft - Your very first own library

## Description
Libft is the foundational project of the 42 core curriculum. The goal of this project is to code a C library from scratch that consolidates various general-purpose functions. While it includes reimplementing standard C library (libc) functions, it goes much further by introducing additional utility functions for string and memory manipulation, as well as a complete set of functions to handle linked lists.

In C programming, developers heavily rely on standard library functions. However, at 42, the use of these standard functions is strictly forbidden in early projects to ensure a deep, ground-up understanding of how data manipulation, memory management, and algorithms work under the hood. Moving forward, this custom `libft.a` archive will serve as the primary utility toolkit for almost all future C projects in the curriculum.

## Instructions
The library is written entirely in C and compiles into a static library archive (`libft.a`). 

### Compilation
To compile the library, clone the repository, navigate to the root directory, and run the standard `make` command. The provided `Makefile` compiles all `.c` files using the `cc` compiler with the mandatory strict flags: `-Wall`, `-Wextra`, and `-Werror`.

```bash
git clone git@vogsphere.42warsaw.pl:vogsphere/intra-uuid-8f504d46-6e0f-4771-9e5e-05a0ed73d9fd-7470264-mwisniew libft
cd libft
make
```

### Makefile Rules
* `make` (or `make all`): Compiles the core functions and builds the `libft.a` static library.
* `make clean`: Removes all compiled object (`.o`) files, keeping the directory clean.
* `make fclean`: Executes `clean` and additionally removes the compiled `libft.a` binary.
* `make re`: Fully cleans the directory (`fclean`) and recompiles the entire library from scratch.

### Usage in Projects
To use Libft in your own projects, include the header in your C files:
```c
#include "libft.h"
```
And compile your project with the library:
```bash
cc my_program.c -L. -lft -o my_program
```

## Detailed Library Description
The library is divided into three main parts as dictated by the project subject:

### Part 1: Libc Functions
These are direct reimplementations of standard C library functions. They share the same prototypes and behaviors as the originals found in `man 3`.
* **Character Classification:** `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`
* **Character Manipulation:** `ft_toupper`, `ft_tolower`
* **String Examination & Manipulation:** `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`
* **Memory Manipulation:** `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`
* **Conversion & Memory Allocation:** `ft_atoi`, `ft_calloc`, `ft_strdup`

### Part 2: Additional Functions
These functions are not strictly part of the standard libc but are essential utilities for handling strings, dynamic memory, and output formatting.
* `ft_substr` - Extracts a substring from a string given a start index and max length.
* `ft_strjoin` - Concatenates two strings into a newly allocated string.
* `ft_strtrim` - Removes specified characters from the beginning and end of a string.
* `ft_split` - Splits a string into an array of strings using a specified delimiter character.
* `ft_itoa` - Converts an integer into a newly allocated string representation.
* `ft_strmapi` - Applies a function to each character of a string, creating a new string from the results.
* `ft_striteri` - Applies a function to each character of a string, modifying the string in place.
* `ft_putchar_fd` - Outputs a character to a specified file descriptor.
* `ft_putstr_fd` - Outputs a string to a specified file descriptor.
* `ft_putendl_fd` - Outputs a string to a specified file descriptor, followed by a newline.
* `ft_putnbr_fd` - Outputs an integer to a specified file descriptor.

### Part 3: Linked List Functions
A dedicated set of functions to initialize, manipulate, and iterate through a custom linked list structure. It uses the following structural definition:
```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}   t_list;
```
* `ft_lstnew` - Creates a new list node.
* `ft_lstadd_front` - Adds a new node to the beginning of a list.
* `ft_lstsize` - Counts the number of nodes in a list.
* `ft_lstlast` - Returns the last node of a list.
* `ft_lstadd_back` - Adds a new node to the end of a list.
* `ft_lstdelone` - Frees the memory of a node's content and the node itself.
* `ft_lstclear` - Deletes and frees a given node and all of its successors.
* `ft_lstiter` - Iterates through a list and applies a function to the content of each node.
* `ft_lstmap` - Iterates through a list, applying a function to create a completely new, modified list.

## Resources
* **System Manuals:** The primary resource for rebuilding the libc functions was the standard Unix manual pages (accessed via `man <function_name>`). These were heavily referenced to ensure exact compliance with the original edge cases, return values, and expected undefined behaviors.
* **AI Usage:** Per the 42 AI usage guidelines for foundational learning phases, AI was **not** used to write, generate, or debug the C source code, algorithms, or logic for this library. AI (specifically an LLM) was used *only* to assist in drafting, structuring, and formatting this `README.md` file to concisely present the project information.
