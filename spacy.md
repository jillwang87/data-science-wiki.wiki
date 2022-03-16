# **Spacy Containers**
* Doc
* DocBin
* Example
* Language
* Lexeme
* Span
* SpanGroup 
* Token

# **Doc**

```python
import spacy
nlp = spacy.load("en_core_web_sm")  #Load the small English model
doc = nlp(text)
```

# **Token**
**Accessing tokens within doc**
```python
for token in doc:
    print(token)
```




Source: Mattingly, William. Introduction to spaCy 3, 2021 (1st ed.). spacy.pythonhumanities.com.

