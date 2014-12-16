A new scheme "signal" is added to R3 for Linux. It's implemented with POSIX APIs, so should be fairly easy to port it to other POSIX systems.

### Actions
The signal port only supports these actions:
 * open

A signal port can be open by:

`
p: open [scheme: 'signal mask: [all]]
`

or

`
p: open signal:// ;with mask: default to [all]
`

Where "mask" should be a block of the signals to be caught. Supported signals include:

`sigalrm sigabrt sigbus sigchld sigcont sigfpe sighup sigill sigint sigkill sigpipe
sigquit sigsegv sigstop sigterm sigtstp sigttin sigttou sigusr1 sigusr2 sigpoll 
sigprof sigsys sigtrap sigurg sigvtalrm sigxcpu sigxfsz
`

The special word "**all**" is a shorthand to include all signals.

When the port is open, the signals specified in "mask" will be blocked. So the internal signal handlers will not be called any longer. So don't be surprised if you include "sighup", "sigint", or "sigterm" in the mask and the interpreter didn't halt when these signals were caught.

 * open?

To check if a signal port is open


 * close

Close the port, and unblock the signals, and the internal handler is restored.

 * read

Read signals from port, if there are signals pending, the result would be a block of signal objects:

```
[
    make object! [
        signal-no: 15
        code: 0
        source-pid: 16241
        source-uid: 1000
    ]
]
```

The fields in the object correspond to the fields in _siginfo_t_ (Please refer to https://www.mkssoftware.com/docs/man5/siginfo_t.5.asp or man page of sigaction for the definition of this type)

### Example

Below is an example script:

```
s-p: open [scheme: 'signal mask: [sighup sigterm]]

s-p/awake: func [evt][
	switch evt/type [
		read [
			print ["read signals:" mold evt/port/data]
			foreach sig evt/port/data [
				if found? find [15] sig/signal-no [
					print ["quitting because of SIGTERM"]
					quit
				]
			]
			clear evt/port/data
			read evt/port
		]
	][
		print ["unhandled events" mold evt]
	]
]

read s-p

forever [
	wait [s-p 10]
]
```