Assuming you already followed @ndg63276 instructions on setting up your Skill which is using his Endpoint and you've gotten that to work. That should be straight forward.

If you would like to use your own endpoint (this is the advanced setup in the instructions), here are some steps that might help you. Figured @ndg63276 has spent quite a bit of time giving us the skill I thought I might help with a short tutorial on the advanced section. I was able to successfully get it working.

First, log into the AWS Console and go into Lambda and Create a Function

image

Select the Blueprints and select alexa-skills-color-expert-python (you can search for "alexa" to find it. Then hit Configure

Fill out the information. Give you Function a name. Probably something like "YouTube".
Then select a new customer role. Give it a name like "basic_lambda_execution" and select the Lambda@Edge Permissions. Down below select "Disable" on the SkillID Verification. NOTE: You can change this later if you want to lock this down. But for now, just leave it as disabled. The rest leave alone. Then "Create" your function.
image
image

Now you've got your basic Lambda Function setup. Will look like this.
image

Now lets get the Function updated with @ndg63276 goods. Go and upload the zipfile which you can download from his repo here : https://github.com/ndg63276/alexa-youtube
image Download that zipfile locally. After you have it, let's upload that into your Lambda Function.
image

You need to add 1 environment variable. It should be called "DEVELOPER_KEY" and value should be your Google YouTube API Key.
image

Also, make sure you update your Memory utilization to 512MB with a timeout of 10 seconds.
image

Hit SAVE to update your Function.

Now up at the Top of the screen you will notice your ARN #. Copy that.
image

Log into your Developer Console and go into your Alexa Skill and update the Endpoint using YOUR arn #.
image

That should do it.

Now just give a quick test. In the Developer console, navigate to "Test" and try it out. Make sure you have the "Developer" mode enable. And test it out.
image

NOTE: The Emulator will NOT be able to actually play the audio in your browser. That is expected. But if you get a response back from your test, then it will be good on your Alexa enabled device.

image