### Installing software

Check [github.com/burrimi/ubuntu_helpers](http://github.com/burrimi/ubuntu_helpers) for scripts to install
* ROS
* Eclipse
* aslam libraries

## Eclipse on Ubuntu
Fix menu problem:
Add the following lines to ~/.bashrc:
`export UBUNTU_MENUPROXY=0`


## Connect to IDES
In your home folder:

`sudo apt-get install cifs-utils`

`mkdir mount_ides`

Change UBUNTU_USERNAME and ETHZ_USERNAME and execute the following command:

`sudo mount -t cifs -o 'username=ETHZ_USERNAME,uid=UBUNTU_USERNAME,gid=UBUNTU_USERNAME,domain=stud-ides.ethz.ch' '//stud-ides.ethz.ch/ETHZ_USERNAME' ~/mount_ides`