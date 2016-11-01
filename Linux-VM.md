#FTP:
#Deny user to login: root, anonymous
#Enable chroot
        # Start the server
	vsftpd & 
        # Client
	ftp localhost
        ftp> get test
        ftp> put test

#TFTP:
#Home directory: "/opt/home/"
#Read-only access
#File: "mytftpcontent.pdf"
        # Start the server
	/opt/opentftp/opentftpd -v
        # Open a new terminal
	tftp localhost
	tftp> get mytftpcontent.pdf


#Account:
#root
#student1    "/home/user/student1/" 755
#student2    "/home/user/student2/" 755