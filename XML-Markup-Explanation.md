### **Tagging Rules**

Each individual chunk of XML text is contained within tags. The bracketed tags specify what is contained within them. Here is an example:

     <p>I am a completely random statement</p>

     This example shows a chunk of text contained within "p" tags, which specify that the 
     text is a paragraph. The first tag introduces the text, and the second tag - note that
     there is a forward-slash before the "p" this time - closes the box.

Smaller tags can also be nested within larger, encompassing tags, as shown in the example below:

     <body><p>I am another completely random statement</p></body>

     This example shows that a chunk of text is a "p", or paragraph, contained within a 
     "body", or the main body of the text you're scripting.

Each XML document for Manuscripts, Inscriptions, and Documents Club has a particular sequence of tags. See the example below for an explanation, between asterisks, of the functions of each box. If you would like, you can also copy a previously finished XML document and then change the contents to suit your current work. 

     <?xml version="1.0" encoding="UTF-8"?>
       <TEI xmlns="http://www.tei-c.org/ns/1.0">
         <teiHeader>
           <fileDesc>
             <titleStmt>
               <title> *Insert the manuscript's title here, such as "Natural History"* 
               </title>
                 <author> *Insert the author's name here, such as "Pliny the Elder"* 
                 </author>
                   <editor> *Insert an MID editor's name here, such as "John Smith". There
                   can be multiple "editor" boxes, one for each editor.* </editor>
             </titleStmt>
           <publicationStmt>
             <p> *Who published the document? We usually write "Digitally published through
             HC MID".* </p>
           </publicationStmt>
           <sourceDesc>
             <p> *What source did you look at when transcribing into the XML? One example 
             could be "Edited directly from manuscript photography of Pliny the Elder's 
             Bamberg Manuscript".* </p>
           </sourceDesc>
         </fileDesc>
       </teiHeader>
         <text>
           <body>
             <div n="36" > *This means that we're working on the manuscript's 36th book.*
               <div n="114r"> *This means that we're working on folio 114 recto of the text.
               Versos are labeled "v" instead of "r".*
                 <p> *This section is where you transcribe and mark up the actual text!*
                 </p>
               </div>
             </div>
           </body>
         </text>
       </TEI>

### **Current Tag List**

Tags nested within the "p" tag demonstrate particularly notable aspects of the manuscript's text itself. Below you will find explanations and examples of tags you might use in your markup.

* choice: This tag expresses a choice between two options and must be used when you see an inconsistent abbreviation 
     or a corrected error.
* abbr: This tag expresses a word in the text that is abbreviated. We only use this tag for abbreviations that do not 
     appear often.
* expan: This is the natural expansion of an abbreviated word.
* sic: This is a word as-is in the text, regardless of its errors.
* corr: This expresses the form of a word as corrected in the text.

      For abbreviations: <choice><abbr> *abbreviated form here* </abbr><expan> *expanded
                         form here* </expan></choice>
      For corrections: <choice><sic> *word as it is* </sic><corr> *corrected form of the
                       word* </corr></choice>

* persName: This tag expresses a human, character, or deity's name. You can find or create a URN for the persName in the plinius / datasets / persons.cex file. 
* placeName: This tag expresses a place's name. You can find or create a URN for the placeName in the plinius / datasets / places.cex file.

      For persNames: <persName n=" *insert URN here* "> *insert name from text here*
                     </persName>
      For placeNames: <placeName n=" *insert URN here* "> *insert name from text here*
                      </placeName>

* rs: This tag expresses a general-purpose name, whose type is specified with "type=" within the tag. We use the rs tag for ethnic groups (e.g. Cimbri) and personal adjectives (e.g. Claudian). You can find or create a URN for an rs type="ethnic" in the plinius / datasets / ethnic.cex file. For rs type ="padj" you can find or create a URN in plinius / datasets / persons.cex. Please note that the URN should refer to the specific individual that the personal adjective is referencing (e.g. Gaius Claudius Pulcher for Claudian).

      <rs type="ethnic" n=" *insert URN here* "> *insert ethnic name from text here* </rs>

* unclear: This tag expresses that something within the text is unclear.

      <unclear> *garbled word here* </unclear>

* num: This tag is used for cardinal numbers (1, 2, 3, etc) and ordinal numbers (1st, 2nd, 3rd, etc). Use the num tag with "type" equal to either "cardinal" or "ordinal", and a "value" attribute giving the numeric value. Feel free to include a group of numbers within a single tag.

      <num type="ordinal" value="7">VII</num>
      <num type="cardinal" value="7">VII</num>

* w: This tag is used to specify that everything inside it is a single word. XML does not consider whitespace, and every tag separates text chunks into new words. Nest all the tags applied to a single word into the w tag.

      <w>admis<unclear>s</unclear>um</w>
