You will need 
Nvidia GPU (up to 4Gb ), installed [CUDA](https://developer.nvidia.com/cuda-downloads), can check it "nvcc -V"

Run it with CUDA, full mode :

`git clone https://github.com/NW15D/sunny-narrator`

`cd sunny-narrator`

`pip install -r requirements.txt`

`pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_lg-3.8.0/en_core_web_lg-3.8.0-py3-none-any.whl`

install cupy vesion as CUDA https://cupy.dev/#:~:text=The%20easiest%20way%20to%20install,Forge%20or%20from%20source%20code.


**MANUALLY EDIT AND COPY env_sample to .env**
1. insert your params into source and target lang, file , country, api base and api key
2. If source_lang not english , change [NERMODEL](https://spacy.io/usage/models) to yours and download it , or disable NER (NER=False)

#first run ,vocabulary created (dic file)

`python app.py`

**MANUALLY EDIT /books/bookname.dic**

#second run , translating 

`python app.py`