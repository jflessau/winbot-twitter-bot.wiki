# Welcome to WinBots wiki!
## What is WinBot
WinBot was designed to interact with certain tweets in order to win giveaways or other competitions on twitter.
WinBot searches for tweets, which contain special keywords like "rt2win" (retweet to win). It follows the user, who ownes the tweet and retweets the tweet. This is in most cases sufficient to comply with the rules of giveaways on twitter.

## Optimization
You may have some questions on how to get the most wins with this bot. I'll try to answer them and give you some advice based on my experiences in the last couple of weeks. If i missed something: Please feel free to ask as many questions as you want.

### Where to run it
Because the progress of retweeting and searching is time-consuming and lot of interactions are required to win a single giveaway, you may don't want to have your computer running all the time. I found that running WinBot on a rasberry pie is quite easy and it wouldn't cost as much energy as on a PC. Another more exotic way ist to run it on a nas. In my case it's a synology. This works just fine. After installing python and twython on it, just use the preinstalled task scheduler to determine when WinBot should be active.  

### Configuration
The most difficult part of trying to interact with twitters is the timing. Before you change some values under CONFIG in the winbot.py-file, you should take a look at the limits of twitters api:
 
<br>https://dev.twitter.com/rest/public/rate-limits <br>

If you strain it too much, your access will be blocked by twitter. If this happens, in most cases you will be able to unblock it in twitters application manager: <br>

https://apps.twitter.com/<br>

However, the default configuration is the best one I came up with after a few weeks of try and error. But hey, if you feel lucky, go ahead and if you find a better on, let me know. 

## What to expect
###  How it usually goes
Every few days you should check you notifications an the inbox on twitter. If you won something, they will most likely tell you about it in a DM. But sometimes you only will be mentioned in a tweet, so it is also necessary to check the notifications. Somehow, a lot of people (or bots, who knows?) will follow your Bot, retweet what you already retweeted and so on. Because of that, checking the notifications for wins is the most annoying part of the job. DMs are (compared to the notifications) rare. Some scam messages will reach you, and some messages starting with:<br> 

"xyz uses TrueTwit Validation...".<br>

Just delete them. You're only interested in wins.
### How often am I going to win?
The win-rate should be somewhere between 0,2-0,5%. To win once, WinBot must interact with at least 200 Tweets. That is quite a lot. But remember: Running it with the default settings will result in about 200-300 Tweets per day.
##What am i going to win
Most things are kind of useless. For example: The fist thing I won was a printed poster of a corgi. A whole lot of things like tickets are cool but too far away to use it. I recommend to give it away for free to someone you know or on the subreddit /r/RandomKindness/. But that's totally up to you. 








