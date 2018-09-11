How to compile formic on your local machine:

## This is most likely outdated, but this kind of thing would be useful for new students.



### Step 1:

Make a directory where you will keep all of your group code. I'll name the directory software. Make sure to replace all instances of /home/jarshea/jacki/ in this guide with your own directory names.

> mkdir /home/jarshea/jacki/software



### Step 2: 

Install g++, gcc, and gfortran on your local machine if you don't already have it. The following code will update/upgrade/install /usr/bin/g++, /usr/bin/gcc, and /usr/bin/gfortran on your machine.

> sudo apt-get update

> sudo apt-get upgrade

> sudo apt-get install build-essential

> sudo apt-get install gfortran



### Step 3:

Make a directory for the source code (software/qmc), pull the source code from GitHub, and save it into a directory called (software/qmc/developed_code). You must have a GitHub account and have access to Eric's profile. You will be prompted for your GitHub username and password after using the git command.

> mkdir /home/jarshea/jacki/software/qmc

> cd /home/jarshea/jacki/software/qmc

> git clone -b evp_eom https://github.com/eneuscamman/formic.git developed_code



### Step 4:

Install open-mpi on your local machine.

Go to https://www.open-mpi.org/software/ompi/v1.10/ and download openmpi-1.10.3.tar.gz

Make a directory software/openmpi

Move openmpi-1.10.3.tar.gz into software/openmpi

Unpack openmpi-1.10.3.tar.gz

Make a directory software/openmpi/build

Compile open-mpi

> mkdir /home/jarshea/jacki/software/openmpi

> mv ~/Downloads/openmpi-1.10.3.tar.gz /home/jarshea/jacki/software/openmpi

> cd /home/jarshea/jacki/software/openmpi

> tar -xvzf openmpi-1.10.3.tar.gz

> mkdir /home/jarshea/jacki/software/openmpi/build

> cd /home/jarshea/jacki/software/openmpi/build

> ../openmpi-1.10.3/configure --prefix=/home/jarshea/jacki/software/openmpi/build --enable-mpi-thread-multiple

> make

> make install



### Step 5:

Install cmake on your local machine.

Go to https://cmake.org/download/ and download cmake-3.6.0-rc4.tar.gz

Make a directory software/cmake

Move cmake-3.6.0-rc4.tar.gz into software/cmake

Unpack cmake-3.6.0-rc4.tar.gz 

Make a directory software/cmake/build

Compile cmake

> mkdir /home/jarshea/jacki/software/cmake

> mv ~/Downloads/cmake-3.6.0-rc4.tar.gz /home/jarshea/jacki/software/cmake

> cd /home/jarshea/jacki/software/cmake

> tar -xvzf cmake-3.6.0-rc4.tar.gz

> mkdir /home/jarshea/jacki/software/cmake/build

> cd build

> ../cmake-3.6.0-rc4/configure --prefix=/home/jarshea/jacki/software/cmake/build

> make

> make install



### Step 6:

Install the formic dependencies on your local machine.

Go to Box.com, and download neuscamman_lab > formic > formic_deps.tar.gz

Make a directory software/formic

Make a directory software/formic/formic-self_build

Move formic_deps.tar.gz into software/formic/formic-self_build

Unpack formic_deps.tar.gz

> mkdir /home/jarshea/jacki/software/formic

> mkdir /home/jarshea/jacki/software/formic/formic-self_build

> mv ~/Downloads/formic_deps.tar.gz /home/jarshea/jacki/software/formic/formic-self_build

> tar -xvzf formic_deps.tar.gz



### Step 7:

Write a bash script software/qmc/developed_code/my_hdqmc_configure.sh

If necessary, change permissions on software/qmc/developed_code/my_hdqmc_configure.sh so it is executable.

Run bash my_hdqmc_configure.sh

> cd /home/jarshea/jacki/software/qmc/developed_code

> vi my_hdqmc_compiler.sh


vi > export CC=/home/jarshea/jacki/software/openmpi/build/bin/mpicc

vi > export CXX=/home/jarshea/jacki/software/openmpi/build/bin/mpicxx

vi > export FC=/home/jarshea/jacki/software/openmpi/build/bin/mpif90

vi > 

vi > mkdir build

vi > cd build

vi > 

vi > /home/jarshea/jacki/software/cmake/build/bin/cmake \

vi >       -D FORMIC_SERIAL_GNU_CC=/usr/bin/gcc \

vi >       -D FORMIC_SERIAL_GNU_CXX=/usr/bin/g++ \

vi >       -D FORMIC_SERIAL_GNU_FC=/usr/bin/gfortran \

vi >       -D FORMIC_DEP_TARBALLS_DIR=/home/jarshea/jacki/software/formic/formic-self_build/formic_deps/ \

vi >       -D CMAKE_BUILD_TYPE=RELEASE \

vi >       -D USE_MPI=TRUE \

vi >       -D FORMIC_DEPS_MULTITHREAD_BUILD_THREADS=4 \

vi >       ..

vi > 

vi > make

vi > make -j4

vi > make clean

vi > make veryclean



> bash my_hdqmc_compiler.sh
