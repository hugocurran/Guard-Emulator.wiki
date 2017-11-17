The original .proto file from Pitch uses the obsolete proto2 format.

The one used in this project has been reformatted to proto3 by:
* Added in syntax=proto3
* Creating a dummy entry in the message type Enum (id=0)
* Remove all 'required' and 'optional' statements (moved to comments so they show in Intellisense)
* Added in c# namespace reference

[HPSD081.proto](https://github.com/hugocurran/Guard-Emulator/blob/master/HPSD/HPSD081.proto)
