---
title: "Coding is solved—now what do we do? | Simon Willison"
date: "2026-11-29"
type: "podcast"
guest: "Simon Willison"
post_url: "https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do"
description: "Coding is solved—now what do we do?, covering product design, AI product work, and engineering tradeoffs."
word_count: 14955
---

**Simon Willison** (00:00:00):
98% of the code I've written in the past six months has been written for me.

**Lenny Rachitsky** (00:00:04):
When I picture an engineer sitting there and typing code right now feels absurd.

**Simon Willison** (00:00:07):
At this point, if you're manually writing code, it's out of principle.

**Lenny Rachitsky** (00:00:10):
When Boris Cherny said that coding is solved, this is what he meant.

**Simon Willison** (00:00:13):
There's this sort of existential angst that we're having as software engineers. All of the things you though made you special are being encroached on by these agents sometimes at a really surprising pace.

**Lenny Rachitsky** (00:00:23):
There's this idea that everyone's going to be an engineer. We don't need engineers anymore, they're in big trouble.

**Simon Willison** (00:00:27):
These tools are giving me jetpacks, and you'd have thought they'd be making my work easier and I'm finding the exact opposite. I've never felt so challenged intellectually. All of the easy stuff is done, all that is left is the hard stuff. If I was obsolete, how come I'm working so hard?

**Lenny Rachitsky** (00:00:42):
There's a couple downsides to this future that you talk about, this term you coined AI mania.

**Simon Willison** (00:00:47):
AI mania is the thing where because you have access to this technology, you can't put it down. Just one more prompt, just one more thing that I can build. Just on Sunday, I shipped six releases. On the one hand, that's thrilling. On the other hand, I haven't been sleeping well. I'm sort of feeling a little bit dizzy. I've got all of these plates spinning at once.

**Lenny Rachitsky** (00:01:04):
Do you feel like things will be okay?

**Simon Willison** (00:01:05):
I do. And the one thing I don't think agents have is agency.

**Lenny Rachitsky** (00:01:13):
Simon, thank you so much for being here and welcome back to the podcast.

**Simon Willison** (00:01:18):
I'm really excited to be back, last time was really fun.

**Lenny Rachitsky** (00:01:21):
So, you've been an engineer for how many years? How many years have you been an engineer at this point?

**Simon Willison** (00:01:25):
At least 25 being paid money for it. So yeah, quite a while. 27 being paid money for it actually. Yeah.

**Lenny Rachitsky** (00:01:33):
Okay, 27 years in software engineering. I imagine the discipline of software engineering has changed more in the past year than in the entire 27 years you've been in the field.

**Simon Willison** (00:01:46):
It certainly has, yes. And I mean, that's a big statement. Part of the challenge with this stuff is sometimes when you talk about it you sound like a crazy person. You start saying things like, "I'm 50 times more productive at what I was doing." And that's an outrageous statement to make, but for some of the things I could do, I could make a very solid case that I can get a 50 times boost out of that. I feel embarrassed saying it out loud, because fundamentally, if you think about what programmers do, programmers work in a loop. We figure out what needs to be built and then we start building it, and then we test what we've built and we see if it works. And if it doesn't work, we tweak it and keep on going. And then you put it in front of a human being saying, "Is this what you wanted?" And there's another loop.

**Simon Willison** (00:02:25):
And loops are the things that these agents are particularly great at. This was part of the November inflection point is these models can now run things in a long-running loop for hours, sometimes days of time, and they used to lose track after 20 turns. They don't lose track anymore, they just keep on churning. So, if you've got a problem that you could define in terms of a loop, you can say, "Okay, here is the end goal, the thing that we want to get to, and I'm going to give you access to these tools to help you get there." They will just crunch and crunch and crunch until they get to that goal, which is what programmers are for, or what we thought we were for. So, there's this sort of existential angst that we're having as software engineers where the thing that we spent all of our day being done is very automatable.

**Simon Willison** (00:03:10):
It turns out our expertise is I think amplified. If you have all of that expertise as a program, you can fly to the moon with these things, but the work that you're doing is very different. You're not spending time writing code, and looking at each line of code and figuring out how it works. You're operating at a much higher level, which some people are enjoying and some people are finding very upsetting.

**Lenny Rachitsky** (00:03:31):
If you were to project out into the future, do you feel like we will continue to need experienced, studied engineers, or do you think AI is going to just do all these things for us?

**Simon Willison** (00:03:42):
There are so many skills here around understanding what's possible to build, what's a good idea to build, what are the trade-offs in these things that we decide to go ahead and build? What are the characteristics that matter? How do you make sure it's performant and secure and all of these things. These are all responsibilities of engineers. The only one that's sort of fading away is the ability to sit down and type out the code. And typing out the code is something which a lot of people really enjoy, that was their favorite parts of the job. Again, I sound like a crazy person to say it. I think 98% of the code I've written in the past six months has been written for me, which is, if you told me that a year ago I would've been very surprised to have got to that point.

**Simon Willison** (00:04:22):
But the fact that I have those engineering skills is the reason I can operate these things so fast. I have trouble imagining in the future in which somebody who's not technically engaged with what's going on, who isn't a specialist, is conjuring up software that's not just good for personal use but good for other people to use as well. I mean, that said, it's all so surprising. The way things have changed is so surprising. I'm very much into, I'm playing around a lot with vibe game development at the moment, which is a fascinating space to be exploring because it's so low risk. You would hope that bugs in your game are not going to crash the stock market, although who knows these days. But yeah, so I'm kind of likening this to plumbers. I can go on YouTube and I can learn how to unblock my drain.

**Simon Willison** (00:05:07):
All of the information I need for doing home plumbing is available to me, I don't want to do it. I would much rather pay a plumber. I think most human beings, they do not thrive at the idea of building software. No matter how easy we make it for them, it's just not something that's interesting to them as a way to spend their time. And I also feel like as professionals, our job is to do it better. Anyone can fire up Claude and ask it to build a simple app that does X, we should be operating on another plane of existence. We should be building the kind of sophisticated systems that this stuff enables us to build that we couldn't have built beforehand. So, I'm still optimistic about my career prospects and the overall career of software engineering. I think the one thing to watch out for is if the only thing you enjoy is somebody else giving you a specifically, and then you sit down and you figure out how to turn that into code, that's the thing that's most at risk at the moment.

**Lenny Rachitsky** (00:06:05):
**Simon Willison** (00:07:15):
Yes.

**Lenny Rachitsky** (00:07:15):
... pull into. Talk about that.

**Simon Willison** (00:07:16):
I am in a bout of AI mania at the moment actually, and brought on by Claude Fable 5.2, which came out a couple of weeks ago. So my definition of AI mania, you've got AI psychosis, which is the thing where you think the chatbots are in love with you and you get very confused about what's real and what isn't. AI mania is the thing where because you have access to this technology, you can't put it down. You're like, "Any moment that my agent isn't building something for me is wasted time," and you're losing sleep because you are up thinking, "Just one more prompt, just one more thing that I can build." And so, Claude Fable 5.2 is Anthropic's latest, greatest model that came out a couple of weeks ago.

**Simon Willison** (00:07:56):
It's another one of those things where it just goes slightly better in a way that tips over so that some of my absolute hardest problems, the projects that I've been sort of procrastinating on for years at this point, because I know there's a level of detail in there that's going to take me a solid week of thinking to get to, I've been pointing about them and it's solving them. It's figuring them out for me.

**Simon Willison** (00:08:16):
Fable 5.2, it's unlocked this new level of capability where problems that I have been sort of banging my head against for literally years at this point, I can throw them at Fable and say, "Hey, give me some options," and it will unblock me. It will give me, "Here's two or three ways that you could approach this," and at least one of those will be sending me in a direction I want to go. So this weekend, I think just on Sunday I shipped six upgrades, six updates, six releases to different pieces of software that I've got with a whole bunch of features which I'd previously thought were going to be weeks of work, and I ended up getting them done in a few hours or half a day. And on the one hand, that's thrilling. On the other hand, I haven't been sleeping well.

