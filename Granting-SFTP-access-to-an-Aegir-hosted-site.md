Initial server setup
--------------------

These steps are only required if SFTP access hasn't already been setup for a
user on this server.

**0.** Add the following clause to the /etc/ssh/sshd_config:

    Match group sftponly
             ChrootDirectory /home/%u
             X11Forwarding no
             AllowTcpForwarding no
             ForceCommand internal-sftp


**1.** Create an 'sftponly' group:

    # addgroup sftponly


User setup
----------

These steps are only required once per user.

**0.** Choose a username:

    # SFTP_USER=test-sftponly

**1.** Create a user for client:

    # adduser $SFTP_USER

**2.** Add the user to the 'sftponly' group

    # usermod -a -G sftponly $SFTP_USER

**3.** Secure the user's home:

    # chown root:root /home/$SFTP_USER
    # chmod go-w /home/$SFTP_USER

**4.** (Optional) Block SSH access for the user:

    # chsh $SFTP_USER -s /bin/false


Site SFTP directory setup
-------------------------

These steps are required for each site to which we want to grant the user SFTP
access. N.B. We re-use the username variable from "User setup" step (0).

**0.** Create the writeable directory in the user's home:

    # SFTP_SITE=example.com
    # mkdir /home/$SFTP_USER/$SFTP_SITE

**1.** Make the directory owned and writeable by the 'sftponly' group:

    # chown $SFTP_USER:sftponly /home/$SFTP_USER/$SFTP_SITE
    # chmod g+w /home/$SFTP_USER/$SFTP_SITE

**2.** (Optional) Test SFTP access:

    local$ mkdir test_sftp; cd test_sftp
    local$ touch test.txt
    local$ sftp test-sftponly@server.example.com
    test-sftponly@server.example.com's password:
    Connected to server.example.com.
    sftp> ls
    example.com
    sftp> lls
    test.txt
    sftp> put test.txt
    Uploading test.txt to /home/test-sftponly/test.txt
    remote open("/home/test-sftponly/test.txt"): Permission denied
    sftp> cd example.com
    sftp> put test.txt
    Uploading test.txt to /home/test-sftponly/example.com/test.txt
    test.txt                                                100%    0     0.0KB/s   00:00


Site setup
----------

These steps are required to make the site's directories available to the SFTP
user. N.B. Sites set up in this fashion will not have the directories that are
moved to the SFTP directory included in backups. This can be beneficial from a
performace standpoint, since Aegir site operations will have less data to move
around. However, since they aren't in the backups, this data will not be
recoverable unless separately backed up.

**0.** Look up the site path (these operations run as the 'aegir' user):

    $ drush sa| grep example.com
    @example.com
    $ drush sa @example.com|grep site_path
      'site_path' => '/var/aegir/platforms/rune/sites/example.com',
    $ cd /var/aegir/platforms/rune/sites/example.com

**1.** (Optional) move the 'files' or 'private' directory to the SFTP site directory:

    # SITE_DIR=/var/aegir/platforms/rune/sites/example.com
    # SFTP_DIR=files
    # mv $SITE_DIR/$SFTP_DIR /home/$SFTP_USER/$SFTP_SITE
    # chown -R $SFTP_USER:www-data /home/$SFTP_USER/$SFTP_SITE/$SFTP_DIR
    # sudo -u aegir ln -s /home/$SFTP_USER/$SFTP_SITE/$SFTP_DIR $SITE_DIR

**2.** (Optional) move the 'themes', 'modules' or 'libraries' directory to the SFTP
    site directory. N.B. the group permission is set to 'aegir' for executable
    code:

    # SFTP_DIR=themes
    # mv $SITE_DIR/$SFTP_DIR /home/$SFTP_USER/$SFTP_SITE
    # chown -R $SFTP_USER:aegir /home/$SFTP_USER/$SFTP_SITE/$SFTP_DIR
    # sudo -u aegir ln -s /home/$SFTP_USER/$SFTP_SITE/$SFTP_DIR $SITE_DIR

**3.** (Optional) move or create a 'local.settings.php' file in the SFTP site directory:

    # echo "<?php" > /home/$SFTP_USER/$SFTP_SITE/local.settings.php
    # chown -R $SFTP_USER:aegir /home/$SFTP_USER/$SFTP_SITE/local.settings.php
    # sudo -u aegir ln -s /home/$SFTP_USER/$SFTP_SITE/local.settings.php $SITE_DIR

**4.** Check that all the directories and files are in place:

    $ cd /var/aegir/platforms/rune/sites/example.com
    $ la -la
    drwxr-xr-x 3 aegir aegir         4096 Mar 23 14:11 .
    drwxr-xr-x 9 aegir aegir         4096 Mar 13 11:42 ..
    -r--r----- 1 aegir aegir       497595 Mar 23 14:19 drushrc.php
    lrwxrwxrwx 1 aegir aegir           35 Mar 23 14:07 files -> /home/test-sftponly/example.com/files
    lrwxrwxrwx 1 aegir aegir           39 Mar 23 14:09 libraries -> /home/sftp-test-user/example.com/libraries
    lrwxrwxrwx 1 aegir aegir           48 Mar 23 14:11 local.settings.php -> /home/test-sftponly/example.com/local.settings.php
    lrwxrwxrwx 1 aegir aegir           37 Mar 23 14:09 modules -> /home/test-sftponly/example.com/modules
    lrwxrwxrwx 1 aegir aegir           37 Mar 23 14:08 private -> /home/test-sftponly/example.com/private
    -r--r----- 1 aegir www-data      4452 Mar 23 14:02 settings.php
    lrwxrwxrwx 1 aegir aegir           36 Mar 23 14:08 themes -> /home/test-sftponly/example.com/themes
