Welcome to the noip-renew wiki!

# What does this project do ?
No-IP provides up to 3 free DDNS services, but free tier hosts need to be renew every month. \
This project can refresh those hosts with python and selenium every month automatically. And it's is no GUI required!

# How it works ?
1. Use selenium browser to log into No-IP dashboard.
2. Get 2FA verfication code by Gmail API and enter it to login.
3. Navigate to hosts page to fetch all hosts and press every confirm buttons.