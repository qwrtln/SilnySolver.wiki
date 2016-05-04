#Welcome to the SilnySolver wiki!

We keep track of our work on [Trello board](https://trello.com/b/VIoHK8fY/silnysolver).

Our documentation can be found on [Google drive](https://drive.google.com/open?id=0B94CzhkYjZMdcjdtWnRTZThqcTA)

Here's our [Gerrit](http://gerrit.megacinol.duckdns.org/) for code review.

Here are some Git aliases that we use:

    lg = log --graph --pretty=format:'%C(bold green)%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative

    lgd = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(bold yellow)%d%C(reset)%n''          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)' --all

    aliases = !git config --get-regexp 'alias.*' | colrm 1 6 | sed 's/[ ]/ = /'

    " This one is our own:
    deliver = !bash .deliveryCheck.sh


##List of helpful tools:
* [GDB](https://www.gnu.org/software/gdb/) - for finding segmentation faults
* [Valgrind](http://valgrind.org/) - for detecting memory leaks