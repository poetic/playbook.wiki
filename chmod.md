The command chmod is pronounce ch-mod and is used to control permissions on a directory or file. When you run the command ls -la in a terminal you will see output similar to this:

![terminal window with the output of an ls -la](http://i.imgur.com/1T5srt0.png?1)

In the following image I have highlighted the important areas with a red box:

![chmod output with red box](http://i.imgur.com/krykIAM.jpg?1)

In the first column you will either see a 'd' or a '-'. The 'd' denotes a directory while a '-' denotes a file. 

After this there are 9 columns, each group of 3 denotes permissions for a specific user. They are respectively User, Group and World.

In each group it will comprise of 'r', 'w', 'x' or '-'. The 'r' stands for Read, the 'w' stands for Write and the 'x' stands for Execute.

The chmod command uses numbers to output what permissions the User, Group and World have in regard to that directory or file. Each permission has a number assigned to it:

Read    = 4
Write   = 2
Execute = 1

To better explain this let's examine a chmod command:

chmod 775 somefile.txt

The first 7 is for the User, 4+2+1=7 so User gets Read, Write and Execute permissions.

The second 7 is for the Group, 4+2+1=7 so User gets Read, Write and Execute permissions.

The third 7 is for the World, 4+1=5 so the World can Read and Execute the file but not Write it, this is normal because we don't usually want random users having access to changing the file content.

The above chmod command would output this if we checked it in terminal:

-rwxrwxr-x   1 josephleon  staff   5.4K Apr 30 15:04 somefile.txt

We can tell that this is a file and not a directory because the first column is a dash (-). The first 'rwx' is the User and is a 7, the second 'rwx' is the Group and is a 7, the last 'r-x' is the World and is the 5.

Examples
--------
chmod 600 file – owner can read and write
chmod 700 file – owner can read, write and execute
chmod 666 file – all can read and write
chmod 775 file - owner can read, write and execute; all can read and execute
chmod 777 file – all can read, write and execute

Real world case
--------------- 
Sometimes when you run an operation on images or drag n drop them to a server using Transmit they might have the permissions changed. On the site the images will appear broken and the server will throw a 500 error if you go to the actual image. This is likely because the permission on them was set to 600. Remembering what we learned above we would see that the zeroes mean we cannot Read, Write or Execute from a World level (regular web user) thus when we go to them on the site it 500 errors because we do not have permission to view them.

