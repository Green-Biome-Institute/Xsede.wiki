Now you have your data to be analyzed, first you need to put in on Xsede servers. There are many ways to do this, we will start with scp.
## Secure copy protocol(scp)

This is an easy and quick way to transfer files between Xsede and your local computer. This is for transfering your files to Xsede from you local source:

`$ scp -P 2222 directory_on_local_computer your_xsede_userName@data.bridges2.psc.edu:directory_on_xsede_to_transfer`

Likewise, you can transfer files from Xsede to you local computer:

`$ scp -P 2222 your_xsede_userName@data.bridges2.psc.edu:directory_on_xsede_with_Data your_local_directory`

scp is not great for larger files (>5GB). The reason for this is, scp cannot pick up where it left off if your connection is lost. So you might end up up/downloading same files over and over again. This is not very optimal especially if your connection is not stable. For larger files check out rsync:

## rsync

rsync is great for transferring large files and basically syncing 2 folders. 

 

