###**A Basic Explanation of XML**###

####_Boxing Rules_####

When you write in XML, you'll notice that all the individual chunks of texts act like boxes; that is, they are all contained within walls. The "walls" are bracketed words that specify what is contained in the box. Here is an example:

     <p>I am a completely random statement</p>

     This example shows a chunk of text contained within the walls of a box, which specify with "p" that it is a 
     paragraph. The first wall introduces the box, and the second wall - note that there is a forward-slash before the "p" 
     this time - closes the box.

Smaller boxes can also be nested within larger boxes, as shown in the example below:

     <body><p>I am another completely random statement</p></body>

     This example shows that a chunk of text is a "p", or paragraph, contained within a "body", or the main body of the 
     text you're scripting.