alpTrader

Very similar to [Signal Trader for TDA](https://github.com/scarplus/signals/wiki/Signal-Trader-for-TDA), alpTrader can be used to place trades in a paper trading account on the Alpaca (https://app.alpaca.markets/ ) platform. An alpaca paper trade or regular trade account will be needed. Then create API KEY and SECRET KEY from the api page (https://alpaca.markets/docs/trading/getting_started/ ). API and SECRET KEY needs to be added in the file named alpsecrets.ini while doing the configuration. It will use an input file that will be a list of trades to be placed and a config file to cross reference the input file. 
Input file can be the signals file (as per https://github.com/scarplus/signals ) or any other similar formatted file. It can be a local file or a google drive file. It needs to be specified in the config.ini file included in the software download zip file. SIGNALFILETYPE can be set to local or googledrive and SIGNALFILEGID will be used to get googledrive file url-id and SIGNALFILEPATH will be used in case a local file is needed instead of google drive.

All other parameters are self explanatory. While alpTrader is run for the first time,depending on system firewall/antivirus a pop up may display asking for permission for outbound traffic to alpaca-api url which is required, please review and take appropriate action. Suggested action would be allow always as it is needed to establish connection with alpaca servers for placing trades. Additional outbound traffic may be to google drive servers for downloading signals file if google drive option is used.


Installation Instructions:
Windows:
* Download/unzip in C drive. Link of latest version will be at bottom of this page. Current version is v3
* Create a shortcut in the unzipped- alpTrader folder. This shortcut must point to C:\alpTrader\alpTrade\alpTrade.exe
* Review config.ini file and update accordingly. Brief descriptions are placed in commented lines for most of the parameters in the config.ini file.
* Update alpsecrets.ini with your API and SECRET Key.
* Open a command prompt window and drag the shortcut in it to run. Hit enter to launch the command.
* Once you have tested, you can put this shortcut (path to shortcut) in a text file, and rename the text file anything, eg "alpTrader_scheduler.cmd" with extension .cmd ( it should be not .txt). this new file must reside in same folder where config.ini file is. This file can now be used in windows schedulers. (we cannot directly add the shortcut in windows scheduler, that is why we created this extra .cmd file which can be used in scheudler.)


MacOS:
* Download 

https://drive.google.com/file/d/1UniUQwG8nPDdhoSCHJ-8YqL-WYWiFMFN/view?usp=drive_linkg [version v5, date 8/15/23]

https://drive.google.com/file/d/18ilptw5NFbYzudFNzx9SjqRpLRZTOXPH/view?usp=share_link [This is version 2 has extra parameter added in secrets file, PAPER_TRADE=True or False ]
* Unzip the file. Main folder is the one where stokinverse.txt, config.ini and aplsecrets.ini files.
* alpTrade is main folder and has main executable by same name underneath it.below is the command need to run 
alpTrade/alpTrade
* macOS can throw some alert saying software not verified, you can disable it by running the below command and entering your password
sudo spctl --master-disable
* after running above command and setting up config.ini, retry the below command. you must be in folder that can see alpTrade directory and under it many files and one of which will be executable alpTrade.
alpTrade/alpTrade
* Review and update config.ini file and alpsecrets.ini
* Run the shortcut or directly alpTrade/alpTrade.. ( run must be from main folder that has config.ini file)
* To run it using a schedule. You can create a script file in the main folder. 1st line should be cd to the main folder, 2nd line would be the command here it will be alpTrade/alpTrade

[version3](https://drive.google.com/file/d/11AkcztQZceHPZ-et6kyy2MB2ZE_AEfqP/view?usp=sharing)

[windows version v7](https://drive.google.com/file/d/1nH8e3U_C3VELiTdbT9DW2QE3vmD1U8IF/view?usp=sharing) 10/01/2023 : This version, fixes some bugs, adds feature to substitute tickers based on a text file for wash sale and other requirements like use available tickers in country where certain symf tickers are not available, also extended_logging flag will allow to reduce unnecessary logging. Changes requires actual executables updated and few new params added at bottom of config file.

[windows version v9](https://drive.google.com/file/d/1xXAFi0S5jLeyW8mKlNAtJ_pZLOnwLexK/view?usp=sharing)  11/1/2023 : This version is same as above v7 but with a hotfix on yahoo api call.

[windows version v10](https://drive.google.com/file/d/1W4h_59AmyTAE34F1AJp4s940vS4pIr5W/view?usp=sharing)  1/12/2024 : This version is same as above v9, but with a hotfix on google drive file/signals download method changed.
