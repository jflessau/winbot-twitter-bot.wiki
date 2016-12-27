# Welcome to WinBots wiki!
## What is WinBot
WinBot was designed to interact with certain tweets in order to win giveaways or other competitions on twitter.
WinBot searches for tweets, which contain special keywords like "rt2win" (retweet to win). It follows the user, who ownes the tweet and retweets the tweet. This is in most cases sufficient to comply with the rules of giveaways on twitter.

## Optimization
You may have some questions on how to get the most wins with this bot. I'll try to answer them and give you some advice based on my experiences in the last couple of weeks. If I missed something: Please feel free to ask as many questions as you want.

### Where to run it
Because the progress of retweeting and searching is time-consuming and lot of interactions are required to win a single giveaway, you probably do not want to have your computer running all the time. I found that running WinBot on a raspberry Pi is quite easy and it wouldn't cost as much energy as on a PC. Another more exotic way is to run it on a NAS. In my case it's a synology. This works just fine. After installing python and twython on it, just use the preinstalled task scheduler to determine when WinBot should be active.  

### Configuration
The most difficult part of trying to interact with twitters api is the timing. Before you change some values under CONFIG in the winbot.py-file, you should take a look at the limits of twitters api:<br>

https://dev.twitter.com/rest/public/rate-limits <br>

If you strain it too much, your access will be blocked by twitter. If this happens, in most cases you will be able to unblock it in twitters application manager: <br>

https://apps.twitter.com/<br>

However, the default configuration is the best one I came up with after a few weeks of trial and error. But hey, if you feel lucky, go ahead and maybe you will find a better one. 

###Why is there an unfollow function?
WinBot newest function ist the unfollow-function. Appearlenty twitter will block your app if you are following too many users without having a certain amount of people following your bot. In my case, my bot was blocked after it reched 5000 follows. Because auf that, WinBot will unfollow users (if it follows more than 2000 users). The number of max. followed users is represented by the variable "follow_max" in winbot.py.<br>
Twitters api won't give you all usernames of those your bot follows. (Only about the lates 100.) That's why WinBot saves these names in a .txt-file called "follows.txt" every time it follows someone.<br><br>

Long story short: If the max. amount of followed users is reached, WinBot starts to unfollow, starting with the first ones it followed, to follow users as long as possible in order to win. It will try to unfollow as many users as it followed in the current session.<br>
Unfollowing is also very time-consuming. In fact, if WinBot follows 200 new users and unfollows 200 old ones, this will double the needed time and also halves the chances to win. But it is neccessary to stay in the race for a long period of time. WinBot is designed to do so. The user shouldn't worry too much about the details. Set this bot up, and wait for wins. This would kind of be it's slogan.  

## What to expect
###  How it usually goes
Every few days you should check your notifications and the inbox on twitter. If you won something, they will most likely tell you about it in a direct message. But sometimes you only will be mentioned in a tweet, so it is also necessary to check the notifications. Somehow, a lot of people (or bots, who knows?) will follow your Bot, retweet what you already retweeted and so on. Because of that, checking the notifications for wins is the most annoying part of the job. DMs are (compared to the notifications) rare. Some scam messages will reach you, and some messages starting with:<br> 

"xyz uses TrueTwit Validation..."<br>

Just delete them. You're only interested in wins.
### How often am I going to win?
The win-rate should be somewhere between 0,2-0,5%. To win once, WinBot must interact with at least 200 Tweets. That is quite a lot. But remember: Running it with the default settings will result in about 200-300 Tweets per day.
##What am I going to win
Most things are kind of useless. For example: The fist thing I won was a printed poster of a corgi. A whole lot of things like tickets are cool but too far away to use it. I recommend to give it away for free to someone you know or on the subreddit /r/RandomKindness/. But that's totally up to you. 








