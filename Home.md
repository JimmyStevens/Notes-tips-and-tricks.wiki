Welcome to the Notes-tips-and-tricks wiki!


Moving files between Operating Systems

OSX to Windows

From the OS X system
* Install ngrok via brew
* cd into the desired directory and run the command `http-server`
* open a second terminal and run ngrok http 8080 (or any desired port)
* copy the http or https forwarding address

From the Windows system
* Open a browser and paste the forwarding address to access the files as if they are on the internet

To move files from OS X to Ubuntu:

* scp -P 5502 /Users/jimmy/Downloads/SSL-Nginx/aetoscg-com_2017.key chartiq@149.5.84.50:~aetoscg-com_2017.key