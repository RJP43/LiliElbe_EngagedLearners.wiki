# What is metadata?  
Metadata literally means data about data. When preparing digital surrogates, the metadata is information about how documents were prepared, what materials they are made of, how those materials are represented (for example, a photograph of a physical piece of paper, or the piece of paper itself). The metadata also includes information about who prepared the documents, where they are stored, and who is involved in transcribing and representing them in the current document. The people who were involved in producing and reproducing the documents all had a hand in its transmission, and their identities and roles are also part of a document’s metadata.  
  
# What the TEI Header?  
The TEI Header (or the TEI document encoding completed in the `<teiHeader>` element) is designed to store metadata, and it can be very complex when representing a digital surrogate, because it should contain information about the document being represented and whatever is known of its provenance (or origins), as well as information about the person encoding it now and the date and time of its encoding as a TEI document. In the [TEI Header Exercise](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/Exercises/TEIheader_exercise.md) each team of learners will gain some experience with thinking about how to encode metadata following [the TEI Header Section of the TEI Guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/HD.html) as a standard for sustainable practice and our sample `<teiHeader>` element below.  
  
## Sample `<teiHeader>` 

[Download "RAW" XML containing the teiHeader template here.](https://raw.githubusercontent.com/RJP43/LiliElbe_EngagedLearners/master/ProjectDocs/TEIHeader_Template.xml)   

**Quick Link: [list of identified team member IDs](https://github.com/RJP43/LiliElbe_EngagedLearners/issues/35#issuecomment-476646163).**    
  
### Other Examples of `<teiHeader>` Elements     

* The Digital Repository Manager at Northeastern University Libraries, [@sarahjeansweeney](https://github.com/sarahjeansweeney) on GitHub, has a repository called [TEI2MODS ➡️ sample records](https://github.com/sarahjeansweeney/TEI2MODS/tree/master/sample%20records) with a variety of examples. [`tei_full_metadata.xml`](https://github.com/sarahjeansweeney/TEI2MODS/blob/master/sample%20records/tei_full_metadata.xml) being one of the more filled out samples.  
 
* TEI council member and University of Pittsburgh Associate English professor, [@ebeshero](https://github.com/ebeshero) on GitHub, displays the metadata for each document in the [Digital Mitford archive](http://digitalmitford.org/index.html) alongside the encoded transcription. See a [sample letter rendering here](http://digitalmitford.org/getLetterText.php?uri=1818-01-12_WElford.xml) and [the underlying XML (with `<teiHeader>` element) here](http://digitalmitford.org/getLetterTEI.php?letterPath=/db/mitford/letters/1818-01-12_WElford.xml).  
