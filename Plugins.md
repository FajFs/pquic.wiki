### **Quick Description**

The PQUIC protocol allows for the installation of plugins. These can replace, extend and implement new functionality to the existing protocol. The PQUIC project comes with a majority of different plugins that ranging from multipathing and monitoring.

### **Details**

The protocol is made to be executed in the virtual machine. This is called [ubpf](https://github.com/iovisor/ubpf). The machine can execute eBPF programs. When a plugin is created it is compiled from C code into an assembly-like language called elf. The loading of the plugins are handled by the *plugin.c* file. The "plugin.c" file specifies which function in the "protoop.h" file that is to be replaced with the code from the plugin. Each replacement of code is called a pluglet. The pluglet is handed a specific input and is expected to return a specific input. 

There is four types of plugins:
* **Replace**
  * Overrides the default behavior. 
* **Pre** and **Post**
  * These are passive functions that can be invoked either before or after the specified native function call. They each have their own register and stack. This might be useful if a user wants to modify the context before the native function call. Another difference is that these only have read access to the context, parameters and, output. The only write access is to pluglet stack and memory. (Make sure of distinction between pluglet and plugin memory and fix contradiction between modification and read only)
* **Extern**
  * The *extern* type makes it so that the function only will be callable from the application. (What does it mean?)

There can only be one *replace* for each native function though multiple *pre* and *post* can exist for one function. The pluglets can call other protocol operations from within their code. If you want to include functions from a header file you need to add `static __attribute__((always_inline))` in front of the function declaration.


### **Original Plugins**

* ack_delay
* basic
* datagram
* ecn
* fec 
* microbench
* monitoring
* multipath
* no_pacing
* qlog
* stream_scheduiling_rr
* tlp