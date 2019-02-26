# What is metadata?  
Metadata literally means data about data. When preparing digital surrogates, the metadata is information about how documents were prepared, what materials they are made of, how those materials are represented (for example, a photograph of a physical piece of paper, or the piece of paper itself). The metadata also includes information about who prepared the documents, where they are stored, and who is involved in transcribing and representing them in the current document. The people who were involved in producing and reproducing the documents all had a hand in its transmission, and their identities and roles are also part of a document’s metadata.  
  
# What the TEI Header?  
The TEI Header (or the TEI document encoding completed in the `<teiHeader>` element) is designed to store metadata, and it can be very complex when representing a digital surrogate, because it should contain information about the document being represented and whatever is known of its provenance (or origins), as well as information about the person encoding it now and the date and time of its encoding as a TEI document. In the [TEI Header Exercise](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/Exercises/TEIheader_exercise.md) each team of learners will gain some experience with thinking about how to encode metadata following [the TEI Header Section of the TEI Guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/HD.html) as a standard for sustainable practice and our sample `<teiHeader>` element below.  
  
## Sample `<teiHeader>` 

[Download "RAW" XML containing the teiHeader template here.](https://raw.githubusercontent.com/RJP43/LiliElbe_EngagedLearners/master/ProjectDocs/TEIHeader_Template.xml)  
  
````

<!-- In this sample TEI header, we have provided several different examples of how names and dates are to be represented. For names used in the text, whether narrative or historical, the persName element gets the @key attribute with a value that should match their name in the Prosopography. For project team members and organizations use the @ref attribute and the two-letter (or three-letter, if available in the info provided) initials of the person on the persName/orgName elements. For dates notice there are some instances where exact dates are given and other places only month ranges are available. While in this template we have placed certain date formats in particular resp. statements, the matching is arbitrary and encoders should use whichever format fits the info provided for each resp. statement. -->

   <teiHeader>
      <fileDesc>
         <titleStmt>
            <!-- For Letters -->
            <title>
               Letter to <persName key=""><!-- Person Letter Is Addressed To --></persName>
            </title>            
            <!-- For texts with translations (that are not letters) -->            
               <title><!--Include title of original work here.--></title>
               <title xml:lang="eng"><!--Include translated title of original work here!--></title> 
            
            <author>
               <persName key=""><!-- Writer of Letter; or author of text --></persName>
            </author>           
            <respStmt>
               <resp>Photographed <date>August 16-17, 2017</date> by</resp>
               <persName ref="plc">Pamela Caughie</persName>
            </respStmt>
            <respStmt>
               <resp>Images prepared from <date>August to December, 2018</date> by</resp>
               <persName ref="mg">Matthew Gallagher</persName>
            </respStmt>
            <respStmt>
               <resp>Transcription completed from <date><!-- month --> to <!--month-->,
                     <!-- year --></date> by</resp>
               <persName><!-- Name of Transriber --></persName>
            </respStmt>
            <respStmt>
               <resp>Translation completed from <date><!-- month --> to <!--month-->,
                     <!-- year --></date> by</resp>
               <persName><!-- Name of Translator --></persName>
            </respStmt>
            <respStmt>
               <resp>Translation reviewed in <date><!-- month -->, <!-- year --></date> by</resp>
               <persName><!-- Name of Translation Reviewer --></persName>
            </respStmt>
            <respStmt>
               <resp>Encoding completed from <date><!-- month --> to <!--month-->,
                     <!-- year --></date> by</resp>
               <persName><!-- Name of Encoder --></persName>
            </respStmt>
            <respStmt>
               <resp>Encoding assistance and/or XML proofing completed by</resp>
               <persName ref="rjp">Rebecca J. Parker</persName>
               <persName><!-- Name of Encoder/Proofer --></persName>
               <persName><!-- Name of Encoder/Proofer --></persName>
            </respStmt>
            <respStmt>
               <resp>Assigned <date>Spring 2019</date> Engaged Learner(s)</resp>
               <persName><!-- Name of Learner --></persName>
               <persName><!-- Name of Learner --></persName>
               <persName><!-- Name of Learner --></persName>
            </respStmt>
            <respStmt>
               <resp>XML transformed into HTML on
                     <date><!-- exact transformation date yyyy-mm-dd --></date> by</resp>
               <persName ref="rjp">Rebecca J. Parker</persName>
            </respStmt>
            <respStmt>
               <resp>HTML proofing completed from <date><!-- month --> to <!--month-->,
                     <!-- year --></date> by</resp>
               <persName><!-- Name of Encoder/Proofer --></persName>
               <persName><!-- Name of Encoder/Proofer --></persName>
            </respStmt>
            <sponsor>Loyola University Chicago</sponsor>
            <sponsor>Loyola's Center for Textual Studies and Digital Humanities</sponsor>
            <sponsor>Danish Arts Foundation</sponsor>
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
                  4.0 International licence.</licence>
            </availability>
         </publicationStmt>
         <sourceDesc>
            <p><!-- describe anything you think worth noting about the physical text document from looking at the photograph; encoder's description must be in complete, logical sentences --></p>
         </sourceDesc>
      </fileDesc>
   </teiHeader>

````  
  
### Other Examples of `<teiHeaders>`  

* The Digital Repository Manager at Northeastern University Libraries, [@sarahjeansweeney](https://github.com/sarahjeansweeney) on GitHub, has a repository called [TEI2MODS ➡️ sample records](https://github.com/sarahjeansweeney/TEI2MODS/tree/master/sample%20records) with a variety of examples. [`tei_full_metadata.xml`](https://github.com/sarahjeansweeney/TEI2MODS/blob/master/sample%20records/tei_full_metadata.xml) being one of the more filled out samples.  
 
* TEI council member and University of Pittsburgh Associate English professor, [@ebeshero](https://github.com/ebeshero) on GitHub, displays the metadata for each document in the [Digital Mitford archive](http://digitalmitford.org/index.html) alongside the encoded transcription. See a [sample letter rendering here](http://digitalmitford.org/getLetterText.php?uri=1818-01-12_WElford.xml) and [the underlying XML (with `<teiHeader>` element) here](http://digitalmitford.org/getLetterTEI.php?letterPath=/db/mitford/letters/1818-01-12_WElford.xml).  
