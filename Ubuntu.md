### NOTE
do NOT install ubuntu 13.10, since ROS is not supported

### Installing software

Check [Scripts Folder](https://github.com/ethz-asl/asl-student-templates/tree/master/Scripts) for scripts to install
* ROS
* Eclipse
* aslam libraries

### Connect to IDES
In your home folder:

`sudo apt-get install cifs-utils`

`mkdir mount_ides`

Change UBUNTU_USERNAME and ETHZ_USERNAME and execute the following command:

`sudo mount -t cifs -o 'username=ETHZ_USERNAME,uid=UBUNTU_USERNAME,gid=UBUNTU_USERNAME,domain=stud-ides.ethz.ch' '//stud-ides.ethz.ch/ETHZ_USERNAME' ~/mount_ides`