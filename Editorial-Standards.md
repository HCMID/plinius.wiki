### Punctuation

* A middot (a *punctus*) in the manuscript, which looks like a period at the middle of a line (pictured below) instead of at the bottom, must be recorded in the XML as ":".
  * <img src="http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/bamberg/sbb104imgs/v1/sbb00000104_00223.tif&RGN=0.5100,0.5056,0.1260,0.03181&wID=5000&CVT=JPEG" width="250">

* A lowstop (also called a *punctus*) in the manuscript looks like a standard period or a comma and must always be recorded as a period.
  * <img src="http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/bamberg/sbb104imgs/v1/sbb00000104_00221.tif&RGN=0.6070,0.6285,0.1240,0.03095&wID=5000&CVT=JPEG" width="250">

* A *punctus versus*, which looks like a period with a "7" on top, indicates a full stop. Record in the XML as `.^` That is, a period (`.`) followed by a carrot (`^`). 
  * <img src="http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/bamberg/sbb104imgs/v1/sbb00000104_00221.tif&RGN=0.2660,0.2777,0.08900,0.03009&wID=5000&CVT=JPEG" width="250">


* A colon in the manuscript must be recorded as ";".
  * <img src="http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/bamberg/sbb104imgs/v1/sbb00000104_00223.tif&RGN=0.5610,0.6844,0.06000,0.03267&wID=5000&CVT=JPEG" width="250">


* A *punctus interrogativus* (looks like a lightning bolt, pictured below) should be marked with `?`
  * <img src="http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/bamberg/sbb104imgs/v1/sbb00000104_00220.tif&RGN=0.7110,0.5709,0.1150,0.03095&wID=5000&CVT=JPEG" width ="250">

### Letter Forms

* We are using this alphabet: Aa Bb Cc Dd Ee Ff Gg Hh Ii Ll Mm Nn Oo Pp Qq Rr Ss Tt Vu (X)x (Y)y (Z)z

* A symbol that appears to be "&" (ampersand) is not an abbreviation. It is a variant letter form of "et", whether it is present as one word or included within an individual word. Record it in the XML as "et".

* An "e" with a small line trailing beneath it is called a litguture used to indicate the dipthong "ae." Record it in the XML as "ae".

* A letter that looks somewhat like a "y" with a dot above it is an Ancient Greek upsilon. Record it in the XML as a "y".

### Abbreviations

* The word "quib:" is the same as "quibus". Record it in the XML as "quibus" because the abbreviation is consistent. 
  * Any other words that end in "b" and have a following middot must likewise be recorded in the XML with the ending 
  "bus".

* The word "atq:" is the same as "atque". Record it in the XML as "atque" because the abbreviation is consistent. 
  * Any other words that end in "q" and have a following middot must likewise be recorded in the XML with the ending 
  "que".

* A symbol that looks like a macron on the end of or within a word typically adds the letter "m". Record it in the XML as 
"m" following the letter which supports the macron.
  * A macron over a letter can sometimes be used to indicate an initial for a Roman's praenomen. For example, a macron over "m" may mean that "m" is actually an abbreviation for "Marcus." 

### Numbers

* We are using these numerals: M(1000), D(500>, C(100), L(50), X(10), V(5), I(1), s(1/2)

* All Roman numbers must be recorded in the XML, capitalized, and written in "num" notation. The "s" number should be lowercase.


