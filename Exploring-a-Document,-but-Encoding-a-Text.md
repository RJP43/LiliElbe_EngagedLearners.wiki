# What is XML?  
*coming soon*  
  
## Well-Formed XML  
1. The XML prolog is optional; however, if it exists, it must come first in the document.  
           _Example XML prolog:_ `<?xml version="1.0" encoding="UTF-8"?>`
2. XML documents must contain one root element that is the parent of all other elements.  
3. Every XML element must have a closing tag or be self-closing. Additionally, XML tags are case sensitive; therefore, start and end tags must be written with the same case.   
![image of example XML element: <element attribute="attribteValue">Hello I am the content of this element.</element>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/element.jpg)    
![image of example self-closing element; <lb n="1251"/>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/selfClosing_element.jpg)  
4. All XML elements must be properly nested within each other. "Properly nested" simply means....*to be continued*  
5. Attribute values must always be quoted.   
  
## XML Reserved Characters & How To Escape Them
`<` less than - `&lt;`      
`>` greater than - `&gt;`  
`&` ampersand - `&amp;`  	    
`'` apostrophe - `&apos;`    
`"` quotation mark - `&quot;`   
  
## XML Comments  
The syntax for writing comments in XML is:  
`<!-- This is a comment -->`  
Two dashes in the middle of a comment are not allowed. 	