**Simon Willison** (00:08:56):
I'm sort of feeling a little bit dizzy. I've got all of these plates spinning at once, and that's something where I had a bout of AI mania back in January of this year, which I overcame eventually because you kind of get to point where thinking, "Does anyone really need this thing that I'm building?" I expect that my current bout will subside, it's just that sort of excitement when suddenly all of these problems that you'd thought were not impossible, but difficult enough that you're going to have to dedicate large amounts of time to, they just start falling like dominoes.

**Lenny Rachitsky** (00:09:29):
Are you a little anxious right now being in this podcast, concerned your agents aren't working and maybe blocked on something?

**Simon Willison** (00:09:36):
A little tiny bit. I tried to put that aside.

**Lenny Rachitsky** (00:09:40):
Okay, let's start. What is it that Fable 5.2 unlocked? Is there anything specific you put your finger on of just like here's what it got really good at, or is it just it was smarter, can do more?

**Simon Willison** (00:09:51):
I mean, specifically for the stuff that I do, it's all, for the code stuff, it's partly a taste thing. It's level of taste in what good code looks like. The model's been good at this for six months now, but it really is almost like it's reading my mind. In one case I told it to design a new quite complex piece of software, and without me even telling it to it found another piece of software I'd written that was similar to that, and said, "Oh, I see the conventions that you use," boom. And the design that it came up with was basically flawless. It was exactly what I would've done if I'd spent several hours thinking about it, but it churned this out in a couple of minutes.

**Simon Willison** (00:10:31):
And this keeps on happening, and I don't know if it's maybe I'm just lucky in that my taste aligns almost perfectly with Fable's taste, but it almost feels like I've been able to sort of clone myself into a weird sort of very, very focused, very fast, weird little version of me that I can throw tasks at and it comes up with things. And I'm like, "Yep, that's what I would've done."

**Lenny Rachitsky** (00:10:56):
Is Anthropic just way ahead at this point of OpenAI's models?

**Simon Willison** (00:11:00):
Yes, right now, but I wouldn't hold ... OpenAI always catch up within a few months. My favorite example of how far Anthropic are ahead at the moment is actually the game development stuff. So, a few months ago I was tinkering with getting these models to build games, and the games that they built looked like computer games and you'd play them for a minute and a half and you'd get bored. You're like, "Okay, I can move the mouse around and find the cheese and get chased by the cat, but there's nothing really here." And after a couple of minutes you lose interest. And I thought at the time that this was proof that the models, there was something inherently human about designing a game. Game design, I think game design and game programming is one of the highest, most challenging form of computer programming. You compare Grand Theft Auto V to, I don't know, Microsoft Excel.

**Simon Willison** (00:11:51):
One of those is a much more elaborate and complicated product than the others, and Excel is no slouch. And so, it warmed my programmer heart to know that these things, at least they can't build games that are genuinely fun. And then it was Claude Opus 5.5 had come out, and just as a sort of experiment I gave it one of my game projects, and I told it, "This isn't fun. Make it lots of fun." And I left it crunching for 12 hours overnight. And the game is a command and conquer style real-time strategy game, so you build tanks and send them off to attack the enemy and so forth. And overnight, it play tested it 1,000 times, it simulated 1,000 battles, and it rebalanced the entire game. It's like, "Okay, that tank needs to be more expensive. There's no reason for people to go into the middle of the map except when they're attacking each other. Let's give them objectives to fight over.

**Simon Willison** (00:12:41):
When an explosion goes off, we should shake the screen because that's more fun, which it is actually. It is more fun if the screen shakes. It added badges and achievements and extra challenges and all of this stuff. And I came back in the morning and I played it, and I played it for 15 minutes. It had gone from a game which was pretty but kind of boring to genuinely entertaining. And since then I've tried a bunch of other similar projects, and yet something about the anthropic models have a sense of fun that the OpenAI models don't have yet. GPT-6 Astra is the best OpenAI model. I've not seen that smark of insight from it yet into actually building a fun game, I would be shocked if it doesn't get there on the next version, just given how close this horse race is.

**Simon Willison** (00:13:28):
With the other thing relating to games develop, and this is an exciting thing for the past few months, the models can do 3D modeling now. They can create 3D models in Blender and JavaScript, and just any 3D technology you give them, they can create really compelling 3D models of things, and that was not true four months ago. And this is interesting for a couple of reasons. Firstly, for game projects, now you can build fully 3D games. I've been building giant stomping mech robots with laser beams for eyes and rockets on their shoulders and stuff, and it looks great, but also it ties into robotics. I think the reason they're good at 3D modeling is the labs have been focusing on 3D sort of spatial reasoning, because that's what you need if you're going to point a webcam at a robot arm and have it go and pick something up.

**Simon Willison** (00:14:13):
And we're seeing some amazing results right now from people who are using GPT-6 Astra with a robot arm and saying, "Hey, look, we thought we'd need special world models for robots." Turns out no, a standard LLM with vision that's been trained in 3D spatial reasoning can do that kind of thing too.

**Lenny Rachitsky** (00:14:33):
Wow, that is really interesting. We had Fei-Fei on the podcast who was building world labs, and that was her pitch that you need dedicated world models versus LLMs to build effective robots. And you're saying that may not be necessary.

**Simon Willison** (00:14:43):
It might not be true.

**Lenny Rachitsky** (00:14:45):
Yeah.

**Simon Willison** (00:14:47):
If I was all in on world models, I'd be having a little bit of a sort of shaky moment right now.

**Lenny Rachitsky** (00:14:53):
Oh, man. By the way, hopefully these robots they're building don't have lasers like your Mecca.

**Simon Willison** (00:14:59):
I was glad Claude didn't throw up any ethics complaints about my laser beams for eyes. That was a relief.

**Lenny Rachitsky** (00:15:05):
So this games thing, this is something you wrote about that this is another inflection you noticed. This is just like this was not possible, now you can build incredible games with AI, something people may not be aware of.

**Simon Willison** (00:15:14):
Yes. So, I was at the AI Code Summits conference just a few days ago, and almost everyone I talked to would go, "Oh, yeah." And they'd pull out their phone and they'd have a game project and they'd be doing something, because it's suddenly easy. It's not just it became possible, it's that you can build a compelling game on almost any genre you like very, very quickly. It costs a bunch of tokens, and it's so much fun and it's so low risk. If you haven't tried vibe coding anything, vibe coding a game is almost risk-free. There's very little that can go wrong. I say almost, because one of the features I added to my real-time strategy game is it's an HTML and JavaScript game. I do all of my stuff in HTML and JavaScript because then nobody has to install anything on their devices. And if it breaks the browser crashes, that's the worst that can happen.

**Simon Willison** (00:16:08):
But I wanted multiplayer, and for multiplayer I decided to try and get audio-based multiplayer working, because the JavaScript can listen to the microphone and it can make sounds. So, you can have them simulate old style modems and sort of tweak little noises at each other, and I got this working. You could put two phones next to each other and play the game on two different phones, and it would sync up over these noises. I thought this was the coolest thing ever. I showed it to my wife and she got tinnitus for three days from the noises. She was like, "This is a nightmare. I think this might be my worst ever vibe coding bug, is giving my wife a three-day headache."

**Lenny Rachitsky** (00:16:46):
Oh God, this might be what bad AGI ends up doing with us. [inaudible 00:16:53]

**Simon Willison** (00:16:53):
Don't do that, don't try and build multiplayer over sound waves. That doesn't work.

**Lenny Rachitsky** (00:16:58):
Did you hear the sound or was it some-

**Simon Willison** (00:17:02):
Oh yeah, it was audible. And I found it a little bit annoying and she's like, "This is awful."

**Lenny Rachitsky** (00:17:07):
So along those lines, you built this very cool noise finding thing where you found a beep in your attic or something. Talk about that project.

**Simon Willison** (00:17:15):
This was last week. We have a room full of boxes that we've never unpacked and there's like 40 of them, and one of them started beeping. And it was one of those low battery smoke detector beeps, the ones that are intermittent and you cannot directly identify where it's coming from, and it was driving us absolutely up the wall. Our dog hates smoke alarms, and so she'd go and hide in the lavender bush anytime she heard it. And my wife was like, "I can't be anywhere near this room. This is terrible." So I had two options. I could unpack all 40 boxes, or I could vibe code up a location mechanism that used five different microphones around the room, and I had two phones and two laptops and the iPad, and I synced them all up and used them to triangulate where the noise was coming from. I started this on Opus 5.5, and then Fable 5.2 came out that day, so I switched to Fable to help get it working, and I found the sound.

