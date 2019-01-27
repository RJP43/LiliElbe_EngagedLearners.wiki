# What is XML?  
*coming soon*  
  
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
  
## [This is an example outline-view of an XML file.](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_outlineView.jpg)  
![screenshot of oXygen outline view for the Danish MIW edition](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_outlineView.jpg)   
   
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
