These are build instructions for a manual build of this version of Albany on Linux machine (tested on RHEL machine in SOCREC lab). 

Trilinos with SCOREC enabled is required to before building this version of Albany, please refer to: [Building Trilinos manually on Linux machine](https://github.com/SCOREC/Albany/wiki/Building-Trilinos-with-SCOREC-manually-on-Linux-machine)

Third party libraries (TPLs) are already installed in the SCOREC macihne, so the installation of those will not be covered. The list of required TPLs will be mentioned in Trilinos install instruction.

Introduction in Linux basics and getting into SCOREC jumpgated and machines will not be coverd here. Related information 
could be found from the first part of this documentation: **Jacob Documentation**

# Building Albany on Linux Machine
## Git clone the correct repo
`git clone https://github.com/SCOREC/Albany.git`

Exp: Clone the correct version of Albany into local directory. Please confirm a correct version of CMakelist.txt that works for your research into the main directory (which means correct CMakelist that enables the function you need).

## Create correct enviroment set up script
`    module load`
    
`    module load`

Copy content in [do-cmake-albany.sh](https://github.com/RuixiongHu/Bash-cmake-sripcts/blob/master/do-cmake-albany-master.sh) into the shell script just created.

## Create correct cmake script
`nano do-cmake-albany.sh`

Copy content in [do-cmake-albany.sh](https://github.com/RuixiongHu/Bash-cmake-sripcts/blob/master/do-cmake-albany-master.sh) into the shell script just created.

Exp: Please modify the path to find the correct Trilinos in line `export TRILINOS_INSTALL_DIR=/lore/hur3/Trilinos/install`. This default Trilinos install will be kept and updated but could be modified to your own Trilinos if you prefer. Install instruction for Trilinos could be found at [Building Trilinos manually on Linux machine](https://github.com/SCOREC/Albany/wiki/Building-Trilinos-with-SCOREC-manually-on-Linux-machine).

## Reinitializing build directory
`rm -r /Albany/build`

`mkdir /Albany/build`

`cd  /Albany/build`

## Cmake and make
`source ../do-cmake-albany.sh `

`make  -j 8` 

Exp: Or `make -j [np]` where np is the number of processes you would like to use.

## Compilation failed
  
If compilation failed, please use serial make command `make` to watch the compilation errors.



