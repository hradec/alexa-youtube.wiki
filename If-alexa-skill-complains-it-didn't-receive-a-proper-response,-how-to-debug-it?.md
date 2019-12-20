When I was setting this up, the lambda_function.zip didn't work at the first place for me. By looking for a way to see a log, I found the logs in the cloudWatch link, located in the monitoring tab, like showed here:
[ [[wiki/cloudWatch_log_link.png|wiki/cloudWatch_log_link.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/cloudWatch_log_link.png)

By clinking on the link, the cloudwatch link opens up and show the list of logs:
[ [[wiki/log_list.png|wiki/log_list.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/log_list.png)

By clicking on one of the logs, you can examine the result of the python script lambda_function.py when called by the alexa skill: 
[ [[wiki/log_example.png|wiki/log_example.png]] ](http://github.com/hradec/alexa-youtube/wiki/wiki/log_example.png)

By using the logs, you can examine the outputs of the script, and find out what's going wrong. You can also edit the script in aws lambda to output more debug information if needed, and see it in the logs!

This way you known exactly what's going wrong when the lambda fails, since the alexa skill will only notify you that the lambda function didn't return any data, without telling you anything more to help figure things out! 

If after testing the skill you don't see any new logs in cloudwatch, it means the alexa skill is not executing the lambda function at all. This means the endpoint setup is not right, so double check it according to the [other tutorial!](https://github.com/hradec/alexa-youtube/wiki/How-to-deploy-as-a-lambda-at-AWS)