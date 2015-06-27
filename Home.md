# What is it

Alexandria (Refer to the Great Library of Alexandria) is an “inventory as a service” project that will be written in python. Alexandria will help datacenter team to maintain automatically a CMDB. 

## To do so, Alexandria will need :
- A CMDB (ITOP [1] for v1).
- A Layer3 connectivity to the management interfaces of your servers (compatible with redfish standard for v1 [2], ipmi and iLO later).
- The python-redfish library.
- A lot of beer and pizzas.

## Alexandria will be divided on several sub projects :

- Alexandria-core will be the orchestrator, it will make all the appropriate call to the sub components and will manage wisely the results. (v1)
- Alexandria-inventory will handle the HW discovery and will update the CMDB (v1)
- Alexandria-deploy will allow a datacenter operator to deploy an operating system on top of a baremetal server (v1)
- API will offer a complete restful service to manage Alexandria remotely. (v1)  This component will be used to act as a service endpoint within keystone. (v2)
- Alexandria-CLI will give the opportunity to operator to manage the services thanks to a command line python client. (v1)
- Alexandria-UI is a custom code for an integration with horizon, the OpenStack dashboard.  (v2)

[[ /images/archi.png ]]


[[ /images/archi2.png ]]
 

### Alexandria-core

Will handle the internal/external calls.

### Alexandria-inventory

Alexandria-inventory will have an internal infrastructure format (Alexandria JSON) to define an entire datacenter structure. This format will be used for an internal use. Some drivers will be used to transcode this format to 3rd party format :
- one CMDB driver (v1)
- one or more HW connector driver (v1)

The CMDB.ITOP driver will transcode a complete “Alexandria JSON” datacenter structure to/from a comprehensive format used by ITOP. This driver will forge a RESTful request for the ITOP CMDB to put/get information to/from the CMDB.  
The HW.redfish driver will transcode a complete “Redfish DMTF” CI file to a  “Alexandria JSON” CI file.
Alexandria-inventory will gather “Redfish DMTF” file on a regular basis, and will update the CMDB if needed (md5sum check between the old/new DMTF file to detect changes)

The “Alexandria JSON” structure v1 is the following:
{
"Id": "DataCenter", 
"Name": "Data Center", 
"AlexandriaVersion": "1.0", 
"Links": { 
    "Systems": { 
        "Chassis": { 
            "Managers": { 
   "RowofRack": {
       "Rack": 
...
TO BE WRITTEN and VALIDATED
}

The idea is to be able to address full DCs in a single structure (v1 focusses on cthe compute part, while further version will add storage and network). A DC can contain Rows of Racks, Racks, Systems, Chassis. A Rows of Rack can contain only Racks. A Rack can contain Systems and Chassis. A Chassis can contain Systems. All may have a Manager.

### Alexandria-deploy

Alexandria-deploy will be used obviously to…. deploy some operating system on top of servers.
Alexandria-deploy will use some drivers to handle the hardware lifecycle management: Alexandria.ironic, Alexandria.mondorescue, etc.

[[ /images/design.png ]] 

[[ /images/design2.png ]] 

### Alexandria-API - TBD
### Alexandria-CLI - TBD
### Alexandria-GUI - TBD
### Use cases - TBD

### References :
[1] Combodo’s ITOP : http://www.combodo.com/

[2] Redfish standard : http://dmtf.org/standards/redfish

