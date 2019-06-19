# What is metadata?  
Metadata literally means data about data. When preparing digital surrogates, the metadata is information about how documents were prepared, what materials they are made of, how those materials are represented (for example, a photograph of a physical piece of paper, or the piece of paper itself). The metadata also includes information about who prepared the documents, where they are stored, and who is involved in transcribing and representing them in the current document. The people who were involved in producing and reproducing the documents all had a hand in its transmission, and their identities and roles are also part of a document’s metadata.  
  
# What the TEI Header?  
The TEI Header (or the TEI document encoding completed in the `<teiHeader>` element) is designed to store metadata, and it can be very complex when representing a digital surrogate, because it should contain information about the document being represented and whatever is known of its provenance (or origins), as well as information about the person encoding it now and the date and time of its encoding as a TEI document. In the [TEI Header Exercise](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/Exercises/TEIheader_exercise.md) each team of learners will gain some experience with thinking about how to encode metadata following [the TEI Header Section of the TEI Guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/HD.html) as a standard for sustainable practice and our sample `<teiHeader>` element below.  
  
## Sample `<teiHeader>` 

[Download "RAW" XML containing the teiHeader template here.](https://raw.githubusercontent.com/RJP43/LiliElbe_EngagedLearners/master/ProjectDocs/TEIHeader_Template.xml)   
OR   
Copy/Paste from the `code` segments below each section of the `<teiHeader>` element that applies to the specific XML text-type you are working with.     
  
````
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="LEDA_ODD.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">
````
In this sample TEI header, we have provided several different examples of how names and dates are to be represented. For names used in the text, whether narrative or historical, the `<persName>` element gets the `@key` attribute with a value that should match the person's name in the [Prosopography](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/ProjectDocs/LEDA_Prosopography.xml). For project team members  on the `<persName>` element use the `@ref` attribute and the attribute-value should be the two-letter (or three-letter, if available in the info provided) initials of the person being referenced as `<resp>` or responsible for something with in a `<respStmt>`.  
### Title     
````
   <teiHeader>
      <fileDesc>
         <titleStmt>
            <!-- For Letters: Remove the following if not encoding a letter -->
            <title>
               <date><!--date defined in teiHeader info; numerical values of filename (which indicate letter date)--></date>
               Letter to <persName key=""><!-- Person Letter Is Addressed To --></persName>
            </title>
            
            <!-- For Articles: Remove the following if not encoding an article -->
            <title><!-- Name of Newspaper/Journal/Magazine-->
               <date><!-- article publication date in yyyy-mm-dd --></date></title>
            
            <!-- For Book Chapters; Remove the following if not encoding a book chapter -->
            <title><!-- Chapter Title (in English) if not just numerical value; otherwise "Chapter #" --> within
               <hi rend="italics"><!-- Book Title --></hi></title>
            <!-- Example: <title>Foreword within <hi rend="italics">Man into Woman</hi></title> -->
            
            <!-- For Editions; Remove the following if not encoding a book chapter -->
            <title><!-- Language --> Edition</title>
  ````  
### Author  
  ````        
            <author>
               <persName key=""><!-- Writer of Letter; or Author of Text --></persName>
            </author>
  ````   
### Responsibility Statements - Formatting dates and Adding Team Member IDs           
**Formatting dates in <respStmt> elements:**    
If given exact date(s): `<date>Month(written out) day#-day#, Year(as YYYY)</date>` OR `<date>Month(written out) day#, Year(as YYYY)</date>`  
  
If given month range: `<date>Month(written out), Year(as YYYY) to Month, Year</date>` OR `<date>Month to Month, Same Year</date>`  
  
If given month: `<date>Month(written out), Year(as YYYY)</date>`   
  
**People in <respStmt> elements:**   
Each person on the project team has a special ID (including you as an encoder). These IDs should be used in the blank ref attribute-values below. IDs are created by taking the first and last initial of the person's name. Some team members have asked to be identified with three initials. If encoding supplemental materials (letters, articles, book sections) reference our [teiHeader information spreadsheet](https://docs.google.com/spreadsheets/d/1yrAgk_F5xjuH9PuGPC4IcQKpynV04X9tASpehm_9-vQ/edit?usp=drivesdk) for `<respStmt>` info. as well as our [list of identified team member IDs](https://github.com/RJP43/LiliElbe_EngagedLearners/issues/35#issuecomment-476646163).     
````
            <respStmt>
               <resp>Photographed <date><!--insert date; see formatting suggestions above--></date>
                  by</resp>
               <persName ref=""><!-- Name of Photographer --></persName>
            </respStmt>
            <respStmt>
               <resp>Images prepared
                  <date><!--insert date; see formatting suggestions above--></date> by</resp>
               <persName ref=""><!-- Name of Image Preparer --></persName>
            </respStmt>
            <respStmt>
               <resp>Transcription completed
                  <date><!--insert date; see formatting suggestions above--></date> by</resp>
               <persName ref=""><!-- Name of Transriber --></persName>
            </respStmt>
            <respStmt>
               <resp>Translation completed
                  <date><!--insert date; see formatting suggestions above--></date> by</resp>
               <persName ref=""><!-- Name of Translator --></persName>
            </respStmt>
            <respStmt>
               <resp>Translation reviewed
                  <date><!--insert date; see formatting suggestions above--></date> by</resp>
               <persName ref=""><!-- Name of Translation Reviewer --></persName>
            </respStmt>
            <respStmt>
               <resp>Encoding completed
                  <date><!--insert date; see formatting suggestions above--></date> by</resp>
               <persName ref=""><!-- Name of Primary Encoder --></persName>
            </respStmt>
            <respStmt>
               <resp>Encoding assistance and/or XML proofing completed by</resp>
               <persName ref="rjp">Rebecca J. Parker</persName>
               <persName ref=""><!-- Name of Encoder/Proofer --></persName>
               <!-- Remove any additional persName elements not used -->
               <persName ref=""><!-- Name of Encoder/Proofer --></persName>
               <!-- Remove any additional persName elements not used -->
            </respStmt>
            <respStmt>
               <resp>XML transformed into HTML
                  <date><!-- exact transformation date yyyy-mm-dd --></date> by</resp>
               <persName ref="rjp">Rebecca J. Parker</persName>
            </respStmt>
            <respStmt>
               <resp>HTML proofing completed
                  <date><!--insert date; see formatting suggestions above--></date> by</resp>
               <persName ref=""><!-- Name of Proofer --></persName>
               <persName ref=""><!-- Name of Proofer --></persName>
               <!-- Remove any additional persName elements not used -->
            </respStmt>
````
### Archive and Publication Info.    
````
            <sponsor>Loyola University Chicago</sponsor>
            <sponsor>Loyola's Center for Textual Studies and Digital Humanities</sponsor>
         </titleStmt>
         <publicationStmt>
            <authority>Lili Elbe Digital Archive</authority>
            <pubPlace>Chicago, IL, USA</pubPlace>
            <date>July 6th, 2019</date>
            <availability>
               <p>Reproduced by courtesy of the <orgName><!-- name of archive --></orgName> in
                  <placeName><!-- location of archive --></placeName>
               </p>
               <licence>Distributed under a Creative Commons Attribution-NonCommercial-ShareAlike
                  4.0 International license.</licence>
            </availability>
         </publicationStmt>
````
### Source Description   
````
         <sourceDesc>
            <p><!-- describe anything worth noting about the physical text document from looking at the facsimile images;
               encoder's description must be in complete, logical sentences --></p>
         </sourceDesc>
      </fileDesc>
````  
### Encoding Description
````
         <encodingDesc>
            <editorialDecl>
                <!--use elements listed under "May Contain" section of TEI editorialDecl description (https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-editorialDecl.html)  
and internal p elements to describe anything unique about the text's encoding--><!--For example: 
                <normalization>
                    <p>In our encoding of this edition, we have moved each chapter's first-page number, originally
                        appearing at the bottom of the print page, to the beginning of the page's
                        text before the chapter heading. The pb element in the TEI P5 guidelines stands for page
                        beginning and throughout the rest of the document page numbers appear at the
                        beginning of the page; therefore, in order to simplify our processing we
                        have altered the placement of each chapter's first page's number.</p>
                </normalization>-->
                <hyphenation>
                    <p>We have removed line-break hyphenation that appears in the printed text during
                        digitization and encoding. Original hyphenation can be consulted in the
                        facsimile images.</p>
                <!--every document must include this hyphenation element and internal text; copy directly!-->
                </hyphenation>
            </editorialDecl>
        </encodingDesc>
````
### Body Section (gets replaced by basic text-type encoding)   
````    
</teiHeader>   
   <text>
      <body>
         <p>Some text here.</p>
      </body>
   </text>
</TEI>
````  
  
### Other Examples of `<teiHeader>` Elements     

* The Digital Repository Manager at Northeastern University Libraries, [@sarahjeansweeney](https://github.com/sarahjeansweeney) on GitHub, has a repository called [TEI2MODS ➡️ sample records](https://github.com/sarahjeansweeney/TEI2MODS/tree/master/sample%20records) with a variety of examples. [`tei_full_metadata.xml`](https://github.com/sarahjeansweeney/TEI2MODS/blob/master/sample%20records/tei_full_metadata.xml) being one of the more filled out samples.  
 
* TEI council member and University of Pittsburgh Associate English professor, [@ebeshero](https://github.com/ebeshero) on GitHub, displays the metadata for each document in the [Digital Mitford archive](http://digitalmitford.org/index.html) alongside the encoded transcription. See a [sample letter rendering here](http://digitalmitford.org/getLetterText.php?uri=1818-01-12_WElford.xml) and [the underlying XML (with `<teiHeader>` element) here](http://digitalmitford.org/getLetterTEI.php?letterPath=/db/mitford/letters/1818-01-12_WElford.xml).  
