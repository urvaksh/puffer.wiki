# Welcome to the puffer wiki!

###What does Puffer do?
Puffer is a framework which aids conversions between fixed length messages and POJOs in a declerative manner.

###How do I use puffer?
Puffer make sit extremly easy to use it's API. You simply have to extend the class AbstractPacket (more on why inheritance is necessary in the section of composing messages) and annotate the fields of the mapped class with @PacketMessage and @PacketList annotations.

Take the following example:
```Java
class OrderDetail extends AbstractPacket{

    @PacketMessage(position=1, length=5)
    private String name;

    @PacketMessage(position=2, length=8)
    @TemporalFormat("ddMMyyyy")
    private Date date;

    @PacketMessage(position=3, length=5)
    private Long amount;
}
```

And a fixed message 
```Java
"Item11508201300100"
```

The [@PacketMessage](http://projects.codeaspect.com/javadocs/puffer/apidocs/com/codeaspect/puffer/annotations/PacketMessage.html) annotation allows the developer to decelaritavely define to the framework the postition and length of the field that is being mapped to the fixed length message.There are other non-mandatory properties as well realted to conversion, however they are provided with intellegent deafults.