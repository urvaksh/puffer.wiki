# Converters

Converters are the most basic functionality in puffer, however since the framweork provides intellegent defaults, we have no need custom implementations of Convertors in most cases.

## The Converter interface

Converter is a generic interface that has methods to convert from a packet message string to an object _hydrate_ and a method to reverse the conversion called _stringify_.
```Java
public interface Converter<T> {
	public T hydrate(Field field, String message);
	public String stringify(Field field, T entity);
}

```

## The default converters
Puffer provides the following converters to convert between objects and Strings for packets. These converters are automatically loaded and picked by puffer based on the type of field:

#### AnnotationBasedDateConverter
Converts strings to java.util.Date(_s_) based on the format specified using the @TemporalFormat annotation
```Java
@PacketMessage(position = 2, length = 8)
@TemporalFormat("ddMMyyyy")
private Date date;
```
#### BooleanConverter
Converts strings to Boolean(_s_) based on the format specified using the @BooleanFormat annotation
```Java
@PacketMessage(position=1, length=1)
@BooleanFormat(defaultValue=false, trueValue="Y", falseValue="N")
public Boolean bool;
```

#### NumberConverter
The number converter converts between Strings and the following Number types:

* Integer
* Long
* Double
* Float
* Short
* Byte
* BigDecimal
* BigInteger

```Java
@PacketMessage(position=5, length=10)
public Float amount;
```

#### CharacterConverter
Probably the simplest converter that converts between Strings and Character(_s_). Simply picks the first character!!!
```Java
@PacketMessage(position=5, length=1)
public Character char;
```

#### StringConverter
Converts strings to strings!!!
If you ask why this is needed, the framework does not provide any special treatment to any data type, even if it's a String, it must go through a converter.
```Java
@PacketMessage(position=5, length=10)
public String name;
```

#### DefaultConverter
This is the converter that encompasses all the aformentioned converters and selects them based on the datatypes. **This is the converter that is the default converter specified in @PacketMessage - that's why you don't need to specify any of the above converters explicitly.**

## Writing a custom converter

Although all the basic conversions are handeled, users can create their own Converters.

Example: The fixed length field contains an amount, which maps to a Double, however in the message there are no decimal points, the last two digits are considered to be the decimals. In this case a developer would write their own converter:

```Java
public class AmountConverter implements Converter<Double> {

    //Provided by framework
    private Converter<Number> delegate = new NumberConverter();

    @Override
    public Double hydrate(Field field, String message) {
        //Cast to Double since the field object identifies it as a Double
        Double value = (Double)delegate.hydrate(field,message);
        return value/100; //Divide by hundred to move the decimal
    }

    @Override
    public String stringify(Field field, Double entity) {
        return delegate.stringify(field, entity*100);
    }

}
```
and now in the class:
```Java
class OrderDetail extends AbstractPacket{
    @PacketMessage(position=3, length=5, converter=AmountConverter.class)
    private Double amount;

}
```