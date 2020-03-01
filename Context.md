## **Description**

The context is a memory structure that contains values that can can be modified in order to change the behavior of the protocol. Only *replace* pluglets are allowed to write to the context whereas *pre* and *post* pluglets only can read the values. All the values that can be read and modified can be found in the *getset.h* file. The values can be set and read with the *set_cnx* and *get_cnx* functions.

### **Example**
Here is an example of how to read and write to the context. The *TRANSPORT_PARAMETER_MAX_PACKET_SIZE* was chosen arbitrarily.

**Pluglet**:
```c
#include "../helpers.h"
protoop_arg_t cnx_state_changed(picoquic_cnx_t *cnx)
{
   //Set the value to 1
   set_cnx(cnx, TRANSPORT_PARAMETER_MAX_PACKET_SIZE, 0, 1);

   //Read value
   unsigned long temp = get_cnx(cnx, TRANSPORT_PARAMETER_MAX_PACKET_SIZE, 0);
   PROTOOP_PRINTF(cnx, "\nValue is set to %lu!\n", temp);

   return 0;
}       
```

