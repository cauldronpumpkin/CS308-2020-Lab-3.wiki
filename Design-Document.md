## Design Document
This document gives details regarding design of the application

## Environment
The implementation is done in Python3 with additional packages used ie. gensim, matplotlib and tkinter.

## Design
Remove punctuation: Using gensim all the special characters are removed from the text to extract only the words.

List of sentences: Used to extract the sentences from the text. Text is split at '.' and the sentences are added to a list with any trailing spaces removed and empty entries are skipped.

Split and store: Returns a dictionary of the words and their frequencies. With checks to skip numbers

Process the File: Processes the main file using the dictionary obtained to plot a bar graph of the top 100 and the bottom 100 occurring words in the file.

Get maximum occurring word: Using the dictionary obtained. The word with the highest frequency is extracted. (Only one word is extracted, not a list)

Get minimum occurring word: Using the dictionary obtained. The word with the lowest frequency is extracted. (Only one word is extracted, not a list)

Get keyword set: Create a set of the words specified in the keyword text file. 

Get keyworded sentences: Using the list of sentences and the set of keywords, implementation is done by traversing through every word in a sentence and if the word is present in the set, it is appended to a list which is later returned.
