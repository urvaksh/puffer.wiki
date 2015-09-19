# Composite Packets

If most of your packets follow a format, its easier and more Object Oriented to simply compose your objects:

## Sample Packet
As an example, lets assume the following sample packet structure for all packets.


| Field | Length |
|-------|--------|
| Header | 200 chars |
| Data Header | 20 chars |
| Packet Data | Packet Dependent |
| Footer | 8 chars |

A simple abstract class could be used as a parent of all such packets.
```Java
public class AbstractProviderPacket extends AbstractMessage {

  //Each of these extends AbstractMessage and have properties with appropriate annotations
  private ProviderHeader header = new ProviderHeader();
  private ProviderEnd footer = new ProviderEnd();
  private ProviderDataHeader dataHeader = new ProviderDataHeader();

  @Override
  public void parse(String packet){
    //First 200 characters go to the header and are parsed
    header.parse(packet.substring(0,200));
    //Next 20 characters go to the data header and are parsed
    dataHeader.parse(packet.substring(200,220));
    // The acctual packet is parsed
    super.parse(packet.substring(220,packet.length() - 8));
    //And finally the last 8 characters are the footer
    footer.parse(packet.substring(packet.length() - 8));
  }

  @Override
  public String stringify() {
    //Fetch the packet data and some systems require that the header specify the length.
    String packetStr = super.stringify();
    dataHeader.setPacketSize(packetStr.length+20);

    // Assemble the packet
    return new StringBuilder(header.stringify())
        .append(dataHeader.stringify())
        .append(packetStr)
        .append(footer.stringify())
  }

}
```
And the packets themselves would remain independent (which means you can start from position 1 - so any change in the header or data header would have no impace on the rest of your packets).
```Java
public class ProviderInformationRequestPacket extends AbstractProviderPacket{

  @PacketMessage (position=1, length=32, description="Identifier")
  private Long id;

  ......

}
```
