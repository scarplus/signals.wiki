

command on a python terminal, it may require to install tda-api and 
download tda-generate-token.py from https://github.com/alexgolec/tda-api/blob/master/bin/tda-generate-token.py [Thanks Alex]

`pip install tda-api`

`python tda-generate-token.py --token_file token_file.txt --api_key ABCDEFGHIJKL --redirect_uri https://localhost`

where ABCDEFGHIJKL is the actual api key called as Consumer Key in keys tab of developer page. you can get it from your https://developer.tdameritrade.com/user/me/apps page, keys tab, 
while running above command in python, it will open a web browser and ask to login to ameritrade ( trading account) , and at the last page select allow for trading related questions.