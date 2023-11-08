# Jvakt in Linux (Ubuntu)

-Create a regular Linux (Ubuntu) .      
-Install PostgreSQL, Java 8, Samba and cron.     
-Log in to Linux using the root user.      
    
**sudo apt-get install postgresql**     
**sudo apt-get install openjdk-8-jdk**     
**sudo apt-get install samba**     
**sudo apt-get install cron**     

-You will likely by default get a "headless" java (no gui support) installation.     
-If you want to use the console in the Linux PC be sure to install a full Java installation.    

-Uninstall the unwanted Java versions like this.      
-Check what is installed.     
**sudo dpkg --list | grep -i jdk**      
-Remove unwanted versions.       
**sudo apt-get remove openjdk-11-jre**      

-Check if Java is installed correctly.      
-The response should be something like below.       
**java -version**    
_openjdk version "1.8.0_312"_      
_OpenJDK Runtime Environment (build 1.8.0_312-8u312-b07-0ubuntu1~21.10-b07)_      
_OpenJDK 64-Bit Server VM (build 25.312-b07, mixed mode)_        

-Create the PostgreSQL objects.     
-Read and follow the PostgreSQL Database chapter.      

-Create a jvakt user and assign a password.      
**sudo useradd -m jvakt**      
**sudo passwd jvakt**     

-Log in to linux using the user jvakt.      
-Create a Jvakt directory and some sub directories you might need:      
**mkdir Jvakt**   
**cd Jvakt**   
**mkdir Stat**   
**mkdir Logs**   
**mkdir Mail**     

-Log in to Linux using the root user.      

**sudo nano /etc/samba/smb.conf**       
-Add to the bottom of the file:     
[jvStats]     
    comment = Jvakt statistics         
    path = /home/jvakt/Jvakt/Stat      
    read only = yes          
    browsable = yes     

-Save the text file (CTRL+x and Y).     

-Add a Samba password to the user jvakt.     
**sudo smbpasswd -a jvakt**      

-Log into Linux using the user jvakt.      

-Download the Jvakt software into the Jvakt sub folder. Read the **Files chapter**.           
-The file Jvakt.jar is of cause essential but you will also need the *.sh files and the *.properties files.     
-Download the *.samples files and rename and edit the one you will use.      

-Update the Jvakt.properties file with your unique data, users, passwords, hosts, ports and so on.       
-Do the same with .sh and .csv files.       

-Update cron (the Linux scheduler)       

-Be sure to do this logged on as jvakt go update your personal cron file.      
-Edit the cron text file and add the four lines:      
**crontab -e**     
\* \* \* \* \* /home/jvakt/Jvakt/basejobs.sh      
\* \* \* \* \* /home/jvakt/Jvakt/monjobs.sh      
@reboot /home/jvakt/Jvakt/StartServer.sh      
0 10 \* \* \* /home/jvakt/Jvakt/Housekeeping.sh       

-List the cron text file to check the lines are there:      
**crontab -l**      


# Jvakt in Linux (Mint Cinnamon)

-Create a regular Linux (Mint Cinnamon).      
-Install PostgreSQL.     
-Log in to Linux using the root user.      
    
**sudo apt-get install postgresql postgresql-contrib**     
**sudo apt-get install samba**     



-You will likely by default get a "headless" java (no gui support) installation.     
-If you want to use the console in the Linux PC be sure to install a full Java installation.    

-Check if Java is installed correctly.      
-The response should be something like below.       
**java -version**    
_openjdk version "11.0.20.1"_      
_OpenJDK Runtime Environment (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04)_      
_OpenJDK 64-Bit Server VM (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04, mixed mode, sharing)_        

-Create the PostgreSQL objects.     
-Read and follow the PostgreSQL Database chapter.      

-Create a jvakt user and assign a password.      
**sudo useradd -m jvakt**      
**sudo passwd jvakt**     

-Log in to linux using the user jvakt.      
-Create a Jvakt directory and some sub directories you might need:      
**mkdir Jvakt**   
**cd Jvakt**   
**mkdir Stat**   
**mkdir Logs**   
**mkdir Mail**     

-Log in to Linux using the root user.      


[https://linux.how2shout.com/install-samba-on-linux-mint-to-share-files-with-windows/](https://linux.how2shout.com/install-samba-on-linux-mint-to-share-files-with-windows/)

**sudo nano /etc/samba/smb.conf**       
-Add to the bottom of the file:     
[jvStats]     
    comment = Jvakt statistics         
    path = /home/jvakt/Jvakt/Stat      
    read only = yes          
    browsable = yes     

-Save the text file (CTRL+x and Y).     

-Add a Samba password to the user jvakt.     
**sudo smbpasswd -a jvakt**      

-Log into Linux using the user jvakt.      

-Download the Jvakt software into the Jvakt sub folder. Read the **Files chapter**.           
-The file Jvakt.jar is of cause essential but you will also need the *.sh files and the *.properties files.     
-Download the *.samples files and rename and edit the one you will use.      

-Update the Jvakt.properties file with your unique data, users, passwords, hosts, ports and so on.       
-Do the same with .sh and .csv files.       

-Update cron (the Linux scheduler)       

-Be sure to do this logged on as jvakt go update your personal cron file.      
-Edit the cron text file and add the four lines:      
**crontab -e**     
\* \* \* \* \* /home/jvakt/Jvakt/basejobs.sh      
\* \* \* \* \* /home/jvakt/Jvakt/monjobs.sh      
@reboot /home/jvakt/Jvakt/StartServer.sh      
0 10 \* \* \* /home/jvakt/Jvakt/Housekeeping.sh       

-List the cron text file to check the lines are there:      
**crontab -l**      














 
