### **Description**

This tutorial explains the process of setting up PQUIC on a clean install of Ubuntu 18.04.3 LTS. Most steps conform with the [official guide](https://pquic.org/) but some clarifications have been made. We also provide steps on how to integrate our git into PQUIC and how to handle problems during setup.

### **Guide**
-------------------------------------------------------------
*Follow the steps listed below.*

**Compiling picotls**
```bash
$ mkdir working_dir
$ sudo apt-get install libssl-dev
$ cd working_dir
$ git clone https://github.com/p-quic/picotls.git
$ cd picotls
$ git submodule init
$ git submodule update
$ cmake .
# cmake might fail if some dependencies are not met, so install them and retry the cmake
$ make
# once picotls is compiled, just go back to the working directory
$ cd ..
# pwd should return working_dir
```

**Compiling PQUIC**
```bash
$ git clone https://github.com/p-quic/pquic
$ cd pquic
# install libarchive, used for the plugin exchange (on Fedora, dnf install libarchive-devel)
$ sudo apt install libarchive-dev
# fetch and compile ubpf, the virtual machine used within PQUIC
$ git submodule update --init
$ cd ubpf/vm
$ make
# make might generate warnings, but should compile
$ cd ../..
# also install gperftools, required in the current build process (on Fedora, dnf install gperftools)
$ sudo apt install google-perftools libgoogle-perftools-dev
$ cmake .
# if all the dependencies are present, cmake should not report any issue
$ make
```

**Testing the setup**

*Start the server*
```bash
$ cd working_dir/pquic
$ ./picoquicdemo
```

*Start the client*
```bash
$ cd working_dir/pquic
$ ./picoquicdemo ::1 4443
```

**Compiling a plugin**
```bash
$ sudo apt-get install clang-6.0
$ sudo apt-get install llvm-6.0 llvm-6.0-dev
$ cd plugins/fec
$ make
$ cd ..
```

**Running with a plugin**

*Start the server*
```bash
$ ./picoquicdemo -P plugins/fec/fec.plugin
```

*Start the client*
```bash
$ ./picoquicdemo -4 -G 10000 -P plugins/fec/fec.plugin ::1 4443
```