# Description
This ICP included two tasks - triplet extraction and a series of five lexical relations.  I provided my own text to use in testing, and the code's usefulness is somewhat limited to these examples.

# Objective
My first objective was to perform manual triplet extraction for a few test sentences.  Each triplet should contain the subject, relation, and object of the provided sentence.  Secondly, I needed to write Python code that would return the hyponyms, hypernyms, meronyms, holonyms, and entailments of any provided word.

# Design/Implementation
For the triplet extraction, I used the spacy package and the dep_ attribute it provides for tokens.  After examining the dep_ values for my input sentences, I decided to focus in on a few tags that would identify the triplets in simple cases.  For the relation, I found all tokens labeled "ROOT" or "prt" and returned them together.  I also saved the location of this ROOT token for later.  For the subject, I found the first token with a dep_ tag including "nsubj" - "compound" tokens were also included if they occurred _prior to_ the relation.  For the object, I found the first token with a dep_ tag of "dobj", "pobj", or "attr" - here, "compound" tokens were included if they occurred _after_ the relation.  This is a very naive implementation, but it works well on the simple sentences I provided.

For the lexical relations, I used nltk.wordnet.synsets and tried various input words to find useful examples.  My initial word was "chip".  Using bit.n.02, "a small fragment of something broken off from the whole", I found hyponyms of "matchwood", "scale", "scurf", and "splinter", and a hypernym of "fragment".  Using chip.n.07, referring to a computer chip, I found one meronym (integrated_circuit) and one holonym (computer).  Finally, I used buy.v.01 to find the entailments choose.v.01 and pay.v.01.

# Screenshots
* Task 1a: https://github.com/zbutton314/CS-5560/blob/main/Lab3/screenshots/lab3_task1a.png
* Task 1b: https://github.com/zbutton314/CS-5560/blob/main/Lab3/screenshots/lab3_task1b.png
* Task 1c: https://github.com/zbutton314/CS-5560/blob/main/Lab3/screenshots/lab3_task1c.png
* Task 2a: https://github.com/zbutton314/CS-5560/blob/main/Lab3/screenshots/lab3_task2a.png
* Task 2b: https://github.com/zbutton314/CS-5560/blob/main/Lab3/screenshots/lab3_task2b.png
* Task 2c: https://github.com/zbutton314/CS-5560/blob/main/Lab3/screenshots/lab3_task2c.png

# Video
N/A

# Conclusion
### What have you learned?
Both tasks were instructional for me this week.  While I didn't begin to scratch the surface for triplet extraction, this exercise forced me to think through the mechanics at a basic level.  The spacy package certainly came in handy.  The code for the lexical relations was much more accessible, but this allowed me to experiment with different words and traverse the WordNet database in different ways (the nesting of hyponyms/hypernyms and the part-whole relationships with meronyms/holonyms).  This gave me a better understanding of how these concepts tie together, as well as some remaining limitations (ex. missing hypernyms that I expected to see).

### What challenges did you face?
The primary challenge with ICP-3 was in developing a simple algorithm for triplet extraction.  A large part of this was due to the lack of documentation for spacy's dependency parser tags (lots of tags and no definitions).  Even so, a few rounds of trial-and-error allowed me to create some basic rules for identifying subjects, relations, and objects in my provided sentences.  However, I wouldn't expect this function to be useful for any sentence more complex than these.