# Description
ICP-8 was additional practice with generating triples (in Python) and ontologies (in Protege).

# Objective
The objective here was to extract triples (subject, predicate, object) from three pieces of text and translate those triples into ontologies using Protege. I then visualized each ontology with VOWL to see the relationships described in each text segment.

# Design/Implementation
My three text examples were related to a new NASA rocket, rising mortgage rates, and Intel's investment in Europe.  The triplet extraction was very simple to implement using CoreNLP, although it wasn't entirely accurate.  When I created simple ontologies in Protege, I decided to make two adjustments:
1. Omit any triplet that was clearly nonsensical.
* Ex. (Bankrate, according, national survey of large lenders)
2. Simplify cases where a compound subject/object resulted in many triplets.
* Ex. Variations of "two shiny new semiconductor fabrication units in Magdeburg" resulting in 8 different triplets with (investment, earmarked for, ...).

# Screenshots
- VOWL
  - NASA: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_VOWL_NASA.png
  - Rates: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_VOWL_Rates.png
  - Intel: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_VOWL_Intel.png
- Code
  - Setup: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_Code_Setup.png
  - Triplet Extraction: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_Code_TripletExtraction.png
  - NASA Example: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_Example_NASA.png
  - Rates Example: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_Example_Rates.png
  - Intel Example: https://github.com/zbutton314/CS-5560/blob/main/Lab8/Screenshots/Lab8_Example_Intel.png

# Video
N/A

# Conclusion
### What have you learned?
This exercise was more of a review, as I re-used concepts from ICP-3 and ICP-7 to complete the tasks at hand.

### What challenges did you face?
Without restrictions on methods, I was able to use CoreNLP to very easily extract triplets from the text (albeit still somewhat inaccurately).  The ontology creation was simply a translation of the CoreNLP output into Protege.  (No real challenges.)