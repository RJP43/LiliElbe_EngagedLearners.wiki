**_markup_** = annotation or other marks within a text intended to instruct a compositor, typist, or web developer how a particular passage should be printed, laid out, or displayed  
  
**_markup language_** = set of markup conventions specifying how markup is to be distinguished from text, what markup is allowed, what markup is required, and what the markup means  
  
Generalizing from that sense, we define **_encoding_** as any means of making explicit an interpretation of a text using a markup language.
  
**_document_** =  
   
**_text_** =   
  
# What is XML?  
 
XML stands for e**X**tensible **M**arkup **L**anguage, and it’s a standard system for storing and accessing information used practically everywhere around the world. For our purposes as researchers, it’s an excellent method for storing information, and for preparing to share it with the public.  

## XML vs HTML
XML is frequently compared with HTML (*hypertext markup language*), the language in which web pages have generally been written because **both are _markup languages_**! Compared with HTML, XML has some important features that differentiate the two markup languages:  

* **XML** is extensible: it **does not consist of a fixed set of tags**;
* **XML documents must be well-formed** according to a defined syntax;
* an **XML document can be formally validated against a schema** of some kind;
* XML is more interested in the meaning of data than in its presentation.  

The lack of structural consistency in HTML documents makes it difficult for computer programs to locate, extract or update data.  XML resolves this problem, by demanding that document authors get structure and syntax right.  

We write XML to form hierarchies (or nested structures) of information in order to locate and extract said information (whether that be for presentation as HTML, creation of data visualizations, or more simply—information searchability.)  
   
**XML is more interested in the meaning of data than in its presentation.** While most other markup languages are concerned with mimicking how the text appears XML because it does not have a fixed set of tags can extend beyond presentational markup. This makes XML documents multi-purposing. So that you can mark up a text only once and then use it for multiple purposes. For example: you might use the XML to render a traditionally-formatted PDF e-book or you might transform the text into an HTML webpage, or even into a bar graph.   

### Other XML advantages
1. XML is independent of proprietary software applications—which means that what you write in XML is freely exchangeable between computers of different kinds (across platform—as in Macs and PCs). 
2. XML outlasts software obsolescence, because it’s a standard that can be read universally.  
3. XML is used widely across the private and public sector to store and transport data; therefore, the documentation on the language is extensive. 

***
    
## Well-Formed XML  
* The XML prolog is optional; however, if it exists, it must come first in the document.  
           _Example XML prolog:_ `<?xml version="1.0" encoding="UTF-8"?>`
* XML documents must contain one root element that is the parent of all other elements.  
* Every XML element must have a closing tag or be self-closing. Additionally, XML tags are case sensitive; therefore, start and end tags must be written with the same case.  
* All XML elements must be properly nested within each other.    
* Attribute values must always be quoted.  
     
### [This is an element!](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/element.jpg)   
![image of example XML element: <element attribute="attribteValue">Hello I am the content of this element.</element>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/element.jpg)
* A **tag** is the text between the left angle bracket (`<`) and the right angle bracket (`>`). There are starting tags and ending tags. A start tag is defined with angle brackets, and an end tag looks like a start tag, except it has a forward slash after the opening angle bracket.  
* An **element** is the starting tag, the ending tag, and everything in between. This can include text and/or other elements. When we talk about an element, we’re referring to the whole thing. The element name refers to the text written inside of the start and end tags.  
* An **attribute** is a name-value pair inside the start tag of an element. Elements can include something called attributes—an additional markup that gives supplementary information about an element (attributes are sort of like adjectives, or descriptive modifiers). They consist of an attribute name and an attribute value.   

Here is an example of nested elements:
> `<person handle="RJP43" pronoun="she">Rebecca <surname>Parker</surname></person>`   
  
In special cases, XML elements can actually have no content at all! These are called self-closing elements and they have a special syntax so that they open and close inside a single tag.  
    
### [This is a self-closing element!](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/selfClosing_element.jpg)  
![image of example self-closing element; <lb n="1251"/>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/selfClosing_element.jpg)  
* Don't contain text or any other elements.  
* Consist of a single tag - *smush* the start and end tag together.  
* May have attributes. 
    
### XML Nesting Analogies:  
Elements when brought together conform to a particular hierarchy. 
1. [Nesting Dolls](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_nestingDolls.jpg)  
![photo of Russian Nesting Dolls with each doll sitting outside of their parent doll](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_nestingDolls.jpg)   
2. [Family Tree](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_FamilyTree.jpg)  
![a data tree with book as the root and page divisions as the youngest child](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_FamilyTree.jpg)  
3. [Boxes in Boxes](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_BoxesInBoxes.jpg)  
![a data visualization of a book's content divided out into boxes sitting within other boxes with book being the outer box and page divisions being the smallest most internal box](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_BoxesInBoxes.jpg)
     
## XML Reserved Characters & How To Escape Them
`<` less than - `&lt;`      
`>` greater than - `&gt;`  
`&` ampersand - `&amp;`  	    
`'` apostrophe - `&apos;`    
`"` quotation mark - `&quot;`   
  
## XML Comments  
The syntax for writing comments in XML is:  
`<!-- This is a comment -->`  
_Note: Two dashes in the middle of a comment are not allowed._ 
  
***  
  
# XML beyond Document Markup  
  
## [This is an XML file, in outline-view!](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_outlineView.jpg)  
![screenshot of oXygen outline view for the Danish MIW edition](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_outlineView.jpg)   