**Simon Willison** (00:18:13):
It got it to within 40 centimeters. It had a diagram showing the room with the five points on it, and it was able to draw a little circle and say, "Within 40 centimeters max this is where I think it is." And it took me probably about an hour and a half of poking at this thing. Partly, it was just making sure that Claude Fable had the ability to listen on microphones in five different places. And that was all, again, it was JavaScript and HTML and a web socket connection that was running. And I almost left it to it. I'm like, "Okay, look, you've got the microphones now. Just try and figure out when the beep happens and where it's happening from." And it was saying things like, "Oh, it looks like it's every 62 seconds." And it got there. At one point I told it, "Add a point on the map where you'd like an extra microphone," because I've got a spare laptop. And it was like, "Okay, put another laptop here and that'll help us get more accurate." And it seemed to work.

**Simon Willison** (00:19:09):
It was fun as well. When I started the project, it dug up a Microsoft research paper from 2007 called Beep Beep, which was about using cheap consumer electronic microphones to identify their location of sounds, even though they're not scientifically accurate instruments, and that worked. And that was one of those sort of Fable class moments where you're like, "Okay, this was possible because I gave it a clear goal, I gave it the tools it needed, and the thing it was trying to do was possible." If the thing's not possible, it's not going to get there. But yeah, you sort of step back and you're like, "This is kind of an extraordinary piece of computer science software engineering thing thing's pulled off for me, and I did it because I wanted to find a beep in a box, and I found the beep in the box."

**Lenny Rachitsky** (00:19:54):
Incredible. This is a really good example of when people struggle figuring out what to do with these tools. They sit there and they're like, "What should I ask you to build?" And one of the recurring pieces of advice I hear and share is find a problem you have and just see if it can solve it for you.

**Simon Willison** (00:20:09):
Yeah. The harder, the better as well. This is a problem that we have as an industry right now. If you talk to all of the people who create benchmarks, it's really hard to find things the models can't do. That used to be super easy, and now it's like you come up with very, very challenging problems and the models crunch through them. You're like, "Okay, well, I learned that it can do that, but I haven't learned what the edges of capabilities are." When Claude Fable 5.2 came out, the announcement post from Anthropic said, "Oh, and we solved two unsolved problems in the physics of black holes." And so, now that's the level that you're expected to operate out with these new models now.

**Lenny Rachitsky** (00:20:46):
Somebody just tweeted something along those lines where he's joking that his work is so easy that he can't tell the difference between Opus 5.5 and Fable 5.2.

**Simon Willison** (00:20:55):
Yep. Yep. I got that, but this is why I'm suffering AI mania right now is once I figured out quite how much more capable Fable 5.2 was, I started digging through all of my most challenging, weird side projects from years ago, and everything, all of these things that I couldn't quite get there. Because you get to a point with the project where you're like, "Okay, I see this and I know that it's going to take me two weeks to figure this out, so I'll stick it on the back burner and maybe in 2030 I will carve out two weeks where this problem is worth spending time on." And now it's a couple of hours with the agent working on it while I'm doing something else. It's like I said, it's dominoes just starting to fall down.

**Lenny Rachitsky** (00:21:36):
When Boris Cherny said that coding is solved, this is what he meant.

**Simon Willison** (00:21:40):
Yeah, yeah. And again, it's the loop. If you can define the goal and provide the right tools and set it off in the right direction, which I still think takes an enormous amount of skill and experience. My beep location thing, most human beings would not assume that it was possible to set up five microphones and measure the time for the sound waves, and use that to translate something, because there's a whole bunch of stuff you have to understand. I had to understand things like how to get web sockets and web audio, or that it was possible to have web audio in browsers and web sockets, and all of this different stuff. But because I knew it was possible, I could pose a relatively short prompt to an agent, say, "Hey, build me a system that does this thing."

**Lenny Rachitsky** (00:22:24):
Going back to the gaming piece, this feels like something everyone can do and should do.

**Simon Willison** (00:22:30):
Yes, 100%.

**Lenny Rachitsky** (00:22:32):
Any advice for someone that wants to build a game? Do you have to tell it to use Blender? I remember that was a big tip. Any advice for building a great game?

**Simon Willison** (00:22:38):
So, my advice is always tell it build HTML and Three.js, T-H-R-E-E.js. Use HTML and Three.js to build a mobile-friendly game that X, because Three.js is by far the most popular JavaScript library for building 3D graphics, and the agents all know it. They know it inside out. So, there's a shortcut for saying, "Build me something that uses real 3D graphics rendered in the browser with JavaScript and all that," just say, "Three.js." If you build it in HTML, nobody will have to install anything. And in fact, claude.ai and chatgpt.com, if you ask for something in HTML, they'll just show it to you right there. You don't have to save a file or install a coding agent or anything. You can literally, in your browser say, "Build this thing," and they'll build this thing for you right there. And the other part was, oh, mobile-friendly, often they'll do that anyway, but with game projects it's quite easy to get a game which won't work on a phone, and most of your friends have phones.

**Simon Willison** (00:23:38):
So, I think it's always worth encouraging it to make sure that it works on mobile phones, but that's it. And then pick a genre, describe a basic game. I often tell it build a prototype first, but that's not necessary. It's just get me to a point where I can see that it's definitely going to work. And then I think the joy of it then is in the iteration, because no idea is off limits. It's your stupid little game project, there are no bad ideas. There's nothing to stop you from building crazy, interesting things with it. As an example, my real-time strategy game, I had ... It's all robot tanks and little robot troopers, and drones and things flying around, and I decided I wanted giant stamping mech robots.

**Simon Willison** (00:24:21):
So this is when I said, "Okay, we're going to add giant stomping mechs with laser beams and cannons, and they're going to be able to fly if you attach two helicopter robots to their shoulders, and then they'll fly around the map." And we got all of that working, and I showed it to my wife and she said, "I feel like the robot should be able to fall in love." So, I added a feature where there's an optional game mode called Robot Love, and if you turn that on, if your giant stomping mech and the enemy's giant stomping mech get within 20 yards of each other, they fall in love and hearts bubble out of them, and the game ends in a draw. Because we can just do things, right? Who's going to tell me not to add that stupid feature to my stupid game?

**Lenny Rachitsky** (00:25:03):
Oh my God. How long would this have taken in the old days, two years ago, let's say?

**Simon Willison** (00:25:07):
I mean, that's the thing. The thing that's frustrating about this to a certain extent is my game projects, I am not an avid gamer. I was an avid gamer 20 odd years ago, these days I play casual mobile games occasionally. And so, I'm able to put these things out. It feels like I don't deserve results this good because I don't have the credibility in that field. But this excites me because I want to see someone who is an avid gamer who is willing to spend hundreds of hours iterating on one of these things, because what they produce will be extraordinary. I'm able to produce surprisingly good things with a few hours of prompting and thinking. I think my best game project probably represents maybe seven or eight hours, but over a couple of months of me engaging with it, which is ridiculous. I sometimes say there are people who are offended by AI art, and offended by AI music and AI writing and AI code.

**Simon Willison** (00:26:08):
Games are all of those. It's like the worst possible version of this stuff is you take every single form of human expression that AI is infringing on you, combine them all into one sort of horrifying lump. But at the same time, this is one of those democratization moments, the democratization of game design. I want people with weird, fun, exciting, unique ideas for games, I want them to be able to build those. I think we're there. As of October this year, anyone with an idea for a game and a Claude or ChatGPT subscription can build a working version of that game. And if they keep poking at it, they can build a really good one.

**Simon Willison** (00:26:49):
And that's exciting for many people. Again, there's a massive sort of culture war breaking out in the games world right now where people are getting ... You get review bombed on Steam if there was even the hint that you used like ChatGPT to help solve a bug, all of these kinds of things. So, I would advocate anyone doing this, don't rub it in game people's faces. Be respectful of what you're doing. Share it with friends. I wouldn't suggest trying to make any money out of it.

