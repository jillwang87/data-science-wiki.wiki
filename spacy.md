# Spacy Containers
* Doc
* DocBin
* Example
* Language
* Lexeme
* Span
* SpanGroup 
* Token

# Sentence Boundary Detection (SBD)
```python
for sent in doc.sents:
    print(sent)
sent1 = list(doc.sents)[0] # sents attribute is a generator
```

# Doc

```python
import spacy
nlp = spacy.load("en_core_web_sm")  #Load the small English model
doc = nlp(text)
```

# Token
**Accessing tokens within doc**
```python
for token in doc:
    print(token)
```
**Token Attributes**
* .text -> Verbatim text content. 
* .head -> 
* .left_edge
* .right_edge
* .ent_type_
* .iob_
* .lemma_
* .morph
* .pos_
* .dep_
* .lang_





Source: Mattingly, William. Introduction to spaCy 3, 2021 (1st ed.). spacy.pythonhumanities.com.

