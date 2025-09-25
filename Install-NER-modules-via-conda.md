`conda create -n ner python=3.10.9 spacy spacy-transformers cupy -c conda-forge`

`conda activate ner`

`conda install --yes --file requirements_ner.txt -c conda-forge`

`Install model for example for source language ENG ( https://spacy.io/usage/models )`


`conda install conda-forge::spacy-model-en_core_web_trf`