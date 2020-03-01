
                                            **# XML documentation**

Introduction: XML stands for Extensible Markup Language and is a text-based markup language derived from Standard Generalized Markup Language (SGML). This documentation will teach us the basics of XML. The documentation is divided into sections such as XML Basics, Advanced XML, and XML tools. Each of these sections contain related topics with simple and useful examples.
This reference has been prepared for beginners to help them understand the basic to advanced concepts related to XML. This document will give us enough understanding on XML from where we can take our self to a higher level of expertise. Before proceeding with this tutorial, you should have basic knowledge of HTML and JavaScript. 

Uses of XML: The uses of XML is given below:
•	XML can work behind the scene to simplify the creation of HTML documents for large web sites.
•	XML can be used to exchange the information between organizations and systems.
•	XML can be used for offloading and reloading of databases.
•	XML can be used to store and arrange the data, which can customize your data handling needs.
•	XML can easily be merged with style sheets to create almost any desired output.
•	Virtually, any type of data can be expressed as an XML document.

Implementation

XML Naming Rules:
•	Element names are case-sensitive
•	Element names must start with a letter or underscore
•	Element names cannot start with the letter’s xml (or XML, or Xml, etc.)
•	Element names can contain letters, digits, hyphens, underscores, and periods
•	Element names cannot contain spaces

Best Naming Practices: 
•	Create descriptive names, like this: <person>, <firstname>, <lastname>.
•	Create short and simple names, like this: <book_title> not like this: <the_title_of_the_book>.
•	Avoid "-". If you name something "first-name", some software may think you want to subtract "name" from "first".
•	Avoid ".". If you name something "first.name", some software may think that "name" is a property of the object "first".
•	Avoid ":". Colons are reserved for namespaces (more later).
•	Non-English letters like éòá are perfectly legal in XML, but watch out for problems if your software doesn't support them.


Naming Styles
There are no naming styles defined for XML elements. But here are some commonly used:
Style	Example	Description
Lower case	<firstname>	All letters lower case
Upper case	<FIRSTNAME>	All letters upper case
Underscore	<first_name>	Underscore separates words
Pascal case	<FirstName>	Uppercase first letter in each word
Camel case	<firstName>	Uppercase first letter in each word except the first


Avoid XML Attributes: Some things to consider when using attributes are
•	attributes cannot contain multiple values (elements can)
•	attributes cannot contain tree structures (elements can)
•	attributes are not easily expandable (for future changes)

Solving the Name Conflict Using a Prefix
•	Name conflicts in XML can easily be avoided using a name prefix.
•	This XML carries information about an HTML table, and a piece of furniture:

<h:table>
  <h:tr>
    <h:td>Apples</h:td>
    <h:td>Bananas</h:td>
  </h:tr>
</h:table>

<f:table>
  <f:name>African Coffee Table</f:name>
  <f:width>80</f:width>
  <f:length>120</f:length>
</f:table>

In the example above, there will be no conflict because the two <table> elements have different names.

XML Namespaces - The xmlns Attribute:
•	When using prefixes in XML, a namespace for the prefix must be defined.
•	The namespace can be defined by an xmlns attribute in the start tag of an element.
•	The namespace declaration has the following syntax. xmlns:prefix="URI".


<root>

<h:table xmlns:h="http://www.w3.org/TR/html4/">
  <h:tr>
    <h:td>Apples</h:td>
    <h:td>Bananas</h:td>
  </h:tr>
</h:table>

<f:table xmlns:f="https://www.w3schools.com/furniture">
  <f:name>African Coffee Table</f:name>
  <f:width>80</f:width>
  <f:length>120</f:length>
</f:table>

</root>

In the example above:
•	The xmlns attribute in the first <table> element gives the h: prefix a qualified namespace.
•	The xmlns attribute in the second <table> element gives the f: prefix a qualified namespace.
•	When a namespace is defined for an element, all child elements with the same prefix are associated with the same namespace.

