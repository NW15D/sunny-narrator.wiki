it makes automatically vocabulary for book. Editing the dictionary file is the most important part of the translation work.
 
1. Make NER via spaCy lib and search for proper names in the text
2. identifies the most used words in the text
3. Combines lists
4. inserts words dynamically by complete match when translating a chunk

4.1 can also use cosine search instead of word matching and substitute words for transmission more accurately, but this requires a GPU at the script execution site. it function in src/ner.py