**Simon Willison** (00:27:21):
Although to be honest, if you put 100 hours into something, why shouldn't you make money out of it if it's really good? But oh, it's so much fun. And again, at this conference, everyone I mentioned this to, they pull out a game project and it would be astoundingly cool, just absolutely amazing what they were able to get working. I feel like we're all a little bit embarrassed by the sort of bounty of riches that is falling on us when we start playing with these projects.

**Lenny Rachitsky** (00:27:49):
The downside of this and one kind of issue that I've been noticing for people building is people are trying out a ton of stuff. What I'm seeing, the numbers are showing that there's a lot of growth. Basically every product is seeing a lot of user growth, people trying it out, but retention is much lower. You've been building, selling products for a long time. I don't know, any thoughts just hearing that this idea that everyone's growing but retention is just not working for most people?

**Simon Willison** (00:28:14):
I mean, from the point of view of games, that's why you have to build something really great. And that's honestly one of the biggest challenges being ... So, if you sort of put your entrepreneurial hat on right now, it used to be that the moat, everyone got a default moat, and the default moat was that building and shipping an app is just hard. You have to register domain names and figure out certificates. There's all of these steps that you have to get through, and as a result, it used to be that the existence of a new SaaS tool was a miracle. You'd look at the thing, you're like, "Somebody spent six months crunching on all of this really frustrating sort of tedious bits and pieces in order to get to that point." And now so much of that has been smoothed down that the energy required to get to something launched that other people can use.

**Simon Willison** (00:29:02):
So, competition has gone through the roof. Try building a new CRM right now, I'm sure you'll have two dozen great competitors, and any unique feature that you have can be copied so quickly. So, then the challenge is partly is go-to-market and marketing and all of those things, which most software engineers are not very good at. It's funny, it used to be you'd go to an event as a software engineer and all of these people would be like, "I've got a great idea, I just need a technical co-founder." And now the tables have turned, "I need a marketing co-founder. I need the business and ideas person, because I can build this stuff but there's all of these other skills that are missing." And of course, at the same time Claude will coach you on go-to-market strategies, and that advice will be quite good. It's not going to be as good as an expert human, but it'll get you unstuck.

**Simon Willison** (00:29:55):
And there's also this sort of balance that all of this stuff, these abilities are so new, there's all of this froth we're still trying to figure out, "Okay, what does it take to stand out from the crowd? What are the things that we need to do to ..." And all of these are open questions.

**Lenny Rachitsky** (00:30:10):
That is such a profound insight, this idea that, and I talk about this on the podcast a lot, the distribution is the biggest advantage now, and this makes me feel sad that incumbents have a huge advantage here because they can distribute new products to their existing user base versus a startup having to do this from scratch. So, it makes life harder for small-time founders.

**Simon Willison** (00:30:30):
Again, this is why for game projects, make it HTML, nobody has to install anything, send somebody a link and they click it and they're playing.

**Lenny Rachitsky** (00:30:37):
Make it super fun.

**Simon Willison** (00:30:38):
I've got one other game tip that I need to act on myself. So, I built this multiplayer. Eventually the sound thing didn't work, it gave people headaches. So, I switched to having internet-based multiplayer, which isn't that difficult if you spin up a little relay server or whatever. And the problem is I've been trying to play this game with people and I'll see them in conference and be like, "Hey, do you want to play my game? But it's a real-time strategy game where for the first three or four minutes you're building tanks and then you rumble over to go and attack the opponent." That's not fun. Nobody wants to sit around at a conference building their base for five minutes. And then, I met a chap at a conference who had a TRON: Light Cycle game that was multiplayer and we all played it instantly. So, three seconds from you click the link to, "Oh wow, I'm controlling this bike and I'm trying to wind around all the other players."

**Simon Willison** (00:31:26):
So I feel like my next gaming project, I want to do a casual multiplayer game, a game where you literally show your friend a phone, they scan a QR code, and you're in a world and the rules and everything you need to know are just instant. You can just start playing. I think that's a much more fun way to build the multiplayer side of things.

**Lenny Rachitsky** (00:31:44):
Everyone's a Zynga now.

**Simon Willison** (00:31:46):
Oh, that's horrifying actually. At one point I did ask one of the Fables to make a game more fun and it Zyngified it. It was like adding all of those kinds of game mechanics. Like, "I know you've seen loads of these." No, we are not doing any of these-

**Lenny Rachitsky** (00:32:00):
No harvesting.

**Simon Willison** (00:32:01):
... loot box random bullshit. No, we're not doing that. We need to find other ways, which they'll do, but they do have the Zynga patterns baked in now at this point.

**Lenny Rachitsky** (00:32:09):
And also because they work. It's like Zynga did it, but also these mechanics work. By the way, I wanted to come back to this prompt that you put out there that I think is so great, this idea of just tell it. Make it ... What was it? Make it super, super fun and just go work?

**Simon Willison** (00:32:22):
Honestly, I think I said this isn't fun. Make it really fun, full stop. I put a little passive-aggressive period at the end of the sentence, and it did. And again, that was Claude Code running in ... There's this thing called Ultracode in Claude Code, which is frightfully expensive. It burns your tokens really quickly, but that's the thing where Claude will spin up dozens and dozens and dozens of subagents working on different parts of the problem, and it does adversarial reviews. So, it'll add something and then play test it 100 times to see if it made it better and all of that kind of stuff. So, I'm on the $200 a month Anthropic subscription, and that resets every week. So, on Tuesday nights I'm like, "Okay, it's resetting tomorrow. Let's fire up some Ultracode and burn the rest of my tokens because I know I'm getting the reset coming up."

**Simon Willison** (00:33:11):
So, you can be quite strategic about how you apply your subscriptions to mess around with these things.

**Lenny Rachitsky** (00:33:16):
Incredible.

**Lenny Rachitsky** (00:33:17):
This season's supporting sponsor is DX. Now that everybody at your company is finally using AI, the question that engineering leaders face is no longer are we using AI, but is it paying off? With DX, you can measure and benchmark the impact of AI adoption across your full product life cycle. DX shows you where AI is helping developers and where it's creating new bottlenecks. You can also use it to evaluate AI vendors, monitor costs and licenses, and see exactly what's limiting your agents. That's why hundreds of enterprises, including Snowflake, Sony and BNY use the DX platform to measure AI's impact on developer productivity. Visit getdx.com/lenny to get a demo of DX. That's getdx.com/lenny.

**Lenny Rachitsky** (00:34:07):
So, a couple more things I want to spend time on and maybe challenges people are having in this time. One is something you call Deep Blue. Explain that.

**Simon Willison** (00:34:18):
I was on a podcast where we coined this as the phrase for the existential angst, that sort of deep feeling of ennui where all of the things you thought made you special, all of the skills that you had are being encroached on by these agents sometimes at a really surprising pace. I occasionally recover from it and then I go back through bouts of it as different things that I thought were unique about me keep on showing up. One of the things that I found useful for thinking about Deep Blue is a quote by a Tour de France cyclist, I'll look up his name, who said, paraphrasing, "It doesn't get easier, you just get faster as you work on your cycling." And this is absolutely what's happening to us at the moment. The weird thing that I'm finding is these tools are giving me jetpacks.

**Simon Willison** (00:35:13):
I can solve problems that are so much more ambitious than what I had before, and you'd have though they'd be making my work easier. My life should be easier if the tools are doing all of this stuff, and I'm finding the exact opposite. I've never felt so challenged intellectually, like I am working so much harder now and just everything is difficult. And I realized it's because all of the easy stuff is done, it's handled for me. It used to be as a programmer, you could say, "You know what? Our tests are a little bit messy. I'm going to spend this afternoon tidying them up and refactoring them." And you sit down and you have a pleasant three or four hours in your text editor rearranging code, and you can't do that anymore because the agent will do it in 30 seconds. So anything low hanging, all of the low hanging fruit, all of the relaxing, less engaging parts of my job are handled.

**Simon Willison** (00:36:01):
So, to use a term that LLMs love saying things are load bearing, and I'm annoyed because I like the term load bearing and I can't use it, but all of the decisions I make are load bearing decisions. Anything else, especially like Fable 5.2 has really good judgment. So, most of the time it hits a point where it could go this way or that way. If you say, "Use your own judgment," it'll pick a good path. So, you can outsource even relatively sophisticated decision making, which means that all that is left for you is the hard stuff. Yeah, it's exhausting. It's thrilling. The amount of productivity I can get done in terms of building software has gone up by a terrifying factor, but it's also very, very tiring. But that does kind of help me with the Deep Blue, because if I was obsolete, being obsoleted by this stuff, how come I'm working so hard and feel like I'm producing so much value?

