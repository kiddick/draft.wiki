[Copy input to clipboard over SSH?](http://unix.stackexchange.com/questions/16694/copy-input-to-clipboard-over-ssh)

```
pwd | xclip
```

[xclip(1): CLI to X selections - Linux man page](http://linux.die.net/man/1/xclip)

X forwarding should be enabled.

ssh -X (-Y) username@hostname

Some info about security:

* [X Forwarding (SSH, The Secure Shell: The Definitive Guide)](http://docstore.mik.ua/orelly/networking_2ndEd/ssh/ch09_03.htm)
* [xorg - What is the difference between `ssh -Y` (trusted X11 forwarding) and `ssh -X` (untrusted X11 forwarding)? - Ask Ubuntu](http://askubuntu.com/questions/35512/what-is-the-difference-between-ssh-y-trusted-x11-forwarding-and-ssh-x-u)
* [linux - Security Concerns with X11 Forwarding - Information Security Stack Exchange](https://security.stackexchange.com/questions/14815/security-concerns-with-x11-forwarding)

But some issues with exiting from `ssh` due to design of `xclip`:

> This behavior is a design-conditional of X11, since there "is no X selection buffer. The selection mechanism in X11 is an interclient communication mediated by the X server each time any program wishes to know the selection contents [...]. In order to implement modification of the selection(s) (in input, keep and exchange modes) [these programs detach] from the terminal, spawning a child process to supply the new selection(s) on demand. This child exits immediately when any other program takes over the selection(s)" -- from the xsel man-page`

[githooks - Git pre-push hook hangs after piping to xclip - Stack Overflow](http://stackoverflow.com/questions/31855090/git-pre-push-hook-hangs-after-piping-to-xclip)

Solution:
manually stop `xclip` before logout.

```
function onexit { pkill -f xclip; }; trap onexit EXIT
```

[linux - Actions before logout from ssh session - Super User](http://superuser.com/questions/1012596/actions-before-logout-from-ssh-session)

> "cat file | xclip" only copy the content to the 'X' clipboard, if you want to paste somewhere else other than a 'X' application, try this one: "cat file | xclip -selection clipboard"

[cat file | xclip -selection clipboard](http://stackoverflow.com/questions/5130968/how-can-i-copy-the-output-of-a-command-directly-into-my-clipboard#comment5756225_5130969)

Solution:

```
alias cclip='xclip -selection clipboard'
```

[linux - How can I copy the output of a command directly into my clipboard? - Stack Overflow](http://stackoverflow.com/questions/5130968/how-can-i-copy-the-output-of-a-command-directly-into-my-clipboard/28731809#28731809)

* [command line - How to target multiple selections with xclip - Unix & Linux Stack Exchange](http://unix.stackexchange.com/questions/69111/how-to-target-multiple-selections-with-xclip)

*[Accessing the system clipboard - Vim Tips Wiki - Wikia](http://vim.wikia.com/wiki/Accessing_the_system_clipboard)