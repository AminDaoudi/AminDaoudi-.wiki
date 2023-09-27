This lab I set up permissions for viewing and editing /marketing/newproducts.txt file and /management/bobreview.txt files

First, I created the files I listed above using the touch command. I used this command because it's a lot easier to type and more efficient. Then after its created, I set permissions for both of the files I listed above.
These commands: chown :Marketing /marketing/newproducts.txt, chmod 640 /marketing/newproducts.txt, usermod -aG Marketing Bob, usermod -aG Marketing Fred, chown Fred /marketing/newproducts.txt. Now when implementing these commands, I was able to set permissions where Fred is allowed to edit it, but bob is only allowed to view it. 
I used the same commands for Alice (second file). 

Finally, I needed to verify that my Permissions work with these commands,
 ls -l /marketing/newproduct.txt
 ls -l /management/bobreview.txt

Now, /marketing/newproduct.txt is only accessible by bob and Fred, and Fred is only allowed to edit or modify that file.
For /management/bobreview.txt, Alice and the management group are allowed to access that file. 