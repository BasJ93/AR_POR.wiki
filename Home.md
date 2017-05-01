Welcome to the AR_POR wiki!

Writing with the ABB IRB120

The writing 

The alfabet

To be able to write all words with the ABB IRB120 all of the letters had to be programmed in the code.
For every letter there is an xOffset, yOffset and a safeOffset. The xOffset is for the space between the bottom of the letter and the horizontal axis of the robot. The same goes for the yOffset but this is the space between the the left part of the letter and the vertical axis of the robot. The safeOffset is the space the pencil has to be lifted when it has to chance location and doesn't want to write on the paper. The parameter step is used to make the letter bigger or smaller, the max dimensions of a letter are (10xstep) x (10xstep). The parameters yOffset is also used to write all the letters next to each other. After every letter the yOffset will be lowered with 10xstep and a litle space so the next letter can be written next to the letter. At the beginning, when the word has been given, the program will check how many letters are in the word and will than set a proper yOffset for the first letter to make sure the text is centered in relation to the base of the robot. 



