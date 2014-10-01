On team members computer
------------------------
Verify that a .ssh directory exists.

CD into the .ssh directory.

Run ssh-keygen and call the key aegir.

Type open . which will open the .ssh directory in the finder.

Send the aegir.pub file to the team lead in slack.

If you accidentally send the non pub key file you must delete them and re keygen.

Team lead process
-----------------
Log into test server.

Vim /etc/aegirvps/manifests/nodes.pp.

In nodes.pp add the variable and key, and a user in both the top and bottom sections. Read entire file to see the structure and you will see that there are two places to input a user. Follow the syntax and security settings of regular team members. Save and quit.

Run aegirvps_update from the command line. Wait for processes to finish.


