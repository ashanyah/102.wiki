

Readings 07: Network Connectivity
Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

Ashanyah Israel
1/26/23

Reading
[SSH Protocol](https://www.ssh.com/ssh/protocol/)

What is the Secure Shell (SSH) Protocol?
-SSH or Secure Shell is a network communication protocol that enables two computers to communicate (c.f http or hypertext transfer protocol, which is the protocol used to transfer hypertext such as web pages) and share data.

What are the typical uses of the SSH protocol?
-Typical uses of the SSH protocol
providing secure access for users and automated processes.
interactive and automated file transfers.
issuing remote commands.
managing network infrastructure and other mission-critical system components.


How does the SSH protocol work?
- SSH protocol uses public key cryptography to authenticate the server, meaning the server sends its public key to the client for confirmation. The client is able to authenticate the server by comparing this host key against a local database or by receiving the verification of a Certified Authority (CA).

How is the data kept safe when transmitted between the SSH client and server?
- The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.

What is SFTP?
- SFTP, or Secure File Transfer Protocol, is a secure file transfer protocol that uses secure shell encryption to provide a high level of security for sending and receiving file transfers. SFTP is similar to FTPS in that it uses AES and other algorithms to secure data as it travels between different systems.

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)
- What is remote desktop protocol (RDP)? Remote desktop protocol (RDP) is a secure network communications protocol developed by Microsoft. It enables network administrators to remotely diagnose problems that individual users encounter and gives users remote access to their physical work desktop computers.

how to use RDP:
Use Remote Desktop to connect to the PC you set up: On your local Windows PC: In the search box on the taskbar, type Remote Desktop Connection, and then select Remote Desktop Connection. In Remote Desktop Connection, type the name of the PC you want to connect to (from Step 1), and then select Connect.

What is Windows Remote Desktop Connection?
- Remote Desktop Connection (RDC) is a Microsoft technology that allows a local computer to connect to and control a remote PC over a network or the Internet.

What is RDP?
- RDP (Remote Desktop Protocol) is a network communications protocol developed by Microsoft, which allows users to connect to another computer from a remote
 SITE :wikipedia
Remote Desktop Protocol is a proprietary protocol developed by Microsoft which provides a user with a graphical interface to connect to another computer over a network connection. The user employs RDP client software for this purpose, while the other computer must run RDP server software.

What is the RDP port number?
- Remote Desktop Protocol (RDP) is a Microsoft proprietary protocol that enables remote connections to other computers, typically over TCP port 3389.

[Security Primer – Remote Desktop Protocolhttps://www.cisecurity.org › insights › white-papers › secu...](https://www.cisecurity.org/insights/white-papers/security-primer-remote-desktop-protocol)
Image result for What is the RDP port number?
Image result for What is the RDP port number?
Image result for What is the RDP port number?
[About featured snippets](https://www.google.com/url?url=https://support.google.com/websearch?p%3Dfeatured_snippets%26hl%3Den-US&rct=j&q=&esrc=s&usg=AOvVaw185ES_DZIoacbenypeQ03C&hl=en&sa=X&ved=2ahUKEwjn8JrB_-j8AhWZMDQIHb0IBLkQrpwBegQIHhAC)
•
[Feedback](https://www.google.com/search?q=What+is+the+RDP+port+number%3F&client=safari&channel=mac_bm&biw=1680&bih=970&sxsrf=AJOqlzUR5lntHUxMnS3nd0NDM07GqN47gA%3A1674865161178&ei=CWrUY5zGCvnK0PEPhPeCwA0&ved=0ahUKEwjc7un3_uj8AhV5JTQIHYS7ANgQ4dUDCA8&uact=5&oq=What+is+the+RDP+port+number%3F&gs_lcp=Cgxnd3Mtd2l6LXNlcnAQAzIFCAAQgAQyBggAEBYQHjIJCAAQFhAeEPEEMgUIABCGAzIFCAAQhgMyBQgAEIYDSgQIQRgASgQIRhgAUABYAGDR7QJoAXAAeACAAfYBiAH2AZIBAzItMZgBAKABAqABAcABAQ&sclient=gws-wiz-serp#)
People also ask
How do I find my RDP port number?
Check the RDP listener port
Go to the Start menu, select Run, then enter regedt32 into the text box that appears. ...
Open the registry and navigate to HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\<listener>.
If PortNumber has a value other than 3389, change it to 3389