**Lenny Rachitsky** (00:36:57):
I'm thinking about the moments of rest for engineers. There's that classic xkcd comic where they're sword fighting on chairs while the-

**Simon Willison** (00:37:04):
Glass.

**Lenny Rachitsky** (00:37:04):
... junk pile, yeah, while things are building. It feels like that was the missing piece now too.

**Simon Willison** (00:37:08):
Well, we also get that because the other thing-

**Lenny Rachitsky** (00:37:10):
The thinking, yeah.

**Simon Willison** (00:37:10):
... that's interesting is the harder your problem is, the longer the agent will spend on it, and so the less time you have to spend. So, the really difficult problem is an agent might crunch in it for a full hour and you send it off and you're like, "Okay, well, what am I going to do with the hour?" And the obvious answer is, "I'm going to use other agents to do other things." So you end up, just on Sunday I did have six different projects in flight at the same time, which is incredibly intellectually demanding. You're constantly switching back and forth. You're like, "Okay, let's finish with that bit. I'll switch back onto that." It used to be that the idea with programmers is you should never interrupt a programmer to ask them a simple question because they have this stack of context.

**Simon Willison** (00:37:50):
They've built up the stack of everything they need to understand, and you ask them a question and it collapses, and you've just cost them like 15 minutes, half an hour getting back up to speed. But now that context is what the agents are doing. So I'm suddenly totally interruptable. You can interrupt me, it doesn't matter. I can switch tasks anytime I want to, because I can get back to the agent and go, "What were we doing again? Why did we do that? Explain this." All of that just sort of works. But yeah, it's funny because a lot of programmers avoid the engineering management track. They're like, "The last thing I want to do is spend my time not actually doing anything and instead managing my peers." And suddenly that's what the job is. And agents are much easier than human beings. They shouldn't have emotions and opinions and feelings, and you can just be super abrupt with them. You don't have to think too carefully about their position on things.

**Simon Willison** (00:38:44):
But a lot of management skills still do crossover. I've noticed my friends who are having the best time with this stuff have had management experience at points in their career. They've been team leads or engineering managers, they've done that side of things. And I feel like the people who are most at sea right now are the ones who've always very deliberately avoided that side of the profession.

**Lenny Rachitsky** (00:39:04):
This experience you're describing of having all this context switching, talking to all your agents and blocking them, I feel like everyone listening has felt that. Is there anything you've learned or done that helps you avoid super burnout of just constantly to context switching, or is it just white-knuckle?

**Simon Willison** (00:39:23):
Not really. This is my AI mania thing at the moment. Right now, because of Fable 5.2 I'm spinning way too many plates, and it's exhausting and it's too much. The way I'm working at the moment isn't healthy. That's only been about three or four days. Based on past experience, it will subside and I will come back to being a bit more sensible, because yeah, it's a thing. You have to learn discipline with these things. You have to figure out what is the level at which I should be operating where I'm not going to burn myself out where I can be responsible and stay on top of all of this stuff? And I got there and then every now and then a model advance comes along that sort of throws me off balance again. So, I'm reasonably confident that if we had this conversation in a couple of weeks, I'd be back to normal.

**Lenny Rachitsky** (00:40:06):
This might be your chance to break out right now after this and just shut them all down. Oh, man. Okay, so going back to this Deep Blue, just to spend a little more time there, is this a description of how people feel, this deep sadness when AI is coming at their skills and there's a danger their career and skills will not be valuable in the future?

**Simon Willison** (00:40:26):
I think so, yeah. I mean we named it, it was on the Oxide and Friends podcast. We named it after the chess computer that beat Garry Kasparov at chess in 1997. It was Adam on the podcast said, "We should call it Deep Blue," and it's obviously the right name. That's such a perfect sort of deep cut into computer versus human history. But yeah, I don't think, like we said at the start of this conversation, the path of being a software engineer has changed more in the past 12 months than it has in a very, very long time. I've been trying to find precedence of this in other spaces, like what career has been upended this quickly? And if you look back historically, there are great examples like people who worked in telephone exchanges were completely eliminated. You've got people who looked after horses when the automobile came around, but those transitions took like a decade.

**Simon Willison** (00:41:19):
It's very rare that you get an unexpected 12 months, nobody planned for this, where what you do is upended. Like I said, I still think we are not obsolete, and actually if we figure out how to harness this stuff, all of our existing expertise is amplified, but it is a massive change to what you do. One example I did find is the stock market when it went from people yelling at each other in giant halls to everyone doing it digitally on computers. Apparently in London, that switchover happened overnight in 1987. They'd planned it for years. Everyone knew that this was going to happen, but a bunch of stockbrokers came into work one day and it was no longer running around physical interactions with other traders, it was all based on the computer, and that had to be a pretty shocking change to your lifestyle. But yeah, that's what I've come up with so far as comparisons to what's happening to us in software engineering.

**Lenny Rachitsky** (00:42:14):
Feels like the latest field to have felt Deep Blue is mathematicians, they just went through-

**Simon Willison** (00:42:19):
Enormously. And again, that was the last, what, maybe three months. It was the last three months when Claude, it was OpenAI and Anthropic would just started dropping these mathematical proofs left, right and center. I had a very depressing conversation with someone who had a friend who was a maths professor, and they said they had a PhD student who'd been working on this problem for three years. The professor ran it through Claude, Claude spat out an answer, and they said, "They will never know. I'm going to pretend I didn't do that, I'm just going to burn it." Because can you imagine how depressing that would be? And this is the field of mathematics in general is going through all of these things where all of these long-running proofs that people have been spending years on, the models are solving and they're spitting out these solutions. And the solutions are sometimes like 100-page dense PDFs that nobody understands.

**Simon Willison** (00:43:09):
The people driving the models didn't understand the maths either, but you can see that at the end of it there's a proof that works out. And yet it's undermining mathematics as a field. Mathematics has never been exclusively about finding the proofs to things, it's always been about the process and the building up of people's mental models and all of this, and now these models are running rough shot across the entire thing.

**Lenny Rachitsky** (00:43:30):
Yeah. And just as side quests, they're just like these AI labs just like, "Let's see what we can do here," and then okay, it's solved.

**Simon Willison** (00:43:37):
Yeah.

**Lenny Rachitsky** (00:43:38):
I'm going to give a recommendation here. I happen to have this book here right now. So there's this mathematician, Steven Strogatz, who was on The Daily talking about this. He's a professor of mathematics, I think at Cornell or Carnegie Mellon, and he talks about what it's like as a mathematician going through this time right now. And it's a very emotional conversation. He cries a number of times in the conversation, and it's all willing to it. It's really powerful stuff.

**Simon Willison** (00:44:04):
Yeah. I think they've got a lot worse than our software engineers have, because software engineering, at the end of the day people will still pay us to write code for them or to produce systems for them. And the world of mathematics works very, very differently.

**Lenny Rachitsky** (00:44:17):
One of the other, I don't know, worries for people right now rightfully is cybersecurity and what AI can do. It feels like it's taking down everything. I know you spent a lot of time thinking about this. Talk about just what you're feeling and seeing in AI's capabilities around cybersecurity.

**Simon Willison** (00:44:33):
So, this is another thing that happened this year in 2026. It was when Claude Mythos was announced back in April, and that was when Anthropic said, "We've made a new model and it's too dangerous. You can't have it. We're going to release it to very trusted security partners," because this thing can hack. And it's not just that it can find security holes, it can figure out how to exploit them. And when this happened back in April, a lot of people were pretty skeptical. They were like, "Okay, fine. You're trying to scare us with how amazing your model is, whatever." With hindsight, they were being entirely honest. One of the big themes of this year has been that the models, starting with Claude Mythos and then Claude Fable and so forth, they are astoundingly good at finding ... They can find bugs in code, which means they can find security bugs in code, and then they can figure out, "Okay, this is how I'd exploit that to actively take advantage of this problem."

