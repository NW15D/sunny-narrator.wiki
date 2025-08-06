
Run it , full mode :

`git clone https://github.com/neowisard/sunny_narrator`

`cd sunny_narrator`

`pip install -r requirements_ner.txt`

**MANUALLY EDIT AND COPY env_sample to .env**
(insert your params into source and target lang, file , country, api base and api key)

#first run ,vocabulary created

`python app.py`

**MANUALLY EDIT /books/bookname.dic**

#second run , translating

`python app.py`