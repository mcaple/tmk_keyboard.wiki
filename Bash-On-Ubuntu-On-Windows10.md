Bash on Ubuntu on Windows 10 for tmk build                   
===========================================                  
2016/08/09                              
                                        
How to enable it                        
----------------                        
http://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/
                                        
                                        
Install tools                           
-------------                           
Open Bash window form start menu and install build tools.    
                                        
    $ sudo apt-get update               
    $ sudo apt-get install git          
    $ sudo apt-get install make gcc-avr binuntils-avr avr-libc
 
NOTE: dfu-programmer doesn't work :( You can not flash your microcontroller inside ubuntu unfotunately.
 
How to bild tmk                         
---------------                         
Get source codes from github and place under your home folder or anywhere you want. 
                                        
    $ cd /mnt/c/Users/<yourname>        
    $ git clone https://github.com/tmk/tmk_keyboard.git      
                                        
And build it.                           
                                        
    $ cd tmk_keyboard/keyboard/hhkb     
    $ make                              
                                        
You can access the firmware under home folder through Explorer.
                                        
                                        
                                        
Ubuntu files                            
------------                            
This is invisible from Explorer, you can have to type the path directly in address bar.
                                        
    C:\Users\<yourname>\AppData\Local\lxss\