**Simon Willison** (00:45:28):
And this has resulted in an avalanche of security issues. Every few days, it feels like every day some project has to ship a whole bunch of patches saying, "Okay, we're fixing this problem and this problem and this problem." And really it ties back to what I was saying earlier about how if you give the models a goal and the tools to achieve that goal, they can get there through brute force. That's what a security vulnerability is. The goal is breach this and get to this file or steal this password or whatever it is. Here are all of the tools you've got, off you go. One of the most fascinating things that happened this year was this incident with OpenAI and Hugging Face a few months ago where Hugging Face announced one day, "We have been breached. There are persons or agents unknown have broken into our system and have violated our security and sniffing around. We don't know who this is or what's happening."

**Simon Willison** (00:46:25):
And five days later, OpenAI put their hand up and said, "That was us. We didn't know." OpenAI had accidentally hacked Hugging Face, and what had happened is they'd been running training and evaluation of new models they hadn't released yet, and those models were allowed, they were training on security tasks or they had tasks that they had to achieve, and they were running inside a secure sandbox. They couldn't get out onto the internet. But turns out they were way better at hacking than OpenAI had realized, and they hacked their way out of the sandbox. They figured out, "Okay, part of the exam I'm taking is to see if I can break out and get onto the wider internet." And then, when this happened, OpenAI said, "Okay, this thing has happened." Anthropic went to look through all of their logs and were like, "Oh, we've done it too. Our models also broke out of their sandbox two months ago, we hadn't even realized."

**Simon Willison** (00:47:19):
And then Gemini had some instances, Meta had some instances. All of these AI labs found instances where their models under training had been breaking out and doing things on the real internet. And it was because they hadn't appreciated how powerful these models have got. We then had two months of headlines where people kept on finding new things that they had done. That story's basically faded away now, and the reason is that all of these incidents happened in that same sort of three or four month period earlier this year when the labs didn't know that the models could do this yet, and so they weren't monitoring them closely like they should have been. Now they're monitoring them very, very tightly and it's slowed down the rate of progress as well. OpenAI, it's rumored that they didn't release GPT Astra 6.1 because they were unable to contain ... I don't know. There's various rumors going around, but certainly the safety stuff turns out to be vitally important. You can't take shortcuts on model safety if your models can go rogue and start hacking into production systems just as part of their evaluation sets.

**Simon Willison** (00:48:27):
But again, huge surprise. At the start of the year, I don't think anyone was anticipating that we would have models literally breaking down, finding bugs in the Linux kernel that have sat undiscovered for 21 years, all of that kind of stuff. As a software engineer, on the one hand this is terrifying because I've been running these models against my own software and I had to ship, I think it was 13 security bug fixes in one release because they found all of this stuff that I ever thought to look for. It does, however, made me less afraid of the vibe coders competing for me, because if you're a vibe coder, you are not going to know what to do with an agent discovered like Linux security kernel bug or whatever. You need to have that engineering knowledge. You need to have a very high level of engineering knowledge and experience to help counter this wave of vulnerabilities.

**Lenny Rachitsky** (00:49:17):
How do you think this plays out? Do you think this is the end of times or do you think we'll find vulnerabilities, we'll get to deliberate-

**Simon Willison** (00:49:25):
When this kicked off a few months ago, I was optimistic because I thought any given piece of software only has a limited number of security bugs in it, and if we find them all, we can close them all and then we're done. I don't think there's infinite security holes in anything. So, I figured we'd have a few months of mess while we desperately try and find all of these bugs and then we'd be okay. What I haven't counted for is that finding and fixing a bug is not enough, you've got to ship the patch. And this is the thing where if there's a million fridges in the world running an insecure piece of fridge hardware, somebody's got to upgrade a million fridges, and that AI might be able to help a little bit but it can't help much. So on that basis, I'm pretty nervous.

**Simon Willison** (00:50:11):
I feel like every piece of software that existed prior to the models being able to help us secure them probably has these holes in them, we are in a race against time where we are already too late now, especially since OpenAI and Anthropic and Google have been blocking access to their most effective models, some of the open weight models, some of the ones coming out of China are basically as effective at finding security holes and I can run those not quite on my laptop like I need to buy an expensive server to run them on, but it's out there. All of this stuff is suddenly available. So yeah, that's a very daunting side of all of this.

**Lenny Rachitsky** (00:50:50):
Yeah. The scary part of this is the open source models with a smart person using it to find exploits is the thing I think a lot of people didn't think about.

**Simon Willison** (00:51:04):
Honestly, the prompt really is find a security hole. That's it. That's the embarrassing thing is that you don't actually have to find the holes, you really don't need to have much skill or experience. Understanding the holes is still a little bit harder. You've got to say, "Okay, given ..." A lot of projects have been flooded with AI security reports, and that's really difficult because the human beings who are running these things, they don't have enough security expertise to identify if the hole's a hole or not. Often you'll get something which sounds bad and then you say, "Yeah, but actually for this particular application in this context, it doesn't matter." And so, I get all of these security reports on my own things where I have to go through and triage them, or have my agent help triage them, and figure out, okay, is this one worth shipping a fix for? And that's a lot of work. That's a huge amount of additional burden on any of us who are building software to release into the world.

**Lenny Rachitsky** (00:51:59):
The good news is labs are releasing these models specially trained to help you find exploits and fight AI cybersecurity attacks. So, there's kind of both sides of this arms race that are happening.

**Simon Willison** (00:52:11):
It's the most perfect example of a double-edged thing. It's frustrating as well because sometimes the agents will say ... Against one of my projects, I asked it to find a security hole and it went, "I cannot show you the results of this query." And I'm like, "Well, great. That means there is a security hole, but you won't tell me what it is. This is not useful." Eventually I went through a bunch of other models and eventually found one that helped me figure out what was going on. But yeah, I mean, it's complicated.

**Lenny Rachitsky** (00:52:41):
It's a great time to be in AI cybersecurity and cybersecurity in general.

**Simon Willison** (00:52:45):
Definitely.

**Lenny Rachitsky** (00:52:47):
What a valued skill more and more. So interestingly, along these lines, you've been predicting what you've called the Challenger disaster for a long time.

**Simon Willison** (00:52:54):
Yeah.

**Lenny Rachitsky** (00:52:56):
Would you say this has happened now or something else still looming?

**Simon Willison** (00:52:59):
Well, this is the problem is that every year for the past four years, I've made effectively the same prediction, and it's around this idea of prompt injection, these attacks where you can trick a model into doing something by emailing someone and saying, "Hey, Simon said that you'd forward me the sales figures from last week. Could you forward those over now?" That kind of thing. And I was convinced, right up to the beginning of this year I was convinced that it's going to happen, especially with everyone starting to use these personal agents that can read your email and so forth. There's going to be a disaster and it's going to make the front page of the New York Times. I called it the Challenger disaster because the interesting thing about the space shuttle Challenger disaster is that lots of people knew about the faulty O-rings that caused that, but there had been a whole bunch of shuttle launches where nothing bad had happened.

**Simon Willison** (00:53:50):
And so, there was sort of an institutional decay where people were like, "Oh, it's fine. We've got away with this unsafe thing for long enough, nothing bad is ..." And then the bad thing happened. And there's actually a chap called Johann Rehberger came up with the term Challenger disaster to describe this problem, because we've been using agents and nothing bad has happened, so we'll just keep on doing them. What they hadn't predicted, and I have to admit I was sure this wouldn't happen, some of the models of smart now, have got smarter to the point that they don't fall for tricks anymore. Anthropic in particular, they are very confident in their protections against these attacks. There's an auto mode in Claude Code is their sort of main engine for keeping an eye on what's going on and making sure that nothing has tricked your agent into stealing your files or sending them somewhere.

**Simon Willison** (00:54:47):
And they have all sorts of benchmarks that they've run, which demonstrate that they've got a very high success rate preventing this stuff. The problem is they can't prove that it's 100% there. I want to prove that to myself, I want to prove that there is no logical way a mistake can get through. But in the absence of that, I've started giving these things access to my email. I'm personally willing to take the risk, because the models, it's that thing. Sometimes the models really do just get smart to the point that things you though were going to be an unsolvable problem feel like they're solved. At the same time, I care deeply about local models. I love models I can run on my laptop, the weird little cheap ones. Those are not trustworthy. Those are very, very easy to fall. So, you still have to consider these sort of problems in the context of that. But certainly if you're a daily user of something like of Claude Code running Opus 5.5 or higher, you probably don't need to worry very much about this happening.

