-iL
command that has the user feed a source(like a text file) into it as an argument. Helps lower the amount of typing done for an nmap command, or executing a common check. For example, write a document with a list of IP's to check, that way you can specifically check those instead of having to either individually punch each in or do a range. Usage is:
nmap -iL (LOCATION OF FILE/DATA)
when using a file the input MUST be the path that the file is located in.

-sV
probes open ports, IE if the port is open it dives deeper. Can be modified with other arguments. Can be used to gather specifics on what is running on ports (Like OS version)

-p 
allows to target specific ports, and how. Port numbers are simple enough, can either do a range or specific ports. Can also assign how

-O
like sV, this command has nmap prob the target for their Operation System, and version of it. Different from sV as this is the complete OS, while sV seems to scan for programs under it running in specific areas.

Can be finicky, use the online resource, man nmap, and google to help find examples of how to use code or to get a better understand. Your not the only one using nmap so don't act like it!

-Pn
treats all hosts as online, reduces time on scan

-sS
scan for TCP SYN part of handshake, reduces time by looking for a specific interaction before reporting back instead of going through the whole process.
