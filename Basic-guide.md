# Basic Guide
Case class represents XML element. Case class parameters are contents of element. There are three types of parameters:
* parameters with `@attr` annotation are attributes;
* ones with `@text` annotation are text;
* parameters without these two annotations are children elements.
Attributes' and children elements' labels are defined by parameter names.

For every case class, that has to be encoded, `ElementEncoder` instance is required. This can be done with `deriveElementEncoder` macro. To encode XML document `XmlEncoder` is also needed for case class representing root element. `XmlEncoder` can be created from `ElementEncoder` with `XmlEncoder.fromElementEncoder` function by providing name for root element. Decoding works the same way.

Scala classes below represent journey information, which can be encoded (and decoded) to XML. 
```scala
import ru.tinkoff.phobos.decoding._
import ru.tinkoff.phobos.encoding._
import ru.tinkoff.phobos.syntax._
import ru.tinkoff.phobos.derivation._

case class TravelPoint(country: String, city: String)
implicit val travelPointElementEncoder: ElementEncoder[TravelPoint] = deriveElementEncoder
implicit val travelPointElementDecoder: ElementDecoder[TravelPoint] = deriveElementDecoder

case class Price(@attr currency: String, @text value: Double)
implicit val priceElementEncoder: ElementEncoder[Price] = deriveElementEncoder
implicit val priceElementDecoder: ElementDecoder[Price] = deriveElementDecoder

case class Journey(price: Price, departure: TravelPoint, arrival: TravelPoint)
implicit val journeyElementEncoder: ElementEncoder[Journey] = deriveElementEncoder
implicit val journeyElementDecoder: ElementDecoder[Journey] = deriveElementDecoder
implicit val journeyXmlEncoder: XmlEncoder[Journey] = XmlEncoder.fromElementEncoder("journey")
implicit val journeyXmlDecoder: XmlDecoder[Journey] = XmlDecoder.fromElementDecoder("journey")
```

`Journey` class can be encoded to XML documents like this one:
```xml
<journey>
  <departure>
    <country>France</country>
    <city>Marcelle</city>
  </departure>
  <arrival>
    <country>Germany</country>
    <city>Munich</city>
  </arrival>
  <price currency="EUR">1000</price>
</journey>
```
Example of encoding and decoding:
```scala
val journey = 
  Journey(
    price = Price("EUR", 1000.0), 
    departure = TravelPoint("France", "Marcelle"), 
    arrival = TravelPoint("Germany", "Munich")
  )

val xml: String = XmlEncoder[Journey].encode(journey)
println(xml)

val decodedJourney = XmlDecoder[Journey].decode(xml)
println(decodedJourney)

assert(journey = decodedJourney)
```
## Namespaces
XML namespace can be defined and used this way:
```scala
import ru.tinkoff.phobos.Namespace
import ru.tinkoff.phobos.encoding._
import ru.tinkoff.phobos.derivation._
import ru.tinkoff.phobos.syntax._

case object foo
implicit val fooNamespace: Namespace[foo.type] = Namespace.mkInstance("example.com")

case class Bar(@xmlns(foo) baz: Int)
implicit val barElementEncoder: ElementEncoder[Bar] = deriveElementEncoder
implicit val barXmlEncoder: XmlEncoder[Bar] = XmlEncoder.fromElementEncoderNs("bar", foo)

println(XmlEncoder[Bar].encode(Bar(10)))
// <?xml version='1.0' encoding='UTF-8'?>
// <ans1:bar xmlns:ans1="example.com">
//   <ans1:baz>10</ans1:baz>
// </ans1:bar>
```

## Reducing boilerplate with annotations
All annotations are contained in `ru.tinkoff.phobos.annotations` package.
* `ElementCodec` derives `ElementEncoder` and `ElementDecoder` for case class:
  ```scala
  @ElementCodec
  case class Foo()
  ```
* `XmlCodec` derives `ElementEncoder`, `ElementDecoder`, `XmlEncoder` and `XmlDecoder` for provided name:
  ```scala
  @XmlCodec("foo")
  case class Foo()
  ```
* `XmlnsDef` provides `Namespace` instance for an object:
  ```scala
  @XmlnsDef("example.com")
  case object xpl
  ```
* `XmlCodecNs` works like `XmlCodec`, but it also requires namespace:
  ```scala
  @XmlCodecNs("foo", xpl)
  case class Foo()
  ```