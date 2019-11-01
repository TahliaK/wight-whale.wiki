XmlHandler provides a simple method for read/writing any appropriately annotated Java class. - E.g.

    import javax.xml.bind.annotation.*;
    @XmlAccessorType(XmlAccessType.FIELD)
    @XmlRootElement
    
    public class Foo {
        @XmlElement (name = "someName")
        private int field;
    }

There are 3 methods/tasks:
1. Create the XmlHandler for your class

`XmlHandler<Bar> handler = new XmlHandler<Bar>(new Bar().getClass());`

2. Use it to read from your file (in the "Files/" directory)

`Bar barObj = handler.readFromXml("directory", "filename.extension")`

3. Use it to write to a file (in the "Generated/" directory)

`handler.writeToXml(barObj, "directory", "Bar_ID");`

Hints:

If the constructor fails, it will log it as Log.type.ERROR; that object will not execute the read/write functions. The constructor will only fail if there is an error in the Xml Annotations of the class that is used in construction.

File outputs go to:  "[Project file]/Generated/[dir String]/[itemId String].xml". (".xml" is always appended)
File inputs come from: "[Project file]/Files/[dir String]/[filename]" (".xml" is not appended - you must include it).

The directory is optional; if you want to use the root Files/ or Generated/ directories, use an empty string (`""`) as that variable.