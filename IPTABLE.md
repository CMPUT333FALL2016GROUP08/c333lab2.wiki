/etc/iptable

    iptables-save > /etc/iptables
    iptables-restore < /etc/iptables

log message: /var/log/messages

#REJECT vs. DROP
http://www.chiark.greenend.org.uk/~peterb/network/drop-vs-reject

An experiment on Linux gives 0.01s for a REJECT to give an application error from a TCP connection, but 189s for DROP

http://serverfault.com/questions/157375/reject-vs-drop-when-using-iptables

As a general rule, use REJECT when you want the other end to know the port is unreachable' use DROP for connections to hosts you don't want people to see.

#CIDR BLOCKS (ip address)
https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing#IPv4_CIDR_blocks

#TCP vs. UDP
http://www.diffen.com/difference/TCP_vs_UDP

tcp: http, ftp

udp: tftp