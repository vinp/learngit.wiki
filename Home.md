Welcome to the learngit wiki!

Refer to following 'tail' [command reference](https://ss64.com/bash/tail.html) for the exercise. Try to keep the format same for headers and code snippets.

# tail

Output the last part of files, print the last part (10 lines by default) of each FILE; 
tail reads from standard input if no files are given or when given a FILE of -

## Syntax
      tail [options]... [file]...

### Key
`-c, --bytes=K`  
 Output the last K bytes; alternatively, use -c +K to output bytes starting with the Kth of each file.

`-f, --follow[={name|descriptor}]`  
     Output appended data as the file grows; -f, --follow, and --follow=descriptor are equivalent

   `-F`
       Same as --follow=name --retry 

   `-n, --lines=K`  
       Output the last K lines, instead of the last 10; or use -n +K to output lines starting with the Kth 

   `--max-unchanged-stats=N`  
       With --follow=name, reopen a FILE which has not changed size after N (default 5) iterations
       to see if it has been unlinked or renamed (this is the usual case of rotated log files).
       With inotify, this option is rarely useful. 

   `--pid=PID`  
       With -f, terminate after process ID, PID dies 

   `-q, --quiet, --silent`  
       Never output headers giving file names 

   `--retry`  
       Keep trying to open a file even when it is or becomes inaccessible;
       useful when following by name, i.e., with --follow=name

   `-s, --sleep-interval=N`  
       With -f, sleep for approximately N seconds (default 1.0) between iterations. 
       With inotify and --pid=P, check process P at least once every N seconds. 

   `-v, --verbose`  
       Always output headers giving file names 

   `--help`  
       Display this help and exit 

   `--version`  
       Output version information and exit. If more than one FILE is specified, `tail' prints a one-line header consisting of ==> FILE NAME <== before the output for each FILE.

K (the number of bytes or lines) can have a multiplier suffix: b 512, kB 1000, K 1024, MB 1000*1000, M 1024*1024, GB 1000*1000*1000, G 1024*1024*1024, and so on for T, P, E, Z, Y.




