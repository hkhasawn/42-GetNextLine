*This activity has been created as part of the 42 curriculum by hkhasawn.*

# get_next_line

## Description
The **get_next_line** project consists of writing a function that returns a line read from a file descriptor.  
Calling this function repeatedly allows reading a file (or standard input) **line by line**, until the end of file is reached.

This project introduces the concept of **static variables** in C and focuses on efficient reading, correct memory management, and handling multiple buffer sizes.

## Build and run

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o gnl
./gnl file.txt
```

Recovered original sources from Git HEAD. Basic file-reading tests passed with buffer sizes 1, 42 and 1024. Full evaluation not performed.
