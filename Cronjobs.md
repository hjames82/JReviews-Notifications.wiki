In order for the Notification Addon to work properly you need enable a few cron jobs on your website.

Here is the list of Cron Jobs that will need to be ran and their intervals. Currently only these frequencies are supported which we felt would suffice for our objectives.

Daily:
index.php?option=com_jreviews&data[controller]=jobsalert&data[action]=cronAlerts&tscld=today&format=raw&secret=44effea17f589553ed09d34733bd1db4&url=cron

Weekly: 
index.php?option=com_jreviews&data[controller]=jobsalert&data[action]=cronAlerts&tscld=week&format=raw&secret=44effea17f589553ed09d34733bd1db4&url=cron

Bi-Weekly:
index.php?option=com_jreviews&data[controller]=jobsalert&data[action]=cronAlerts&tscld=-14&format=raw&secret=44effea17f589553ed09d34733bd1db4&url=cron

Monthly:
index.php?option=com_jreviews&data[controller]=jobsalert&data[action]=cronAlerts&tscld=month&format=raw&secret=44effea17f589553ed09d34733bd1db4&url=cron

You will need to contact your hosting company to help setup cron jobs if you are not familiar with this function. In addition, these cron commands can be run individually by executing the link in your browser.

ie. http://www.yourwebsite.com/index.php?option=com_jreviews&data[controller]=jobsalert&data[action]=cronAlerts&tscld=month&format=raw&secret=44effea17f589553ed09d34733bd1db4&url=cron