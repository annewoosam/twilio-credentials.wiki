## Welcome to the twilio-credentials wiki!
##### This repo will document the process for creating Twilio secure credentials.

##### Note the pattern touch, echo, cat to create and seed files then check them based on the documentation.

##### SAMPLE 1: This sample is based on interpreting the reminders instructions. Terminal entries are indicated by a $ or (env) $. Running Ubuntu 18.04 on a Mac via Vagrant, powered by Chef.

```sh
$ mkdir twilio_sms_reminders
```

```sh
$ cd twilio_sms_reminders
```

```sh
$ python -m venv venv
```

```sh
$ virtualenv env
```

```sh
$ source env/bin/activate
```

```sh
(env) $ pip install flask twilio python-dateutil python-dotenv
```

```sh
(env) $ pip freeze > requirements.txt
or
 sudo pip freeze > requirements.txt 
or
 sudo -H pip freeze > requirements.txt
```

```sh
(env) $ touch reminder_json_helper.py
```

```sh
(env) $ cat reminder_json_helper.py
```

```sh
(env) $ echo "import os
> import json
> 
> 
> def reminder_json_exists():
>     return os.path.isfile('reminder.json')
> 
> 
> def read_reminder_json():
>     if reminder_json_exists():
>         with open('reminder.json') as reminder_json:
>             data = json.load(reminder_json)
>             return data['reminders']
>     else:
>         return {}
> 
> 
> def create_reminder_json(reminder):
>     if not reminder_json_exists():
>         data = {}
>         data['reminders'] = []
>         data['reminders'].append(reminder)
>         write_reminder_json(data)
>     else:
>         update_reminder_json(reminder)
> 
> 
> def update_reminder_json(reminder):
>     with open('reminder.json') as reminder_json:
>         data = json.load(reminder_json)
>         reminders = data['reminders']
>         reminders.append(reminder)
>         write_reminder_json(data)
> 
> 
> def write_reminder_json(data, filename='reminder.json'):
>     with open(filename, 'w') as outfile:
>         json.dump(data, outfile, indent=4)" >> reminder_json_helper.py
```

```sh
(env) $ cat reminder_json_helper.py
```

```sh
(env) $ touch main.py
```

```sh
(env) $ cat main.py
```

```sh
(env) $ echo "import os
> from flask import Flask, request, jsonify, abort
> from reminder_json_helper import read_reminder_json, create_reminder_json, write_reminder_json
> import uuid
> 
> app = Flask(__name__)
> 
> 
> @app.route('/api/reminders', methods=['GET'])
> def get_reminders():
>     reminders = read_reminder_json()
>     return jsonify({'reminders': reminders})
> 
> 
> @app.route('/api/reminders', methods=['POST'])
> def create_reminder():
>     req_data = request.get_json()
> 
>     if not all(item in req_data
>                for item in ("phone_number", "message", "due_date")):
>         abort(400)
> 
>     reminder = {
>         'id': uuid.uuid4().hex,
>         'phone_number': req_data['phone_number'],
>         'message': req_data['message'],
>         'interval': 'monthly',
>         'due_date': req_data['due_date']
>     }
> 
>     create_reminder_json(reminder)
>     return jsonify({'reminder': reminder}), 201
> 
> 
> @app.errorhandler(400)
> def bad_request(error):
>     return jsonify({'error': 'Bad Request'}), 400
> 
> 
> @app.route('/api/reminders/<reminder_id>', methods=['DELETE'])
> def delete_reminder(reminder_id):
>     reminders = read_reminder_json()
>     reminder = [
>         reminder for reminder in reminders if reminder['id'] == reminder_id
>     ]
>     if len(reminder) == 0:
>         abort(404)
>     reminders.remove(reminder[0])
>     data = {}
>     data['reminders'] = reminders
>     write_reminder_json(data)
>     return jsonify({'message': 'Reminder has been removed successfully'})
> 
> 
> @app.errorhandler(404)
> def not_found(error):
>     return jsonify({'error': 'Not Found'}), 404
> 
> 
> if __name__ == '__main__':
>     app.run()" > main.py
```

```sh
(env) $ cat main.py
```

```sh
(env) $ touch .env
```

```sh
(env) $ echo "TWILIO_ACCOUNT_SID=YourAccountSIDHere
> TWILIO_AUTH_TOKEN=YourAuthTokenHere
> TWILIO_SMS_FROM=YourTwilioPhoneNumberHere" > .env
```

```sh
(env) $ cat .env
```

```sh
(env) $ touch send_reminders.py
```

```sh
(env) $ echo "import os
> from reminder_json_helper import read_reminder_json, write_reminder_json
> from dateutil.relativedelta import relativedelta
> from datetime import datetime, date
> from twilio.rest import Client
> from twilio.http.http_client import TwilioHttpClient
> from dotenv import load_dotenv" > send_reminders.py
```

```sh
(env) $ cat send_reminders.py
```

