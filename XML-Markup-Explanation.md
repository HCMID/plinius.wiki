### **A Basic Explanation of XML**

#### _Boxing Rules_

When you write in XML, you'll notice that all the individual chunks of texts act like boxes; that is, they are all contained within walls. The "walls" are bracketed words that specify what is contained in the box. Here is an example:

     <p>I am a completely random statement</p>

     This example shows a chunk of text contained within the walls of a box, which specify with "p" that it is a 
     paragraph. The first wall introduces the box, and the second wall - note that there is a forward-slash before the "p" 
     this time - closes the box.

Smaller boxes can also be nested within larger boxes, as shown in the example below:

     <body><p>I am another completely random statement</p></body>

     This example shows that a chunk of text is a "p", or paragraph, contained within a "body", or the main body of the 
     text you're scripting.

Each XML document for Manuscripts, Inscriptions, and Documents Club has a particular sequence of boxes. See the example below for an explanation, between asterisks, of the functions of each box. If you would like, you can also copy a previously finished XML document and then change the contents to suit your current work. 

     <?xml version="1.0" encoding="UTF-8"?>
       <TEI xmlns="http://www.tei-c.org/ns/1.0">
         <teiHeader>
           <fileDesc>
             <titleStmt>
               <title>*Insert the manuscript's title here, such as "Natural History"*</title>
                 <author>*Insert the author's name here, such as "Pliny the Elder"*</author>
                   <editor>*Insert an MID editor's name here, such as "John Smith". There can be multiple "editor" boxes, 
                   one for each editor.</editor>
             </titleStmt>
           <publicationStmt>
             <p>*Who published the document? We usually write "Digitally published through HC MID".*</p>
           </publicationStmt>
           <sourceDesc>
             <p>*What source did you look at when transcribing into the XML? One example could be "Edited directly from 
             manuscript photography of Pliny the Elder's Bamberg Manuscript".*</p>
           </sourceDesc>
         </fileDesc>
       </teiHeader>
         <text>
           <body>
             <div n="36" > *This means that we're working on the manuscript's 36th book.*
               <div n="114r"> *This means that we're working on folio 114 recto of the text. Versos are labeled "v" 
               instead of "r".*
                 <p> *This section is where you transcribe and mark up the actual text!*
                 </p>
               </div>
             </div>
           </body>
         </text>
       </TEI>
