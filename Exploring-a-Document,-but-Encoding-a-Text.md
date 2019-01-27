# What is XML?  
 
XML stands for e**X**tensible **M**arkup **L**anguage.  
   
> XML is a metalanguage, that is, a language used to describe other languages, in this case, markup languages. This is why it is referred to as extensible - extending beyond basic markup. Historically, the word markup has been used to describe annotation or other marks within a text intended to instruct a compositor or typist how a particular passage should be printed or laid out. Examples include wavy underlining to indicate boldface, special symbols for passages to be omitted or printed in a particular font, and so forth. As the formatting and printing of texts was automated, the term was extended to cover all sorts of special codes inserted into electronic texts to govern formatting, printing, or other processing. Generalizing from that sense, we define markup, or (synonymously) encoding, as any means of making explicit an interpretation of a text.  A markup language must specify how markup is to be distinguished from text, what markup is allowed, what markup is required, and what the markup means. XML provides the means for doing the first three; encoder documentation is required for the last. --- [A Gentle Introduction to XML](http://www.tei-c.org/release/doc/tei-p5-doc/de/html/SG.html)    
     
XML is independent of proprietary software applications—which means that what you write in XML is freely exchangeable between computers of different kinds (across platform—as in Macs and PCs). It outlasts software obsolescence, because it’s a standard that can be read universally.  XML is used widely across the private and public sector to store and transport data; therefore, the documentation on the language is extensive. 
  
Humanities scholars use XML to represent their documents because the tree model is convenient both as a logical representation (meaning some aspects of the inherent structure of documents are tree-like) and for programming purposes (meaning computers can process tree representations efficiently).  
  
XML is more interested in the meaning of data than in its presentation. While most other markup languages are concerned with mimicking how the text appears XML because it does not have a fixed set of tags can extend beyond presentational markup. This makes XML documents multi-purposing. So that you can mark up a text only once and then use it for multiple purposes. For example: you might use the XML to render a traditionally-formatted PDF e-book or you might transform the text into an HTML webpage, or even into a bar graph.   
    
## Well-Formed XML  
1. The XML prolog is optional; however, if it exists, it must come first in the document.  
           _Example XML prolog:_ `<?xml version="1.0" encoding="UTF-8"?>`
2. XML documents must contain one root element that is the parent of all other elements.  
3. Every XML element must have a closing tag or be self-closing. Additionally, XML tags are case sensitive; therefore, start and end tags must be written with the same case.  
4. All XML elements must be properly nested within each other.    
5. Attribute values must always be quoted.   
## [This is an element!](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/element.jpg)   
![image of example XML element: <element attribute="attribteValue">Hello I am the content of this element.</element>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/element.jpg)    
## [This is a self-closing element!](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/selfClosing_element.jpg)  
![image of example self-closing element; <lb n="1251"/>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/selfClosing_element.jpg)  
  
## XML Nesting Analogies:  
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
