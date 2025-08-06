
Run it , full mode :

`git clone https://github.com/neowisard/sunny_narrator`

`cd sunny_narrator`

`pip install -r requirements_ner.txt`

**MANUALLY EDIT AND COPY env_sample to .env**
1. insert your params into source and target lang, file , country, api base and api key
2. If source_lang not english , change [NERMODEL](https://spacy.io/usage/models) to yours , or disable NER (NER=False)

#first run ,vocabulary created

`python app.py`

**MANUALLY EDIT /books/bookname.dic**

#second run , translating

`python app.py`