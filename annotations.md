#Puffer Annotations

Puffer provides annotations to allow developers to declitarively map to from a fixed message. The annotations can be considered to be of two types: Basic or Primary annotations and Supplementary annotations.

>All the annotations are part of the package com.codeaspect.puffer.annotations

##Basic Annotations
The basic annotations are @Packet, @PacketMessage and @PacketList. 

###@Packet
The @Packet annotation is simply for documentation and is never required or even looked up. It has a single property called description which allows the developer to describe the contents of a packet.

```Java
@Packet(description="Order Details")
class OrderDetail extends AbstractPacket{
}
```

###@PacketMessage
The @PacketMessage annotation is the most important annotation in the framework (@PacketList is very important, however is only applies when you map Collections and works in conjunction with @PacketMessage). The @PacketMessage annotation allows the developer to specify the position and size of the field being mapped. 
Additionally it also allows the developer to specify the following:

* Converter : The logic to convert the contents of the field from the POJO to a String and vice versa. For example if the Fixed length string has a number which needs to be mapped to a Long, the logic to convert between the two must reside in the converter.
All converters must implement the Converter interface. If no converter is specified, the framework used the Default converter which converts all the basic types. More on Converters here.
* Numeric Sign : Allows the developer to specify how negitave numbers should be handled. Accepts an enum which value of the enum Numeric sigh which has the following options  
BRACKET_NOTATION : Negitave numbers are reperesented as [123] positive as 123
DEFAULT : Negitave numbers have the - sign ahead of them. Negitave numbers are reperesented as -123, positive as 123
NONE : There is no sign, numbers are assumed to always be positive
REQUIRED : The sign is always present. Negitave numbers are reperesented as -123, positive as +123
Default value is DEFAULT
* Padding character : The character to be used for padding. Default value is a space, if you are mapping numbers, please change this to 0 and Padding Side (next property) to left.
* Padding side : The side at which the padding will occour. Possible values are LEFT and RIGHT. Default value is right. the string will be padded with the aformentioned padding character

##Supplementary annotations
