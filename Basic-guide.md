## Terminology
* *Tag* is a markup construct that begins with `<` and ends with `>`. 

  Three kinds of tags:
  * *Start-tag* - `<start>`;
  * *End-tag* - `</end>`;
  * *Empty-element tag* - `<empty />`.

* *Tag name* is a word between `<` and `>`.

* *Element* is a document component which either begins with opening tag and ends with closing type or consists of singe empty-element tag. Element can contain both text and other elements.
* *Child element* is an element inside other element.
* *Element content* is everything placed between start-tag and end-tag of an element.

  Examples of elements:
  ```xml
  <tag>Element-content</tag>
  ```
  ```xml
  <tag1>
    Element-1 content
    <!--tag2 is also part of element-1 content-->
    <tag2>
      Element-2 content
    </tag2>
  </tag1>
  ```
  ```xml
  <empty />
  ```

* *Attribute* is a key-value pair inside a start-tag or empty element-tag. Example of attribute: `<tag key="value" />`.

## Case class to XML document mapping
Consider XML document below:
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
It can be processed with following code:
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

In this code `ElementEncoder` and `ElementDecoder` are derived for every case class. These are the key typeclasses of phobos library. They describe encoding and decoding of element content. `ElementEncoder` and `ElementDecoder` instances are defined for several simple types (strings, numbers etc.) and they must be derived with `deriveElementEncoder`/`deriveElementDecoder` macro for case classes.

Case class parameters correspond to element children elements, attributes or text content.

### Children elements
`ElementEncoder` and `ElementDecoders` typeclasses don't define tag name, so they could be used for working with elements with same structure but different names (like `departure` and `arrival`). Tag name for child element is defined by appropriate parameter name.

### Atrributes
Parameters which have `@attr` annotation (like `currency`) are considered as attributes. Attribute name is also defined with parameter name. Attribute encoding and decoding is described with `AttributeEncoder` and `AttributeDecoder` typeclasses. They are defined for simple types and can't be derived.

### Text content
Parameters with `@text` annotation (like `value`) are used for working with elements which have attributes, but don't have children elements (like `price`). It also can be used for working with mixed content (e.g `<p>This is <b>mixed</b> content inside "p" element</p>`). Case class can only have single `@text` annotation. Parameter name in this case is ignored. Text content is controlled with `TextEncoder` / `TextDecoder` typeclasses, which are defined for simple types.

Finally, `XmlEncoder`/`XmlDecoder` are constructed from element typeclasses for simple API:
```scala
trait XmlEncoder[A] {
  // ...
  def encode(a: A): String
}

trait XmlDecoder[A] {
  // ...
  def decode(a: String): A
}
```
To construct XML typeclass from element typeclass you must provide tag name:
```scala
implicit val journeyXmlEncoder: XmlEncoder[Journey] = XmlEncoder.fromElementEncoder("journey")
implicit val journeyXmlDecoder: XmlDecoder[Journey] = XmlDecoder.fromElementDecoder("journey")
```
*XmlEncoder and XmlDecoder are only typeclasses which can be used from user's code*.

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