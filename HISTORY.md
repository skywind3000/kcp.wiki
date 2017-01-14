The number of users of online games and social platforms is growing exponentially in recent years. The continued success of them hinges critically on the ability to deliver smooth and highly-interactive experiences to the end-users.

KCP is focusing on concurrent messaging, where messages are required to deliver to users wild at exactly the same time. I had been studying communication engineering at the university. Designing transmission protocol is one of my most favorite things. In the past I have designed five different protocols used in different areas and KCP is one of them which has been widely used in audio/video streaming, online gaming and other open source projects:

## Audio Streaming

### Fantastic Westward Journey II
![](http://skywind3000.github.io/word/images/kcp/xyq.jpg)

[Fantastic Westward Journey II](http://game.163.com/en/xyq.html) is developed and published by [NetEase](http://corp.netease.com). This game is originated from a Chinese classical novel, Journey to the West, and presented with Q-style characters to build a romantic game climate.

Fantastic Westward Journey II attracts more than 250 million registers, and sets more than 500 servers. The con-current user reached 2.71 million in 2012 and awarded as the most popular online game in China. 

I have implementated the in-game voice chat system for Fantastic Westward Journey II in early 2012, which allow gamers talk in realtime when they are busy in gaming. By taking the advantage of KCP, audio messages get lower round-trip-time and much smaller jitter than tcp. 


### Ghost Story

![](http://skywind3000.github.io/word/images/kcp/ghost-story.jpg)

After successfully using my in-game voice chat system in Fantastic Westward Journey II, 
[Ghost Story](http://news.mmosite.com/content/2016-10-06/a_chinese_ghost_story_fantasy_mmorpg_from_netease.shtml) (another MMORPG title by NetEase) adopt it to enable their players chat online in 2013.


### CC

![](http://skywind3000.github.io/word/images/kcp/cc-main.jpg)

[CC](http://cc.163.com/download) is a desktop IM application for gamers. You can create or join   **voice rooms** to chat with other gamers in the same room. It gets a similar audio quality as webrtc in most of time, but can do better when network gets busy in the evening.


## Video Streaming

### bobo.com

![](http://skywind3000.github.io/word/images/kcp/bobo.jpg)

[bobo.com](http://www.bobo.com) is an online entertainment live social platform. Previously anchor girls use RTMP to stream video data to the servers and get a poor quality, video always get stuck when tcp lag happens. Almost 30% audience get stuck every 5 minutes, **Stuck** means that video player switchs from **playing state** to **buffering state** because video packets can't always be delivered in time by using TCP with RTMP.

To improve their quality, I have implementated a KCP + Reed Solomon FEC transmission layer for them to replace the old TCP RTMP module in the anchor side. As a result, the number of users who get stuck drops from 30% to 8% every 5 minutes. 

### cc.163.com

![](http://skywind3000.github.io/word/images/kcp/cc-web.jpg)

[cc.163.com](http://cc.163.com) is a Twitch like game live streaming platform. The IM application of CC provides video streaming too, but you can watch the video directly on the  cc.163.com website without download the CC client.

## Games

Fast action games usually use a Lockstep or Dead Reckoning like strategy to synchronize game states between different players. All the strategies require a low latency transmission protocol and KCP has helped some of them to achieve more smooth user experience than libenet.

Many developer from different teams asked me how to tune KCP options to get better performance and their told me they had replaced tcp or libenet with KCP because they found KCP is far  better than them, but they don't like to tell me the name of their titles or their titles are  still in progress.

Here is the one I known:

![](http://skywind3000.github.io/word/images/kcp/game-1.jpg) ![](http://skywind3000.github.io/word/images/kcp/game-2.jpg)

["Smash of Gods" (仙灵大作战)](http://www.pc6.com/azyx/403918.html) is a MOBA mobile game which released in Dec. 2016.


## Open Source Projects

