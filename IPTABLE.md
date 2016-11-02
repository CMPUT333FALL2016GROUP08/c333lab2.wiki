#REJECT vs. DROP
http://www.chiark.greenend.org.uk/~peterb/network/drop-vs-reject

    An experiment on Linux gives 0.01seconds for a REJECT to give an application error from a TCP connection, but 189 seconds for DROP

http://serverfault.com/questions/157375/reject-vs-drop-when-using-iptables

    As a general rule, use REJECT when you want the other end to know the port is unreachable' use DROP for connections to hosts you don't want people to see.