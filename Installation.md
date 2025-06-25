# Environment Setup
To execute this project, you will need to install: 
- Python 3.10+ (Tested on python 3.10.9)
- Install modules in ``requirements.txt`` by using ``pip install -U -r requirements.txt``
- Set the username and password in environment variable follow the table below

| Environment Variable | Description |
| :----                | :----       |
| USERNAME             | No-IP account username |
| PASSWORD             | No-IP account password |
| TOKEN                | Your Gmail API ``token.json`` content |

# Gmail API Setup
1. Please follow [Environment Setup](https://developers.google.com/gmail/api/quickstart/js?hl=zh-tw#set_up_your_environment) 
section to [Create API key](https://developers.google.com/gmail/api/quickstart/js?hl=zh-tw#create_an_api_key) section to create
a project and get credential json file from your Google cloud platform.
2. Clone this repo to your computer. (``git clone https://github.com/YFHD-osu/noip-renew.git``)
3. Rename credential json file to ``credentials.json`` and put it into the root directory of the repo. 
4. Run ``py mail.py credentials.json`` in your command prompt and follow webpage instruction to authorize Gmail access.

If everythings goes well, ``token.json`` will be generated in the folder.

# Run the script
To renew your hosts, you can run:
```shell
py noip-renew.py <PARAMETER>
```
| Parameter | Description |
| :----     | :----       |
| --https_proxy <HOST> | Set proxy host for the browser |
| --verbose            | Enable verbose logging for more detail |
| --headless           | Needed if there is not GUI support in your environment | 