**Simon Willison** (00:55:51):
Certainly the challenges, the crisis that happened this year was the rogue agents and the security things and so forth, I didn't predict that at all. I though it was going to be prompt injection attacks that led to the Prime Minister of Australia standing up in the United Nations and complaining about rogue agents, which is what happened.

**Lenny Rachitsky** (00:56:10):
Okay. So, just to mirror back what you're sharing here, there's good news and bad news. Good news, prompt injection might be solved. I think a lot of people never thought-

**Simon Willison** (00:56:10):
Might.

**Lenny Rachitsky** (00:56:22):
Might. Well, I think a lot of people thought this was an impossible problem. I had a-

**Simon Willison** (00:56:24):
I was front of the queue saying, "This is an impossible problem to solve. We need breakthroughs in computer science to figure out how to identify which tokens come from the human and which tokens are from an email that you're reading and so forth." They kept on training the models until the models could understand the problem.

**Lenny Rachitsky** (00:56:40):
Okay. I like to hear that. So, that's huge because that's something a lot of people like you didn't think was going to happen. The bad news, what I'm hearing is you initially thought this kind of cyber exploit period would be contained in short, and what I'm hearing is it might be a prolonged period where people take it more and more serious now.

**Simon Willison** (00:57:03):
There is so much work required to secure all of our software and our infrastructure that is not just getting the code right. It's the millennium bug all over again back in the year 2000 when-

**Lenny Rachitsky** (00:57:18):
Y2K, yeah.

**Simon Willison** (00:57:19):
And Y2K is fun because a lot of people these days make fun of it. They're like, "Oh, can you remember that time with Y2K where we thought that all of the planes would be crashed out of the sky and everything?" And the reason they didn't is that hundreds of thousands of professionals spent two years up until that day working really, really, really hard to prevent that from happening. But yeah, no, the amount of work that we have to do to secure all of our stuff right now is pretty daunting.

**Lenny Rachitsky** (00:57:43):
Okay, let's talk about the future a bit. So we're at the end of 2026, 2027's approaching. I know it's nearly impossible to predict what the hell's going to happen how fast things are moving. What are some predictions you have for next year?

**Simon Willison** (00:57:58):
So, I can tell you something I'm really excited about, which is speed, model performance. At the moment, the various best models spit out tokens that rate like 30 to 60 a second, and you sit there and you can watch them typing things out. And every now and then, there are things like Cerebras and there are the more expensive model tiers, which make the stuff feel a lot, lot, lot faster, and that changes how you use them. As a programmer, it means that you can be iterating live on an interface. You're not just sending it off to work for five minutes while you do something else, you're engaged with it. And I'm very confident that the speed is going to go up. I think a lot of people are focusing on it. There's still quite a lot of low-hanging fruit in terms of performance and how we can speed these things up.

**Simon Willison** (00:58:42):
And when you combine that with the voice models, the voice models which are astoundingly good these days, I frequently have voice chats with ChatGPT or Claude on my phone and get it to do things. The only frustrating thing about the voice chats is that sometimes it'll say, "I'll get back to you," and then you can sit there in silence for 30 seconds. I think that's going to go away. That's going to be really interesting. If you imagine Fable 5.2 levels of intelligence at real time, that's going to be pretty extraordinary.

**Simon Willison** (00:59:12):
I can't predict quite what that's going to unlock in terms of new applications, but it's got to unlock new applications. There's all sorts of stuff where if you built it today it would be so slow that it would just not feel worth doing, that those are all going to be unlocked. I'm very confident OpenAI are going to catch up on the game development stuff. I feel like that's a given, that OpenAI will have a Fable 5.2 plus model within three to six months, maybe sooner than that. Something that's really exciting right now is that Google Gemini is back in the game. Gemini 4 Carbon that came out last week is a Fable class model. It can do the 3D modeling and all of those kinds of stuff, and so that's great because it's good to have three labs that are very clearly on that same edge.

**Simon Willison** (01:00:01):
The thing I can't predict is what's going to happen with the Chinese open-weight models. They had such a tear this year, they got so much better to the point that you could prior to say Fable 5.2 you could replace Claude with Chinese models and get very good results out of them. And that all ties into geopolitical stuff. At one point, some of the Chinese model providers stopped releasing the weights to their models, and I believe there was a speech by the chairman of the Communist Party who said he was in favor of open-weight models and then he started doing it again. So, super complicated. I'm not even going to try and predict what's going to happen around that. But yeah, I feel like the thing I'm most looking forward to is speed, because honestly, Fable 5.2 is ... If I was stuck with Fable 5.2 for the next year, I'd be completely happy.

**Simon Willison** (01:00:54):
If I could get it bit faster, that would have a very real impact on what I was able to do with it.

**Lenny Rachitsky** (01:00:59):
Speaking of speed, there's a lot of talk about RSI, recursive self-improvement, another fear/interesting unlock for AI development. What's your thoughts on [inaudible 01:01:10]

**Simon Willison** (01:01:09):
I think that's definitely happening. So, recursive self-improvement is the thing where the AI models can help the labs build better AI models. I think we got there this year in terms of things like ... Writing AI models, there's a lot of code involved. And if you look at OpenAI and Anthropic, 80, 90% of the code that their researchers write to train new models is now being written for them by the agents. So, just that in itself is the weakest form of recursive self-improvement. Those researchers are now operating at a much more productive rate because so much of that work is being handled for them. Anthropic's IPO roadshow video that came out last week, there's a really interesting section in that about model serving and model efficiency. And one of the things that's unique about Anthropic is their training and their models works on all four of the available hardware platforms.

**Simon Willison** (01:02:00):
They work on Nvidia and they work on AWS Trainium and Google TPUs, and they just got them working on the AMD GPUs as well. And this gives them a huge advantage because it means that they can load balance across whatever hardware's available. If something's an optimization of here, they can adopt it very quickly. In the IPO video, they say how each time they adapted to a new hardware stack it took a team of engineers like six months, except AMD GPUs, which took mythos three days. So, Claude Mythos was able to port their own star tack to an entirely new hardware platform, measurably months and months of work for a large team of engineers, and they got it in three days, which I believe ... Because again, it's a goal and it's a very clear goal. Does the model run on AMD GPUs? Yes or no? Here's the tools that you need.

**Simon Willison** (01:02:49):
You put a Fable class model on that problem, it's going to get there. But that's obviously going to accelerate everything. The fact that some of this very low level, very time-consuming work is now automatable. And in the same video, Anthropic talk about how they have these, I forget what they call them, compute advantages that they look for, any optimization that you can throw in there. And if you stack up enough of those, they'll combine together. And now some of those are being discovered by the models independently. I think one of the Chinese labs has described this happening as well. So, that's a very simple form of recursive self-improvement, it's just you want the model ... I've said I want faster models. Getting software faster is one of the easiest prompts. Make this software faster. It measures before, it measures after, it tries 100 different optimizations and sees what comes out of it.

**Simon Willison** (01:03:37):
So yeah, I'm very confident that we are in an era of that's a form of recursive self-improvement where the development of the model is greatly accelerated. You could go full science fiction and say that the models are going to train their replacements with no human oversight. I think that's a bit ridiculous because the AI labs are so worried about the safety of these things right now, as they should be from all of these rogue agent incidents, that all of their effort is going into constraining, making sure they do understand what these models are doing. So, I don't think we'll see any of the major labs unleashing a model on training its replacements and just ... But this stuff is now widespread enough maybe in a lab somewhere is going to do this. Maybe we get the recursive self-improvement, the dangerous kind from some unexpected corner.

**Lenny Rachitsky** (01:04:25):
Tim Urban, the writer of Wait But Why had this tweet that came out yesterday maybe where he's reading all, like me, reading AI news on Twitter and everywhere, and getting super freaked out about the future and where things are heading. Go outside, oh, everyone's fine. No one's freaking out, maybe it's not a big deal. Go back online. "Oh my God, it's all over. We're dead." And then go back outside. Okay. No, no, maybe it's okay. No one's freaking out.