XML tree structure: XML documents are formed as element trees. An XML tree starts at a root element and branches from the root to child elements. All elements can have sub elements (child elements). Example given below:
<root>
  <child>
    <subchild>.....</subchild>
  </child>
</root>




Viewing XML Files:

<?xml version="1.0" encoding="UTF-8"?>
 - <note>
       <to>Tove</to>
       <from>Jani</from>
       <heading>Reminder</heading>
       <body>Don't forget me this weekend!</body>
   </note>

Look at the XML file above in your browser: note.xml
Most browsers will display an XML document with color-coded elements.
Often a plus (+) or minus sign (-) to the left of the elements can be clicked to expand or collapse the element structure.
To view raw XML source, try to select "View Page Source" or "View Source" from the browser menu.

The XMLHttpRequest Object:
The XMLHttpRequest object can be used to request data from a web server.
The XMLHttpRequest object is a developer dream, because you can:
•	Update a web page without reloading the page
•	Request data from a server - after the page has loaded
•	Receive data from a server - after the page has loaded
•	Send data to a server - in the background

Sending an XMLHttpRequest:
A common JavaScript syntax for using the XMLHttpRequest object looks much like this:

var xhttp = new XMLHttpRequest();
xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
       // Typical action to be performed when the document is ready:
       document.getElementById("demo").innerHTML = xhttp.responseText;
    }
};
xhttp.open("GET", "filename", true);
xhttp.send();


XML start tag: The beginning of every non-empty XML element is marked by a start-tag. Following is an example of start-tag. Example given below
<address>

XML end tag: Every element that has a start tag should end with an end-tag. Following is an example of end-tag. Example given below
</address>

XML empty tag: The text that appears between start-tag and end-tag is called content. An element which has no content is termed as empty. An empty element can be represented in two ways as follows.
A start-tag immediately followed by an end-tag as shown below –
<hr></hr>

A complete empty-element tag is as shown below –
<hr />
Empty-element tags may be used for any element which has no content.

XML comments: XML comment has the following syntax –
<!--Your comment-->
A comment starts with <!-- and ends with -->. You can add textual notes as comments between the characters. You must not nest one comment inside the other.


XML Comments Rules:
•	Comments cannot appear before XML declaration.
•	Comments may appear anywhere in a document.
•	Comments must not appear within attribute values.
•	Comments cannot be nested inside the other comments.

XML declaration: Following syntax shows XML declaration –
<?xml
   version = "version_number"
   encoding = "encoding_declaration"
   standalone = "standalone_status"
?>
Each parameter consists of a parameter name, an equals sign (=), and parameter value inside a quote. Following table shows the above syntax in detail –

Parameter	Parameter value	Parameter description
Version	1.0	Specifies the version of the XML standard used.
Encoding	UTF-8, UTF-16, ISO-10646-UCS-2, ISO-10646-UCS-4, ISO-8859-1 to ISO-8859-9, ISO-2022-JP, Shift_JIS, EUC-JP	It defines the character encoding used in the document. UTF-8 is the default encoding used.
Standalone	yes or no	It informs the parser whether the document relies on the information from an external source, such as external document type definition (DTD), for its content. The default value is set to no. Setting it to yes tells the processor there are no external declarations required for parsing the document.
Declaration rules: An XML declaration should abide with the following rules –
•	If the XML declaration is present in the XML, it must be placed as the first line in the XML document.
•	If the XML declaration is included, it must contain version number attribute.
•	The Parameter names and values are case-sensitive.
•	The names are always in lower case.
•	The order of placing the parameters is important. The correct order is: version, encoding and standalone.
•	Either single or double quotes may be used.
•	The XML declaration has no closing tag i.e. </?xml>

XML Declaration Examples: Following are few examples of XML declarations –

XML declaration with no parameters –
<?xml >

XML declaration with version definition –
<?xml version = "1.0">

XML declaration with all parameters defined –
<?xml version = "1.0" encoding = "UTF-8" standalone = "no" ?>


XML declaration with all parameters defined in single quotes –

<?xml version = '1.0' encoding = 'iso-8859-1' standalone = 'no' ?>




















 
