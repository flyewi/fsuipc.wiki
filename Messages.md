## ADDOFFSET
Message to ADD an Offset to FSUIPCServer

**Example Message**

`{ "taskname": "ADDOFFSET", 
            "OffsetMessage": { 
            "panel": "lightspanel", 
            "offsetname": "LTS_TaxiSw", 
            "offset": 0x64FA, 
            "type": "byte" 
      } 
}`

## SETVALUEDIRECT
Extended Parameters can be set directly.
PMDG uses additional parameters for external connection SDK.
These Offsets are write only.

**Example Message**
`{ 
   "taskname": "SETVALUEDIRECT", 
   "offsetname": "69749", 
   "value": "0" 
}`

##GETPANELITEMS
The values of all offsets which are grouped by a panelname during ADDOFFSET can be read with the GETPANELITEMS request

**Example Message**
`{ 
   "taskname": "GETPANELITEMS", 
   "panelname": 
   "performance" 
}`