Brain is accessible via SSH (command-line) and X2Go (graphical environment). For tasks involving batch operations, SSH connections are preferred. You simply connect, queue your job, and logout. For interactive operations, the method of connection will depend on the software you wish to use. If your toolchain (or pipeline) is consists of command-line software, SSH may offer a better (more responsive) experience. However, if you need to use a graphical application, such as RStudio, you'll need to use X2Go.

**NOTE:** Regardless of the method you use, for interactive sessions, a session is typically limited to running one job at a time. However, you may run multiple jobs under the same session, if you use a utility like [Screen](https://www.gnu.org/software/screen/) within the session.

For security purposes, access to Brain is restricted by user, group, and IP address. Direct access is permitted from DEOHS desktop computers, and remote computing environments. For off-campus access, you'll need to establish an SSH session via Vector, either as a shell or tunnel.

## SSH

SSH is the primary means of accessing Brain. You are free to use any SSH client you like. For Windows users, this will typically be PuTTY. For Apple users, the builtin OpenSSH client is most popular.

* Host / Server: brain.deohs.washington.edu
* Username: Your UW NetID
* Password: Your UW NetID Password

Below are some guides on using common SSH clients:

* [PuTTY: Getting Started](https://the.earth.li/~sgtatham/putty/0.71/htmldoc/Chapter2.html#gs)
* [How to SSH on Mac with the Native SSH Client](http://osxdaily.com/2017/04/28/howto-ssh-client-mac/)

**NOTE:** If you find that your SSH session disconnects after being idle for a period of time, you can try enabling the keepalive feature of your SSH client. In PuTTY, you'll find this under Connection > "Sending of null packets to keep session active". A setting of 300 to 600 seconds is reasonable.

## X2Go