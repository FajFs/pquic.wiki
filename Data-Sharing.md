## **Description**

It is possible for the plugin to allocate a common memory area. This can be used for communication between the pluglets. A user can use both *my_malloc* and *my_free*. These are equvivalent to to *malloc* and *free* in C. In order to create a common starting pointer for the memory, the *get_opaque_data* function is used. The second parameter is an ID which will make the function return the starting pointer for a certain memory area. It will also allocate. The *helpers.h* file must be included. When sharing memory, it is important for the last user of the memory to call my_free() on the memory in order to avoid memory leaks. The maximum amount of memory ids available is 16. 

### **Example**
Here is an example shows how to share data between two pluglets and which assumes that pluglet A executes before pluglet B:

**Pluglet A**:
```c
#include "../helpers.h"
#define MEMORY_AREA_ID 0x01
protoop_arg_t function_a(picoquic_cnx_t *cnx)
{
   int allocated;
   int *sharedVariable = (int *)get_opaque_data(cnx, MEMORY_AREA_ID, sizeof(int), &allocated);
   *sharedVariable = 1234;
}
```

**Pluglet B**:
```c
#include "../helpers.h"
#define MEMORY_AREA_ID 0x01
protoop_arg_t function_b(picoquic_cnx_t *cnx)
{
   int allocated;
   int *sharedVariable = (int *)get_opaque_data(cnx, MEMORY_AREA_ID, sizeof(int), &allocated);
   PROTOOP_PRINTF("The value in the allocated space is: %d\n", *sharedVariable);
}
```

*Note:* This is done without *my_malloc* which means that the practice would not be memory safe.