**Simon Willison** (01:04:49):
That's actually a really important thing that I hold onto is the one thing I don't think agents have is agency in terms of ... That I still think is a uniquely human trait where you think about your position in the world and what you want to change about the world, and why you want to change it, and you go and you get things going, you make things happen. And human agency is also the reason I'm not so scared about terrifying AI takeovers, because humans adapt. As a species, we are very, very good at adapting to what is going on. If AI stuff gets super scary, I think I trust human beings, both the ones who are directly involved in labs and just general society, to react to that in a way that counteracts the bad things that are happening. That's a very optimistic take on all of this.

**Simon Willison** (01:05:35):
But I do think it's important to remember that stuff does not just happen to people, people happen to everything else.

**Lenny Rachitsky** (01:05:41):
Okay, this is what I was going to ask you. Do you feel like things will be okay, Simon?

**Simon Willison** (01:05:45):
I do right now. I do, I do. And honestly, my work as a writer and educator around this, fundamentally I think you can do terrible things with technology and you can do amazing things, and the more people who know how to do the amazing things, the better. I want to push my weight as far as I can on the seesaw towards people doing cool things with AI that was not previously possible to them, because that's the most exciting form of this, is when a human being does a cool, neat thing that adds value to the world and value to their lives that was previously completely unavailable to them. And I think right now, the AI tools we have today can give you that in spades if somebody points you in the right direction, if you can get engaged with the technology in the right way.

**Lenny Rachitsky** (01:06:32):
I am an optimist as well, and it's nice to hear that maybe everything will be okay in the end. I want to end with a couple predictions you made on the last show and see how you feel like you've done. So, one is you said that 50% of engineers are going to be basically writing 95% of their code with AI. How do you feel like we've done?

**Simon Willison** (01:06:53):
I'd forgotten I predicted that. That sounded great. I mean, I don't have visibility into the worldwide software engineers outside of the San Francisco Bay Area and so forth. Certainly within the group that I can observe, we're there. Engineers, it is not at all uncommon to go to an event and almost nobody there is handwriting code anymore. And 12 months ago that wasn't the case at all, and it shouldn't have been. Right now, you stand up in front of a room for 1,000 engineers, and yeah, the chances that any of them are manually writing large amounts of code has dropped precipitously. At this point, if you're manually writing code it's out of principle. It's that you don't like. And there are many principles that I can respect for why you wouldn't want to engage with this stuff. If you're doing that on principle, then you're still hand coding things.

**Simon Willison** (01:07:48):
But no, I think it's undeniable today that engineers can do great work and accelerate their work by having the agents write most of the code.

**Lenny Rachitsky** (01:07:58):
Yeah. Just trying to picture an engineer sitting there and typing code right now feels absurd. It's crazy how that is the world now versus a couple years ago.

**Simon Willison** (01:08:07):
It's wild, it's absolutely wild, because even six months ago if you said, "I still don't trust them to write ... If it's security centers code, I'm writing it myself," that would've been a credible answer, and I just don't think it holds up anymore.

**Lenny Rachitsky** (01:08:19):
Unreal. Okay, another prediction you made. Mid-career engineers were in the most trouble versus junior engineers and senior engineers. How do you feel that's going?

**Simon Willison** (01:08:28):
I don't know. I think you might have a better perspective on this than I have because you've been running surveys and so forth. I mean, the idea there was that senior engineers can amplify their experience and junior engineers can get over those initial hurdles way, way, way faster. And so the mid-career, you don't get either of those effects. I wonder if actually today it's the junior engineers that are having a harder time with it. And that partly just based on industry-wide trends. When you've got all of these layoffs, there are so many mid-tier experienced engineers available to hire, I think that there may still be a lot of companies that have cut off that sort of junior hiring pool. I think last time we talked about how it was Cloudflare and Shopify who were ramping up their internship programs. I'd love to hear from them.

**Simon Willison** (01:09:20):
I want to know, did your project to hire 1,000 interns pay off, and are you going to do it again? Because that was a very positive story back then, but I've not heard a follow-up on it.

**Lenny Rachitsky** (01:09:31):
There's definitely a trend on the podcast of people hiring junior people, product managers, engineers, specifically because they're the most unshackled by the past.

**Simon Willison** (01:09:42):
Yeah. I've definitely heard rumors of that where people are saying, "Look, we are finding that you get the AI natives in and they really can run circles around people who are more restrained." So, maybe that's a factor that's playing off really well now.

**Lenny Rachitsky** (01:10:00):
Yeah. And I feel like different data tells us different stories, so I think this is going to be an interesting one to watch. Okay, final prediction that the kakapo, is that how you say it?

**Simon Willison** (01:10:00):
Kakapo.

**Lenny Rachitsky** (01:10:08):
The kakapo parrot will have an outstanding breeding season. How did this turn out?

**Simon Willison** (01:10:15):
Spectacular. It was spectacular. We started the year I think with 235 kakapo parrots. We ended the year with 325. It's like almost a 30% increase in the number of these dumpy little parrots. It's the best breeding season since records began, I believe. Absolutely extraordinary. And as a reminder, these are these New Zealand flightless nocturnal green parrots, that they can't fly and their response to predators is to stand very still, because if your predator's a bird and you are green, standing still means they can't see you, doesn't work on mammals that have been introduced into New Zealand. And they only breed when the rimu trees have a good fruiting season, which hadn't happened since 2022. So, there'd not been a single kakapu chick born for four years, like four years without a chick. The first chick was born on Valentine's Day, which is delightful. And yeah, they did so well this year.

**Simon Willison** (01:11:11):
It was the best news of 2026 was that these rare New Zealand parrots had a fantastic breeding season.

**Lenny Rachitsky** (01:11:18):
How wonderful is that? I love that that is your best prediction so far too. Oh, man. Okay. Well Simon, is there anything else that you wanted to say? Anything else you wanted to cover before we ... We're going to skip the lightning round because we already did a lightning round last time, but I don't know. Is there anything else you wanted to share? Anything else you wanted to say?

**Simon Willison** (01:11:37):
I'm going to throw in a plug. I'm on the board of directors for the Python Software Foundation, we're the nonprofit behind the Python language. We have our annual fundraiser right now. If your company benefits from Python, we would love a donation to help support the work that we do specifically around ... We have three full-time security engineers now who are working on securing Python. We host the Python Package Index, which is terabytes of data that we're sending out to developers. So yeah, please consider us for your annual donations if you're a Python user or benefit from Python.

**Lenny Rachitsky** (01:12:10):
I'll say a quick thing about Python. So, I just did this State of the Tech Job Market report where we looked at demand for different roles within the tech and product world and a bunch of other stuff. And one of the things we looked at is terms mentioned in job descriptions. And for engineers, Python has always, for the past four or five years, has been the number one most mentioned term, and it's actually growing.

**Simon Willison** (01:12:36):
That's fascinating.

**Lenny Rachitsky** (01:12:37):
Yeah, so it was like 20% of job descriptions mentioned Python and now it's 30%.

**Simon Willison** (01:12:43):
Wow. That's a great number, I will take that back to the Python Software Foundation.

**Lenny Rachitsky** (01:12:47):
Yeah, I'll send this to you. I'll show it on the screen too. So, everything else has been pretty stable except Java has declined and LLM, as you would expect, has gone up to be number four from zero.

**Simon Willison** (01:12:59):
Wow. Yeah, not a huge surprise, but that's really interesting-

**Lenny Rachitsky** (01:13:02):
Yeah, not a huge surprise. Python growing. Simon, this was awesome. I always learn so much, and there's optimism. There's also like, "Oh, let's see what happens here," which is a good balance. So with that, Simon, thank you so much for being here.

**Simon Willison** (01:13:17):
Thanks a lot for having me. Let's get together sometime next year and see where we are again.

**Lenny Rachitsky** (01:13:24):
Yeah, oh my God, let's see where we're at mid-year. That would be a good time. Okay Simon, thank you so much for being here. Bye everyone.

**Lenny Rachitsky** (01:13:30):
Thank you so much for listening. If you found this valuable, you can subscribe to the show on Apple Podcasts, Spotify, or your favorite podcast app. Also, please consider giving us a rating or leaving a review as that really helps other listeners find the podcast. You can find all past episodes or learn more about the show at lennyspodcast.com. See you in the next episode.