```sh
(env) $ echo "import os
> from reminder_json_helper import read_reminder_json, write_reminder_json
> from dateutil.relativedelta import relativedelta
> from datetime import datetime, date
> from twilio.rest import Client
> from twilio.http.http_client import TwilioHttpClient
> from dotenv import load_dotenv
> 
> load_dotenv()
> 
> proxy_client = TwilioHttpClient(proxy={'http': os.getenv("http_proxy"), 'https': os.getenv("https_proxy")})
> twilio_client = Client(http_client=proxy_client)
> 
> 
> def find_reminders_due():
>     reminders = read_reminder_json()
>     reminders_due = [
>         reminder for reminder in reminders
>         if reminder['due_date'] == str(date.today())
>     ]
>     if len(reminders_due) > 0:
>         send_sms_reminder(reminders_due)
> 
> 
> def send_sms_reminder(reminders):
>     for reminder in reminders:
>         twilio_from = os.getenv("TWILIO_SMS_FROM")
>         to_phone_number = reminder['phone_number']
>         twilio_client.messages.create(
>             body=reminder['message'],
>             from_=f"{twilio_from}",
>             to=f"{to_phone_number}")
>         update_due_date(reminder)
> 
> 
> def update_due_date(reminder):
>     reminders = read_reminder_json()
>     data = {}
>     reminders.remove(reminder)
>     new_due_date = datetime.strptime(
>         reminder['due_date'], '%Y-%m-%d').date() + relativedelta(months=1)
>     reminder['due_date'] = str(new_due_date)
>     reminders.append(reminder)
>     data['reminders'] = reminders
>     write_reminder_json(data)
> 
> 
> if __name__ == '__main__':
>     find_reminders_due()" > send_reminders.py
```

```sh
(env) $ cat send_reminders.py
```

```sh
(env) $ touch .gitignore
```

```sh
(env) $ echo ".env
```

```sh
> venv
> reminder.json
> __pycache__" > .gitignore
```

```sh
(env) $ cat .gitignore

```
(env) $ git init

```sh
(env) $ git add .
```

```sh
(env) $ git commit -m "Initial commit"
```

```sh
(env) $ git remote add origin YourGitHbRepositoryURL
```

```sh
(env) $ git push -u origin master
```

##### SAMPLE 2: This sample is based on interpreting multiple documents to secure the send-sms as the sample instructions are insecure which Twilio notes.
##### It assumes you have signed up for Twilio.

```sh
(env) $ mkdir twilio_send_sms
```

```sh
(env) $ cd twilio_send_sms
```

```sh
(env) $ echo "export TWILIO_ACCOUNT_SID='YourAccountSIDHere" > twilio.env
```

```sh
(env) $ echo "export TWILIO_AUTH_TOKEN='YourAuthTokenHere'" >> twilio.env
```

```sh
(env) $ echo "export TWILIO_SMS_FROM='+1YourTwilioPhoneNumber'" >> twilio.env
```

```sh
(env) $ cat twilio.env
```

```sh
(env) $ source ./twilio.env
```

```sh
(env) $ echo "twilio.env" >> .gitignore
```

##### Make sure
#####      * to obtain/create/update Twilio's sample send_sms.py
#####      * to import os
#####      * to update the hardcoded SID, TOKEN and Phone Number, using the following as an example, noting that the variables are enclosed in single quotes.
##### Example: account_sid = os.environ['TWILIO_ACCOUNT_SID']

```sh
(env) $ git init
```

```sh
(env) $ git add send_sms.py
```

```sh
(env) $ git remote add origin https://github.com/annewoosam/twilio_send_sms.git
```

```sh
(env) $ git push origin master
```

##### At this point your send SMS will send a hardcoded SMS and message to your phone when you edit the phone number to your phone number. See the sample file send_sms.py
 
#### To make the SMS more dynamic, edit the Python file to allow interactive input within the Terminal or create a  basic form with input for the phone number to send to and the message to send. 

#### See the sample file send_sms_interactive.py to send messages from your terminal. To access the dynamic features:

#### You should then be able to send SMS texts from your terminal without needing to know the service provider and SMS gateway of the recipient or use cell service.

```sh
python3 -i send_sms_interactive.py
```
#### At the prompt enter +1 and the phone number you want to send to as 10 digits only. 

#### For example: +1023456789.

#### If you are on a trial account you will get this message:

```sh
Twilio returned the following information:

Unable to create record: The number  is unverified. Trial accounts cannot send messages to unverified numbers; verify  at twilio.com/user/account/phone-numbers/verified, or purchase a Twilio number to send messages to unverified numbers.

More information may be available here:

https://www.twilio.com/docs/errors/21608
```

#### If you log into your Twilio dashboard you'll see verify number on the upper right as a link. Click on the link to add the number, one by one of family and friends, who will need to tell you the verification code they receive from Twilio. Have them add the number to your contact on their phone, noting that the message will say from Twilio trial account. 

```sh
quit() then arrow-up then hit return or CTRL-D and arrow-up then hit return to send another message
```

#### Now even if cell service is out, if wifi works you may be able to reach their cell and message them or get them to start up Google or another messaging platform you can use together. If this works well for you, consider a paid account for unlimited sending.

##### Prior to setting up the web version you will want to set up a login page with a form of verification to prevent unauthorized charges against your account. This will be tackled soon and reported on.
  

