go here http://osxfuse.github.io/
download both osxfuse and sshfs

git clone git@git.poeticsystems.com:valkyrie/qnd.git camden (camden added for camden project, adjust to your needs)

 run `vagrant --version should be at least 1.6.3

open virtualbox and make sure it is up-to-date

go into the git cloned repo and run vagrant up
if errors run: git checkout sshfs
if errors run: vagrant plugin install vagrant-sshfs
if missing gem errors install those, ex: gem install json -v '1.8.1'
note: read all errors and update system to eliminate them all
run vagrant up
if errors fix them, ex: vagrant plugin install vagrant-triggers
run vagrant up
run vagrant sshfs

there will be some red text about keys and a link to open up the site, copy them for later
run vagrant sshfs
note: answer with 'y' when prompted for platform directory creation
go to browser and paste the link from the red text