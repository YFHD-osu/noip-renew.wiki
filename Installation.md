# Environment Setup
To execute this project, you will need to install: 
- Python 3.10+ (Tested on python 3.10.2)
- Install modules in ``requirements.txt`` by using ``pip install -U -r requirements.txt``
- You can set username and password in environment variable if you don't want to type them in command prompt.

| Environment Variable | Description |
| :----                | :----       |
| USERNAME             | No-IP account username |
| PASSWORD             | No-IP account password |
| TOKEN                | Your Gmail API ``token.json`` content |

# Gmail API Setup
1. Please follow [Environment Setup](https://developers.google.com/gmail/api/quickstart/js?hl=zh-tw#set_up_your_environment) 
section to [Create API key](https://developers.google.com/gmail/api/quickstart/js?hl=zh-tw#create_an_api_key) section to create
a project and get ``credentials.json`` from your Google cloud platform.
2. Clone this repo to your computer. (``git clone https://github.com/YFHD-osu/noip-renew.git``)
3. Put ``credentials.json`` into the same directory as this repo
4. Run ``py mail.py`` in your command prompt and follow webpage instruction to login to your 2FA mail account.

If everythings going well, ``token.json`` will be generated in the folder.

# Run the script
To renew your hosts, you can run:
```shell
py noip-renew.py -u "USERNAME" -p "PASSWORD" -t "PathToTokenJson"
```
Or if you stored those secrets in your environment variables, run:
```shell
py noip-renew.py -e
```