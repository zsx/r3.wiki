CALL in R3 has recently gained I/O redirection and asynchronous (as in R2) subprocess support, which also brings some changes to its old behavior. This page is trying to document its current behavior.

```
>> ? call
USAGE:
	CALL command /wait /console /shell /info /input in /output out /error err

DESCRIPTION:
	Run another program; return immediately.
	CALL is a native value.

ARGUMENTS:
	command -- An OS-local command line, quoted as necessary (string! block!)

REFINEMENTS:
	/wait -- Wait for command to terminate before returning
	/console -- Runs command with I/O redirected to console
	/shell -- Forces command to be run from shell
	/info -- Returns process information object
	/input
		in -- Redirects stdin to in (string! binary! file! none!)
	/output
		out -- Redirects stdout to out (string! binary! file! none!)
	/error
		err -- Redirects stderr to err (string! binary! file! none!)
```

## Argument
The argument could be a string, a block or a file path.
* string!

When it's a string, if /shell is not specified, it needs to be the path to the executable file on Linux (or a  command string on Windows), if it's not an absolute path, the OS executable path will be searched.

* block!

NOTE, this is only implemented on Linux.

When it's a block, the first element in the block should be the file (string! or file!), and the rest of the block should be the arguments to the command.

* file!

When it's a file, it's the path to the executable.

## Return value

The return value depends on the refinements /info and /wait:

* /wait

Exit code from the subprocess

* /info

An object about the subprocess

* /wait and /info

An object about the subprocess with "exit-code" field

* neither of them specified

The subprocess ID

## Refinements
* /wait
This blocks the calling process until the child process exits. This refinement is implied if any of the /input, /output, or /error is specified.

* /console
NOT implemented yet.

* /shell

The provided command will be run from a shell (specified by $SHELL on Linux, and "cmd.exe" on Windows).

* /info

This tells CALL to return an object like:
```
make object! [
      id: ;process-id
      exit-code: ;exit-code from the subprocess, this field only exits when /wait is specified. 
]
```

* /input

This redirects the input of the subprocess to its argument, which could be a string, binary, file or none.

  - string!

This string will be passed to the subprocess' standard input, encoding conversion might be done (from REBOL internal representation to OS encoding).

  - binary!

The data will be passed to the subprocess' standard input as-is, no change at all. So, if (default) encoding conversion is not desirable, do the conversion in advance and pass in a binary.

  - file!

The content of the file will be passed to the subprocess' standard input as-is.

  - none!

The standard input of the subprocess is closed.

* /output

Similar to /input, but to capture the standard output from the subprocess.

* /error

Similar to /output, but to capture the standard error from the subprocess.

## Error

An error could be thrown if CALL fails, e.g. the executable can't be found, or permission denied, etc.