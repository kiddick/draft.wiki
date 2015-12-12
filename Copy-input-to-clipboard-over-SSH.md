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