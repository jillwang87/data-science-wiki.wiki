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
nlp = spacy.load("en_core_web_sm")  #Load the small English model, load > en_core_web_md if want to access word vector for machine learning
doc = nlp(text)
```

# Token
## Accessing tokens within doc
```python
for token in doc:
    print (token.text, token.pos_, token.dep_)
```
## Token Attributes
* .text [Verbatim text content.]
* .head [The syntactic parent, or “governor”, of this token.]
* .left_edge [The leftmost token of this token’s syntactic descendants.]
* .right_edge [The rightmost token of this token’s syntactic descendants.]
* .ent_type_ [Named entity type.]
* .ent_iob_ [IOB code of named entity tag. “B” means the token begins an entity, “I” means it is inside an entity, “O” means it is outside an entity, and "" means no entity tag is set.]
* .lemma_ [Base form of the token, with no inflectional suffixes.]
* .morph [Morphological analysis]
* .pos_ [Coarse-grained part-of-speech from the Universal POS tag set.]
* .dep_ [Syntactic dependency relation.]
* .lang_ [Language of the parent document’s vocabulary.]

## Visual
```python
from spacy import displacy
displacy.render(sentence1, style="dep")
```


# Named Entity Recognition
```python
for ent in doc.ents:
    print (ent.text, ent.label_)
```
## Visual
```python
from spacy import displacy
displacy.render(doc, style="ent")
```

# Word Vectors
```python
nlp = spacy.load("en_core_web_md")  # make sure to use large model to access word vectors
```
## Top 10 most similar words
```python
your_word = "dog"

ms = nlp.vocab.vectors.most_similar(
    np.asarray([nlp.vocab.vectors[nlp.vocab.strings[your_word]]]), n=10)
words = [nlp.vocab.strings[w] for w in ms[0][0]]
distances = ms[2]
print(words)
```

## Doc Similarity
```python
doc1 = nlp("I like salty fries and hamburgers.")
doc2 = nlp("Fast food tastes very good.")
print(doc1, "<->", doc2, doc1.similarity(doc2))
```

## Similarity of two tokens (words)
```python
french_fries = doc1[2:4]
burgers = doc1[5]
print(french_fries, "<->", burgers, french_fries.similarity(burgers))
```

# Pipelines
## Attribute Rulers
* Dependency Parser
* EntityLinker
* EntityRecognizer
* EntityRuler
* Lemmatizer
* Morpholog
* SentenceRecognizer
* Sentencizer
* SpanCategorizer
* Tagger
* TextCategorizer
* Tok2Vec
* Tokenizer
* TrainablePipe
* Transformer

## Create a custom pipelines
```python
nlp = spacy.blank("en") # create a blank model
nlp.add_pipe("sentencizer") # add a pipe
nlp2.analyze_pipes() # analyze pipeline
```

Source: Mattingly, William. Introduction to spaCy 3, 2021 (1st ed.). spacy.pythonhumanities.com.


# Useful Tutorial Links
https://www.dataquest.io/blog/tutorial-text-classification-in-python-using-spacy/
