I've copied the tutorial created from @hall9000v2 in the issue [#15](https://github.com/ndg63276/alexa-youtube/issues/15#issuecomment-447684487) of @ndg63276 alexa-youtube repository, just do to keep it in a more acessible place. I've edited a bit just to clarify some information about the "skill ID" to lock down the lambda function to your skill, since it wasn't very clear for me what "lock down" meant in the original text. 

so, enjoy the tutorial!

_______________

Assuming you already followed @ndg63276 instructions on setting up your Skill which is using his Endpoint and you've gotten that to work. That should be straight forward.

If you would like to use your own endpoint (this is the advanced setup in the instructions), here are some steps that might help you. Figured @ndg63276 has spent quite a bit of time giving us the skill I thought I might help with a short tutorial on the advanced section. I was able to successfully get it working.

First, log into the AWS Console and go into Lambda and Create a Function

[![image](https://user-images.githubusercontent.com/7674619/50059800-565d4a80-0140-11e9-9a56-35559f1a7be3.png)](https://user-images.githubusercontent.com/7674619/50059800-565d4a80-0140-11e9-9a56-35559f1a7be3.png)

Select the Blueprints and select alexa-skills-color-expert-python (you can search for "alexa" to find it. Then hit Configure

Fill out the information. Give you Function a name. Probably something like "YouTube".
Then select a new customer role. Give it a name like "basic_lambda_execution" and select the Lambda@Edge Permissions. Down below select "Disable" on the SkillID Verification. NOTE: You can change this later if you want to lock this down. But for now, just leave it as disabled. The rest leave alone. Then "Create" your function.
[![](https://user-images.githubusercontent.com/7674619/50059847-fa46f600-0140-11e9-96f5-87aba1178e3a.png)](https://user-images.githubusercontent.com/7674619/50059847-fa46f600-0140-11e9-96f5-87aba1178e3a.png)
Down below select "Disable" on the SkillID Verification. NOTE: You can change this later if you want to make sure only your skill will be able to run your lambda - the skill ID can be found in the [Endpoint] section of your alexa skill, in [Your Skill ID]. 
But for now, just leave it as disabled. The rest leave alone. Then "Create" your function.
[![](https://user-images.githubusercontent.com/7674619/50059859-2ebab200-0141-11e9-9ecb-52524a367365.png)](https://user-images.githubusercontent.com/7674619/50059859-2ebab200-0141-11e9-9ecb-52524a367365.png)

Now you've got your basic Lambda Function setup. Will look like this.
[![](https://user-images.githubusercontent.com/7674619/50059877-6aee1280-0141-11e9-915a-5f49c97f38d8.png)](https://user-images.githubusercontent.com/7674619/50059877-6aee1280-0141-11e9-915a-5f49c97f38d8.png)

Now lets get the Function updated with @ndg63276 goods. Go and upload the zipfile which you can download from this repo here : https://github.com/hradec/alexa-youtube
[![](https://user-images.githubusercontent.com/7674619/50059899-b0124480-0141-11e9-9bcc-53060f92da90.png)](https://user-images.githubusercontent.com/7674619/50059899-b0124480-0141-11e9-9bcc-53060f92da90.png)
Download that zipfile locally. After you have it, let's upload that into your Lambda Function.
[![](https://user-images.githubusercontent.com/7674619/50059890-8ce79500-0141-11e9-8f1c-f0ef8a1f9120.png)](https://user-images.githubusercontent.com/7674619/50059890-8ce79500-0141-11e9-8f1c-f0ef8a1f9120.png)

You need to add 1 environment variable. It should be called "DEVELOPER_KEY" and value should be your Google YouTube API Key.
[![](https://user-images.githubusercontent.com/7674619/50059925-14cd9f00-0142-11e9-87a9-d905fdf83f75.png)](https://user-images.githubusercontent.com/7674619/50059925-14cd9f00-0142-11e9-87a9-d905fdf83f75.png)

Also, make sure you update your Memory utilization to 512MB with a timeout of 10 seconds.
[![](https://user-images.githubusercontent.com/7674619/50104081-003ee480-01de-11e9-94a8-efaf86debc88.png)](https://user-images.githubusercontent.com/7674619/50104081-003ee480-01de-11e9-94a8-efaf86debc88.png)

Hit SAVE to update your Function.

Now up at the Top of the screen you will notice your ARN #. Copy that.
[![](https://user-images.githubusercontent.com/7674619/50059945-66762980-0142-11e9-8903-01438d0c745a.png)](https://user-images.githubusercontent.com/7674619/50059945-66762980-0142-11e9-8903-01438d0c745a.png)

Log into your Developer Console and go into your Alexa Skill and update the Endpoint using YOUR arn #.
[![](https://user-images.githubusercontent.com/7674619/50059974-9e7d6c80-0142-11e9-9a9f-415dd1ac07a2.png)](https://user-images.githubusercontent.com/7674619/50059974-9e7d6c80-0142-11e9-9a9f-415dd1ac07a2.png)

That should do it.

Now just give a quick test. In the Developer console, navigate to "Test" and try it out. Make sure you have the "Developer" mode enable. And test it out.
[![](https://user-images.githubusercontent.com/7674619/50062157-67b35080-015a-11e9-952c-7335f626a59d.png)](https://user-images.githubusercontent.com/7674619/50062157-67b35080-015a-11e9-952c-7335f626a59d.png)

NOTE: The Emulator will NOT be able to actually play the audio in your browser. That is expected. But if you get a response back from your test, then it will be good on your Alexa enabled device.

[![](https://user-images.githubusercontent.com/7674619/50062125-20c55b00-015a-11e9-9ee0-bc1845506610.png)](https://user-images.githubusercontent.com/7674619/50062125-20c55b00-015a-11e9-9ee0-bc1845506610.png)