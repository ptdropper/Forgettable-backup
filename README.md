# Forgettable-backup
A backup solution using solid engineering architecture that you can forget about because it always keeps working.

a really good backup solution uses solid proven software along with solid proven software and hardware practices. a backup should also be so reliable that you can afford to forget about it. and let us not forget that the number one measurement of a good backup program is the ability to easily restore your data. cuz if you can't restore it doesn't matter that you did a backup 

this is a project that combines the use of logical volume groups which is a fancy way of saying you can mix and match hardware and the software will figure it out. it uses the well-established r snapshot software to manage the actual work of doing the backup, accessing your remote systems and letting you know the job is done. 
I've configured this to use raid 5 technology and my example uses commodity, 2 TB drives and a powered USB hub to hold the data platters. I abused equipment, including a fairly powerful PC, a fairly powerful brick PC, most recently a raspberry pi. 3. that I have repurposed to run this network attached storage NAS.

Hardware starting point here assumes that you have some device such as a raspberry pi or a old PC you enable with a Linux operating system. 

I chose to use a specific powered USB hub that provides the scuzzy interface. I three. I'm using three 2 TB drives from SanDisk. and the enclosure is a collection of my kids Legos custom fitted to hold these three platters with a little bit of airspace. 

Software
I prefer to use a Linux based system so in this case my raspberry pi. 3. was flashed with the 64-bit operating system that runs headless meaning no desktop. I got that from the raspberry pi OS project. follow their instructions to get a running machine 

software add-ons are pretty minimal including rsnapshot and lvm2 software. follow the instructions to do the typical install.
notes to the reader that all of the commands I'm going to use in this instructional will be accessing hardware so you will have to prefix each command with the sudo command to provide authorization to alter your firmware and hardware. 

you can install the software in any order because they do not depend upon each other at this point in time. The most complex part of this will be the lvm software because it has its own management interface used to collect information necessary to run a raid. 5 system with your hardware. 




