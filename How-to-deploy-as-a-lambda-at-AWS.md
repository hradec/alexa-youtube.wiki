I've copied the tutorial created by @hall9000v2 in the issue [#15](https://github.com/ndg63276/alexa-youtube/issues/15#issuecomment-447684487) of @ndg63276 alexa-youtube repository, just do to keep it in a more acessible place and also to add some notes and tips from my experience doing it. I've edited a bit just to clarify some information about the "skill ID" to lock down the lambda function to your skill, since it wasn't very clear for me what "lock down" meant in the original text.

Also, if you're installing the @hradec fork, the google developer key is only needed to search for playlists, channels and more specific search types. Normal video search is now done by `youtube_search` python module, which doesn't require a google developer key, and doesn't have the query quota limit enforced by google when using the developer key. (the reason I I've ran out of the daily max queries (10000) when I was testing my changes for about a couple of hours... which seemed very odd, since I didn't made 10k tests to run out of queries.)

Last, if you your alexa skill tells you that it didn't receive a proper response, you can debug the execution of the lambda_function.py script by using the logs in cloudwatch, as showed in this tutorial [here](https://github.com/hradec/alexa-youtube/wiki/If-alexa-skill-complains-it-didn't-receive-a-proper-response,-how-to-debug-it%3F).

so, enjoy the tutorial!

_______________
# @hall9000v2 Tutorial on how to deploy alexa-youtube as lambda at AWS (with some notes from @hradec)

Assuming you already followed @ndg63276 instructions on setting up your Skill which is using his Endpoint and you've gotten that to work. That should be straight forward.

If you would like to use your own endpoint (this is the advanced setup in the instructions), here are some steps that might help you. Figured @ndg63276 has spent quite a bit of time giving us the skill I thought I might help with a short tutorial on the advanced section. I was able to successfully get it working.

First, log into the AWS Console and go into Lambda and Create a Function
[ [[wiki/1.png|wiki/1.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/1.png)

Select the Blueprints and select alexa-skills-color-expert-python (you can search for "alexa" to find it. Then hit Configure

Fill out the information. Give you Function a name. Probably something like "YouTube".
Then select a new customer role. Give it a name like "basic_lambda_execution" and select the Lambda@Edge Permissions. Down below select "Disable" on the SkillID Verification. NOTE: You can change this later if you want to lock this down. But for now, just leave it as disabled. The rest leave alone. Then "Create" your function.
[ [[wiki/2.png|wiki/2.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/2.png)

Down below select "Disable" on the SkillID Verification. Then "Create" your function. 
[ [[wiki/3.png|wiki/3.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/3.png)
> Alternatively, you can lock your lambda to your skill, by copying the skill id from your skill in here. More detailed explanation can be found [here](https://github.com/hradec/alexa-youtube/wiki/How-to-add-your-skill-ID-to-your-lambda-alexa-youtube,-so-only-your-skill-will-be-able-to-call-your-lambda!)

Now you've got your basic Lambda Function setup. Will look like this.
[ [[wiki/4.png|wiki/4.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/4.png)

Now lets get the Function updated with @ndg63276 goods. Go and upload the zipfile which you can download from this repo here : https://github.com/hradec/alexa-youtube
[ [[wiki/5.png|wiki/5.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/5.png)

Download that zipfile locally. After you have it, let's upload that into your Lambda Function.
[ [[wiki/6.png|wiki/6.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/6.png)

> **(@hradec: If installing the @hradec fork, you don't need this for standard videos search anymore... just for search of playlists, channel, etc)**<br>
>You need to add 1 environment variable. It should be called "DEVELOPER_KEY" and value should be your Google YouTube API Key.
[ [[wiki/7.png|wiki/7.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/7.png)

Also, make sure you update your Memory utilization to 512MB with a timeout of 10 seconds.
[ [[wiki/8.png|wiki/8.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/8.png)
>(@hradec: I had to increase the timeout to 15 seconds here, since 10 seconds was being interrupted sometimes for some reason - I also didn't change the default 128mb memory and it works fine for me.)

Hit SAVE to update your Function.

Now up at the Top of the screen you will notice your ARN #. Copy that.
[ [[wiki/9.png|wiki/9.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/9.png)

Log into your Developer Console and go into your Alexa Skill and update the Endpoint using YOUR arn #.
[ [[wiki/10.png|wiki/10.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/10.png)

That should do it.

Now just give a quick test. In the Developer console, navigate to "Test" and try it out. Make sure you have the "Developer" mode enable. And test it out.
[ [[wiki/11.png|wiki/11.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/11.png)

NOTE: The Emulator will NOT be able to actually play the audio in your browser. That is expected. But if you get a response back from your test, then it will be good on your Alexa enabled device.

[ [[wiki/12.png|wiki/12.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/12.png)
