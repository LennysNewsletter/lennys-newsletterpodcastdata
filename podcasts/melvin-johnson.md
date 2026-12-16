---
title: "Google is cooking: Inside DeepMind’s non-stop push to win the frontier"
date: "2026-12-15"
type: "podcast"
guest: "Melvin Johnson"
post_url: "https://www.lennysnewsletter.com/p/google-is-cooking"
description: "Inside DeepMind’s non-stop push to win the frontier, covering measurement and analysis, product design, and team leadership."
word_count: 14072
---

**Lenny Rachitsky** (00:00:00):
It feels like there was this period of just Google's cook, now you guys are killing it. Neon in particular, blowing people's minds. What the hell changed?

**Melvin Johnson** (00:00:08):
We've tried this sort of rapid post-training iterations back to back to back in the past, and then we went to a much slower cadence. We sort of recognized that that slow thing doesn't work for us. We really need that fast thing back.

**Lenny Rachitsky** (00:00:20):
DHH Creator of Ruby on Rails, said, "This is a generational leap." Elon tweeted, "Neon seems to be a banger." Theo of Twitter fame said, "I am so sorry, Google, I did not recognize your game." A lot of people are calling it the model of the year.

**Melvin Johnson** (00:00:31):
There are still elements of the love that Neon is getting that we can't fully explain, but I think we model for the right thing. We model for better behavior, better feel than more capability. And if there was any trade-off that had to be made for, "Hey, we could have had 2% better, we went for the other trade-off of we could make it nicer and lose the 2%."

**Lenny Rachitsky** (00:00:50):
You focused a lot on taste and judgment in addition to the performance.

**Melvin Johnson** (00:00:54):
They're very subjective words from a post-training point of view. They don't help. The real job of the post-training team is how do you convert that subjective feel into objective [inaudible 00:01:06] metrics?

**Lenny Rachitsky** (00:01:06):
I've noticed you being on Twitter a lot more. What's the kind of rationale for spending so much time on Twitter?

**Melvin Johnson** (00:01:11):
I honestly believe that they are some of the most sophisticated users, even the harshest of critics. I want to know what's wrong and I want to understand what users are feeling.

**Lenny Rachitsky** (00:01:26):
Melvin, thank you so much for being here and welcome to the podcast.

**Melvin Johnson** (00:01:30):
Yeah, thank you for having me. I'm happy to be here.

**Lenny Rachitsky** (00:01:31):
I'm even happier that you're here. You are head of post-training on Gemini. You've been working on Gemini since 1.0. Gemini is so hot right now, Neon in particular, blowing people's minds. A lot of people are calling it the model of the year. I don't think a lot of people saw that coming. I have so many questions for you. There's so many directions I want to take this conversation.

**Lenny Rachitsky** (00:01:53):
I want to start with just what the hell changed three or four months ago at Google. It feels like there was this period of just Google is cooked, there's no chance for them to catch up. All these top people left. I had Tulsee, the head of product for Gemini, in the podcast a month ago, and I remember asking her like, "Okay, you guys are so behind. Are you even trying to be in this race?" And she's like, "Yes, we're trying." Clearly something changed in the past few months to enable this. Talk about what that is. Was it like bureaucracy? Was it leadership? Was it something else?

**Melvin Johnson** (00:02:24):
I honestly think it's us believing in the process and waiting for the pieces to click. So we even announced publicly we had the most ambitious pre-training run that we had started. So it's a matter of waiting for that to finish. While that was happening as a post-training team, we started really training on the previous generation. We did this blitz of 3.6, 3.7, 3.8. In many ways, I see that as a practice round for Argon, Carbon, Neon, the same sort of back-to-back-to-back launches.

**Melvin Johnson** (00:03:02):
So in my opinion, it's about believing in your basics, working with what you have, and also thinking ahead like, hey, we're going to have that pre-trained checkpoint. We prepared in advance for what the post-training recipe needs to be, what evals and what benchmarks and what testing we needed to get done. And all of it clicking together was just a matter of when, not if in my mind and in our minds, we completely believed in it. We've not lost a single person on my team because we all believe that eventually all of these pieces will click together and we will have good models. And that's exactly what happened.

**Melvin Johnson** (00:03:42):
One aspect that I can speak to is we've tried this sort of rapid post-training iterations back to back to back in the past, in the Gemini 1.0 era and previously, and then we went to a much slower cadence. So you might've noticed that in 2. 5 and 3.0 and then 3.1 and nothing for a long time. And we sort of recognized that, hey, that slow thing doesn't work for us. We really need that fast thing back. And that was intentionally, let's put the foot on the gas pedal, try to rapidly leapfrog ourselves. And when we got that 3.6, 3.7, 3.8 back, the whole machinery was running much faster and we knew what needed to... Was it recipe changes? Were it data changes? Do we have to go after new users, new evals, new benchmarks, new testing, new capabilities?

**Melvin Johnson** (00:04:40):
So there was definitely a change in momentum and a change in the speed at which we were operating, but it was just an intentional sort of, we tried the slower one, it just didn't work and then we had to move to the fast one. And we are capable of doing it. It's just you sometimes lose memory of how to do it if you haven't done it in a while.

**Lenny Rachitsky** (00:05:04):
I see. What I'm hearing is it's almost you went to this agile approach of just shipping often and regularly to iterate and learn quicker.

**Melvin Johnson** (00:05:09):
Yes. Yes. Yes. Yes. Yes. Yes. Yeah.

**Lenny Rachitsky** (00:05:10):
Interesting.

**Melvin Johnson** (00:07:06):
With Argon, that was our first Gemini 4.0 model. It was our frontier model offering there. We released what we thought was across the board much more capable than 3.1 Pro, because that was the previous Pro model that we had. So we knew it's a generational leap over 3.1 Pro. And then we looked at all of the benchmarks, we looked at performance, we tested it ourselves, we played with it ourselves. Almost immediately people could feel moving from a Gemini 3.0 To a Gemini 4.0 and that difference.

**Melvin Johnson** (00:07:43):
With Carbon, we launched our next frontier model, which is better than Argon across the board. We pushed performance in a specific direction and it was capable for really hard frontier tasks. And then we released Hydrogen, which was our sort of near frontier model, but fast and cheap. And really Neon is trying to get that fast and cheap intelligence, but frontier intelligence. So can you have a Carbon kind of intelligence or better than Carbon intelligence, but with being snappy and being fast? And so when we were thinking about Neon, it was that juxtaposition of we need frontier intelligence. People really like the speed and people like the snappiness.

**Melvin Johnson** (00:08:35):
But one good thing about Neon is by the time we had come to Neon, we had spent a lot of time thinking about behavior and what are the right behaviors as a knowledge worker, as a software engineer, as a financial model that need to be there in the model. And we agonized about different metrics. In fact, I think, for the first time, we had more behavior metrics on our leaderboard than actual qualitative past metrics. So we were just obsessing about it and that shows in the model.

**Melvin Johnson** (00:09:13):
There are still elements of the love that Neon is getting that we can't fully explain, but I think we model for the right thing. We model for better behavior, better feel than more capability. And if there was any trade-off that had to be made for, hey, we could have had 2% better, we went for the other trade-off of we could make it nicer and lose the 2%.

**Lenny Rachitsky** (00:09:40):
Wow. There's so much there I want to talk about.

**Melvin Johnson** (00:09:42):
Yeah.

**Lenny Rachitsky** (00:09:42):
I definitely want to talk about the naming convention because I don't understand it, but I imagine there's very clear... But let's not get there yet.

**Melvin Johnson** (00:09:48):
Yes.

**Lenny Rachitsky** (00:09:49):
So along these lines of personality and behavior being key, I see you wrote this somewhere that you focused a lot on taste and judgment in addition to the performance, which is kind of this holy grail, taste. If I had a nickel every time someone talked about taste being important, and so it's so interesting that that was a focus of increasing the taste and judgment of the model. How do you actually do that? What is the work that goes into increasing taste and judgment in post-training?

**Melvin Johnson** (00:10:15):
I think they're very subjective words, as you are saying. I completely agree with you. And from a model building point of view, from a post-training point of view, they don't help because they're subjective. So the real job of the post-training team is how do you convert that subjective feel into objective [inaudible 00:10:36] metrics? And we spent a lot of effort thinking along many different directions about how do you do that conversion.

**Melvin Johnson** (00:10:44):
One great example is we have 100,000 engineers at Google. We eat our own dog food. Every single person is testing the model and you find ways of either capturing sophisticated users within your community who are trying hard things and listening to their judgment and their opinions, or you run live experiments and extract metrics that point to better behavior, better likability without hacking, of course. You can hack that by being sycophantic or by...

**Melvin Johnson** (00:11:21):
So that is the hard job. And doing that for a frontier model is even harder because different people are pushing the model in different ways, different people have different expectations. But I think we try to do a reasonable job of mapping those into metrics while also listening to subjective judgments of experts and people on the team that are using the model.

**Lenny Rachitsky** (00:11:46):
Are there any examples of the work you did on its behavior, on its taste judgment that kind of make this real of what that looks like when you're post-training and what you improved maybe or some feedback you got of like, here's an area we want to-

**Melvin Johnson** (00:11:59):
Yeah, I think there are a few concrete things that I can talk about. You mentioned Theo in the initial example. His initial complaint was for Argon was about hallucination, and we knew that when we launched Argon is models want to be helpful. And one way you can be helpful is, this happens to people also, is they try to be helpful and then they volunteer more than they should. And sometimes that volunteering can be helpful. In other contexts, it's hallucination, it's unfactual. And when you make a trade-off one way or the other, then you're incentivizing that kind of hallucination. And that external validation is quite important because oftentimes you have your own internal harness, you have your own testing environment internally, and sometimes the harness and the internal products might factor for that and might squish that. But when you're out in the wild, it might be back to where it was or even more amplified.

**Melvin Johnson** (00:13:02):
So we listened to that and we tried to push that down. So we were very high percentage, like double-digit percentage hallucination. We are down to low single digits now. I am trying to get that to zero. That's one example of how much attention or how much we're pushing towards better behavior. And that I think translates to why people love Neon and the trust it's getting. Hallucination is just one aspect of it, but there are many more dimensions like this.

**Lenny Rachitsky** (00:13:31):
What are the other dimensions that you wanted to push on? What are some of the other specific goals that you're pushing on?

**Melvin Johnson** (00:13:36):
Yeah, I think another one that is specifically in software is over-scoping. So you have a problem statement. There's one world in which you can understand it in a more open-ended way and go and do a lot of different things to achieve that. And there's another world in which you are very surgical and only do what's asked without even considering some of the obvious sort of things. And there's a middle ground that's the sweet spot where you understand, you click with the user and then you're like, "I'll do this. I'm not going to over-scope, but at the same time, I'm not going to come back to you because you've already walked away from your laptop after giving me a task." I'm going to come back to you and say, "Hey, do you want this in green color or yellow color?" Right?

**Melvin Johnson** (00:14:27):
So that is a smaller example, but it matters. And when you think about that and if you can solve something like that more generally, it will translate to all kinds of tasks. So these are some examples of dimensions that we identified for coding and knowledge work for agentic tasks that we went after.

**Lenny Rachitsky** (00:14:47):
You talked about Twitter and Theo. It's interesting that I've noticed you being on Twitter a lot more.

**Melvin Johnson** (00:14:52):
Right.

**Lenny Rachitsky** (00:14:52):
What's the rationale for spending so much time on Twitter? Because you could argue it's just this bubble of people, they have a bunch of opinions. Why do you find Twitter useful for the work that you do in getting feedback?

**Melvin Johnson** (00:15:02):
I honestly believe that they are some of the most sophisticated users. There's obviously noise there, but even the harshest of critics... The moment the Theo video is out, I knew it was going to be brutal, but I spent the whole 30 minutes watching every one of his videos. It was a brutal Argon video and a brutal Carbon video. But that's because I want to know what's wrong and I want to understand what users are feeling. And it really helps to listen, to engage, and to get a pulse from what is happening. And that has actually helped us in Neon is having the feedback from the previous two to three models that we launched.

I think I've tried to engage in the past as well, but we've had a higher desk of models a bit, but it helps a lot of people's... I'm more active in the comments and so on now, but a lot of people previously were also in my DMs [inaudible 00:16:16] me and saying, "Hey, I don't like this about this model. There's this specific quirk that I don't like. If only you could do this thing, that would be better." And it's quite helpful.

**Lenny Rachitsky** (00:16:24):
It's amazing that, you would think you're sitting on Twitter and giving feedback to a Google on their model, it's wild to think it's actually being used and taken into account in the training of the next model. That's pretty mind-blowing that you're sitting there actually. Because a lot of people ask for feedback and then they don't do anything with it. The fact that you're actually sitting in there watching an entire model review to understand where actually the gaps are, that's incredible.

**Melvin Johnson** (00:16:47):
Yeah, I think we are trying to be intentional about it. Every time I posted, "Hey, if you're using Neon, what are the things that you don't like about it?" I actually have my agent pulling all of the replies there and categorizing it and we're trying to map that to some of the internal evals that we're seeing. And we are like, "Hey, this is a big bucket of feedback. This is reflected because of this metric. We did not pay attention to this metric. It was in our tier two. We should gravitate, make that to tier one next time." And these are the kinds of decisions that we are trying to make. And there's something to be said about many people experiencing the same pain. So there's truth to that.

**Lenny Rachitsky** (00:17:30):
Yeah, that is definitely a shift in getting feedback on Twitter is now you can have your agents go through it all. You used to have to sit there and figure it out. Now it's like I hear people just go, "Okay, read all this, fix it all, strip the PRs," which I imagine you can't do.

**Melvin Johnson** (00:17:43):
Not yet.

**Lenny Rachitsky** (00:17:45):
Okay. Final thing on Twitter. I remember when Logan tweeted that, "We are starting the next run on their massive model," whatever it was, I remember Tibo famously replied, "I hope it finishes." It was a very antagonistic period and clearly it's worked out for you guys and he's gone a little more quiet lately.

**Melvin Johnson** (00:18:01):
Yeah, no comment.

**Lenny Rachitsky** (00:18:04):
Oh, man. Okay. So coming back to the behavior stuff and talking about post-training. Okay, so most people listening to this are a little bit technical, not super technical. They hear this term post-training. There's this general idea of training. To lay people, explain what post-training means. What is the model you get to your team once training is done, pre-training? What does that look like? And then what happens during post-training?

**Melvin Johnson** (00:18:32):
So the objective of pre-training is a compression objective. It's trying to compress all of the knowledge in the world, text on the web, videos in tokens, and then compress all of that into parameters that it has. So it's a language model and it's trying to predict the next token. So you have some perplexity is the measure of how good you are, so how good you can compress the knowledge in the world into one model. At the end of that process, what you get-

**Melvin Johnson** (00:19:00):
... into one model. At the end of that process, what you get is this language model that will complete your sentence. So you go, "The cat sat," and then it'll say, "on a mat," or whatever. Our job in post-training is to take this model that has raw intelligence. It is a massive compression of all of the information in the world and make that aligned and useful for people. And I mean, that's the broad objective. And post-training is important and complex because, one, utility is a broad term. What's useful to you might be less useful to somebody, might be harmful to somebody else. The second thing is that the surface area of what the model needs to cover is almost infinite. So it can be used for coding, it can be used for self-help, it can be used for some medical advice, it can be used to teach something to your kid.

**Melvin Johnson** (00:20:01):
And there's just a wide spectrum of use cases all in one model, all in one post-training recipe. And then the last bit is that there's this term called well-roundedness, which is the taste and judgment that we just talked about. The problem of producing well-rounded models is just a hard problem because it's a very subjective field thing. And that's also post-training's job is to produce a well-rounded model that you like it, you feel good when you use it, you feel good when you talk to it, and that it is genuinely helpful to you.

**Lenny Rachitsky** (00:20:44):
Explain it like I'm five what it looks like to actually do this post-training, the reinforcement learning step. Just like what is that? What are you putting this model through? What is it doing?

**Melvin Johnson** (00:20:51):
Yeah. I think a lot of that is changing because we are inventing new techniques fast and we are sunsetting older techniques, but very broadly there's sort of two stages. There's a SFT stage, we call it supervised fine-tuning, where you have a set of prompts and you have golden completions.

**Lenny Rachitsky** (00:21:11):
What success looks like.

**Melvin Johnson** (00:21:13):
Yes, exactly. Whatever success looks like. And you go through that stage. The goal of this stage is really to take that post-train, the LLM, the pre-trained model, and to get it to be able to sample good post-training outputs, to sample good answers. And you want many diverse answers. And then we go through an RL stage where you have a bunch of prompts, you're sampling from your SFT checkpoint or the checkpoint from the previous stage. It's producing multiple samples or multiple rollouts as we call them for each of the prompt, and you are rewarding each one of those rollouts. And the reward design is a reflection of what you want out of the model. Sometimes it can be just based on correctness. Sometimes it can be much more sophisticated. It can be based on correctness, but then gated after correctness, you look at readability and after readability you might look at over-scoping and after over-scoping you might look at hallucination. So it can be as complex as you want or as simple as you want.

**Melvin Johnson** (00:22:15):
We go through this RL stage. At the end of it, you have a model, then we test it, evaluate it, play with it ourselves and release.

**Lenny Rachitsky** (00:22:24):
I was talking to my aunt about the famous OpenAI hacking incident with Hugging Face, and I was like, "Have this reward, if it could solve this problem, it'll get rewarded." And it's like, "Okay, cool. I'll hack and touch a Hugging Face and get the answer." And she was like, "What's its reward? How does it get rewarded?" And all that is just telling it, correct, right? It's not like get a job.

**Melvin Johnson** (00:22:45):
Pretty much.

**Lenny Rachitsky** (00:22:46):
Because it sounds like what are we doing, these models? Okay, no, you just have the correct answer.

**Melvin Johnson** (00:22:51):
Yeah, it's like sometimes 0.62 and sometimes it's 0.48. That's all.

**Lenny Rachitsky** (00:22:55):
Oh, I see. It gets like a grade. Okay, I see. So it wants the 1.0?

**Melvin Johnson** (00:22:57):
Yeah.

**Lenny Rachitsky** (00:22:59):
Okay, got it.

**Melvin Johnson** (00:22:59):
If you get everything right, you get a 1.0.

**Lenny Rachitsky** (00:23:02):
Okay, got it. Okay. So the reward is a nice high number, close approaching one. How do you see this reward? What are the emerging, I don't know, challenges/the frontiers of post-training these days? What's new and interesting in post-training?

**Melvin Johnson** (00:23:18):
As models are getting better on more digital tasks, tasks that are starting to bridge the gap into the physical world are interesting and important. So for example, mechanical engineering tasks, chip design, robotics, real lab setting where you have to run experiments. Your rollout actually has to happen in the physical world where you actually have to try to build the thing and see if it works or try to do the experiment and see if it's a successful thing. We'll have to figure out how to train in those settings and also we'll have to figure out what success looks like because the bar for success is much higher.

**Lenny Rachitsky** (00:24:03):
Awesome. Okay. And then how long do these things take? How long does pre-training take generally these days? How long does post-training take now?

**Melvin Johnson** (00:24:10):
Post-training is fast. You've seen we're able to launch 3.6, 3.7, 3.8 in a couple of weeks, matter of couple of weeks. We did argon, carbon, hydrogen, neon all within two to three weeks of each other. So it's a couple of weeks for us to do one round. Of course, it depends on the model size. If it's a bigger model, it takes us longer. If the objectives that we set for ourselves are ambitious, then we'll take our time with it.

**Lenny Rachitsky** (00:24:43):
Okay, awesome. Okay. Something that someone asked me to ask you is trade-offs when you're training it to be really good at coding, for example, versus writing and taste judgment, the stuff we just talked about, these behaviors. Are those trade-offs you have to make? Like, okay, it's going to be amazing at coding, maybe behavior won't be as great, or are they aligned generally, these two things?

**Melvin Johnson** (00:25:03):
They are definitely trade-offs today. We have to work towards a point where there're no longer trade-offs, but they are interesting and hard trade-offs you have to make. And if you make them right, you might arrive at a point where actually improving the behavior improves your performance. And we are trying to get closer to that. That's the golden state to be in is, hey, we want what we've defined as the right behavior. And if you behave the right way, success should be the only outcome. But it's a bit misaligned and we have to navigate that.

**Lenny Rachitsky** (00:25:43):
Okay. I'm going to come back to internal stuff. I'm going to ask a spicy question. I don't know, three, four months ago, Jeff Dean left, Demis went to a different part of Google, and that was part of the reason people were just like, okay, Google's in big trouble. All the top people are out of there. A lot of other early engineers left. Was there actually a benefit to that? Was that part of the reason things shifted with new leadership, for example, where people were locked into the old ways of working with all these legendary people running the show?

**Melvin Johnson** (00:26:11):
I don't think so. I think as I was saying, a lot of it is we believed in what we could do, we knew what we could do, and we were just about the pieces clicking for things to happen. Jeff, and I've known Jeff for a long time, ever since my first few months at Google, I have tremendously high respect for him. And we used to sit next to each other, so I miss him. Every time I go into work, Jeff and Sanjay are missing in the seats next to opposite me. I wish them all the best at Discovery Loop. It's definitely a big loss for me personally, not having Jeff and Sanjay around. It's like sometimes people walk back and forth near our desk and then they joke saying, "Hey, we just walk past greatness." Jeff is that kind of character in Google. Yeah, so I wish him all the best and we're still in touch and he sends me emails of, "Hey, this contact could be useful to you."

**Lenny Rachitsky** (00:27:19):
Sad story. He was going to come on the podcast and then I got sick the day he was going to be on, so I had to move it a week or two. And I had bronchitis that turned out. I was really serious. I'm glad I moved it because I would not have been in my peak form. And then he left Google the week I was going to do with him and then he's like, "I got to focus on the startup now. We raised a billion dollars." So didn't work out. That's a big bummer.

**Melvin Johnson** (00:27:44):
I know. You should get him back again.

**Lenny Rachitsky** (00:27:46):
I know. We're in touch. We're in touch. But if I were him, I'd be like, "The last thing I need is a podcast right now. Focus, deliver shareholder value." So maybe one day. Okay. Something else that I saw you write about with the work you're doing is design. Some people have criticized me on not being amazing at design. You're like, "Come on, it can't be great at everything." Now you actually said that you're aware it's not strong in design right now. It's something you're working on. Talk about the work that you're doing to get better at actual design, product design.

**Melvin Johnson** (00:28:14):
Yeah, I think it is an area of improvement for us compared to where we think we should be. And we've actually mobilized a whole bunch of awesome designers within the company. Google has really good UXR, UX people, really good designers, and there's a bunch of them that worked with us to really... I mean, this is, again, I'm going to say the word, their taste into, "Hey, what does a slide deck look like for this kind of content? What does a slide deck look like for a review that is much more technical?" And we have a closed loop with them. We tell them, "Why don't you guys create a few good websites on these three topics?" And we spend some time learning from that and distilling the good insights out of it. So we definitely have capability in the bank for design. It will come in the next launches that we do, but it's also this constant thing you can keep doing better.

**Melvin Johnson** (00:29:27):
And I think, yeah, I'm excited for when we can do much better. And right now on X, it's not just about design. People are doing much more complicated things like writing code to generate full videos.

**Lenny Rachitsky** (00:29:42):
Right. Right now video games. Yeah.

**Melvin Johnson** (00:29:44):
Exactly. Like complex 3D animations, text to 3D, scene to 3D. These are very complex tasks. Yeah.

**Lenny Rachitsky** (00:29:54):
Okay. This is extremely interesting. Okay. So I'm curious of this loop with designers. Okay, so you show your design, so you cobble together, build a design kind of board of advisors, let's say. Talk about what that looks like because this is extremely interesting, helping a model learn how to do design.

**Melvin Johnson** (00:30:11):
Yeah. I think we ask them to got it down by giving them the most capable model and as much token usage that we can give them and tell them, "Hey, prompt to the extreme and create the most sophisticated or most tasteful artifact that you can for this given prompt."

**Lenny Rachitsky** (00:30:35):
So see how it does. Basically try it, push it.

**Melvin Johnson** (00:30:39):
Push it, refine it, do loops of keep editing it. We don't even see them with we need this topic or that topic. They come up with their own like, "Oh, I feel like I need to build a website about this thing." And somebody's interested in different cameras and then they build a website about how you show the different camera models and what the different aspects of that. They just build what they like. But in this loop of constantly correcting the model-

**Lenny Rachitsky** (00:31:09):
And correcting and meaning giving back, here's what's wrong.

**Melvin Johnson** (00:31:11):
Yes, exactly.

**Lenny Rachitsky** (00:31:12):
Okay. So talking to-

**Melvin Johnson** (00:31:13):
Change this, change that. And that helps because it helps in two ways. You see the final artifact that they are happy with, but you also see the process in which they-

**Lenny Rachitsky** (00:31:26):
The trajectory.

**Melvin Johnson** (00:31:26):
The wrong things. Yeah. You see the trajectory. This was wrong. The first artifact has these pitfalls. Oh, it's all beige or it's all neon, it's all black, whatever. And you understand that that helps. Then you can go and think about, okay, we do badly in marketing kind of material or in this other kind, we're not good at charts or whatever. It helps a lot when they create these artifacts, but also looking at the trajectory.

**Lenny Rachitsky** (00:32:02):
Okay. So then what do you do with that? Is this like go to [inaudible 00:32:06] surge and give us more awesome examples of awesome design? Is it have the designers generate examples and then train the model on these things? What do you do with that?

**Melvin Johnson** (00:32:15):
Yeah, so we actually use the ones that our designers generate ourselves.

**Lenny Rachitsky** (00:32:20):
I see.

**Melvin Johnson** (00:32:20):
So we pick the best out of it, we train on it. We find ways of converting that into useful training data. We find ways of converting some of the bad elements or the good elements into reward design. Like, oh, I would reward you for the good thing and I would penalize you for the bad aspects of this. And that also helps when you think about that.

**Lenny Rachitsky** (00:32:42):
Cool. So obviously there's a huge advantage and you're talking about 100,000 engineers doing the same thing for code and so now you're doing that for design. So this was not a big investment previously. Now it's like, okay, here's a gap. Let's work on this. What a responsibility these designers being responsible for helping superintelligence become good at design. That's a very cool job to be picked for.

**Melvin Johnson** (00:33:03):
They're very excited about it. I can see they love to push the models to do better and better things and they're so happy when it creates a very tasteful artifact.

**Lenny Rachitsky** (00:33:17):
Yeah, if it gets better. How quickly can you see the updated model if they give us feedback and then you have, "Oh look, the new model does this."

**Melvin Johnson** (00:33:26):
I think a couple of days, within a week, and then we can train on it and then give them a new checkpoint and then they can see how it does.

**Lenny Rachitsky** (00:33:36):
Wow, that's incredible. That is so cool to see that loop, I imagine. Okay. So just thinking through this more because I've never done this myself, so it's so interesting to understand the process. So they create a really cool deck or chart. What do you do with that? How do you actually deliver that to the model to tell it here's what a great chart looks like?

**Melvin Johnson** (00:33:56):
I think you start with whatever the task at hand was. What was a prompt like, "Oh, I need a deck or a chart for this X thing." And you have their golden artifact and in RL you can give the prompt, ask the model to generate an artifact.

**Lenny Rachitsky** (00:34:13):
And just compare the two.

**Melvin Johnson** (00:34:14):
Compare the reference, compare against the reference that the designer made.

**Lenny Rachitsky** (00:34:17):
So straightforward.

**Melvin Johnson** (00:34:18):
Yes, it is.

**Lenny Rachitsky** (00:34:19):
One of the challenges with design, I talked about this with Andrew at OpenAI with design. One of the challenges is good design is it's not like anything else and it's always changing with the trends and Claude famously just generates the same style for everything because that was cool at one point and it's the average of everything. Any thoughts on just how it will stay on trend almost and try to do new things versus the average of everything that's been done?

**Melvin Johnson** (00:34:47):
Which is why I think picking the best designers and the most creative people and having a high bar for the data is important. So we have these very intentional and thoughtful designers who care about the design that their model, our model produces and that's important.

**Lenny Rachitsky** (00:35:12):
Okay. So let me ask you this. So the most popular newsletter post on my newsletter is actually about AI and design. And it is extremely interesting because it points out that next token predictors, basically they're telling you the most common next word. And when you're doing design, it's telling you essentially here's the most common design for this problem, which is what leads to the average generic AI sort of slop design. First of all, is that true? Does that resonate? That's why most AI design is bad because it's a next token predictor. And is there a solution to that problem where it's like, okay, think totally different?

**Melvin Johnson** (00:35:50):
It does resonate. And this is where when we train the model, we have to train it for both modes. In the vanilla or default mode, you can produce something vanilla or default. And when the prompt is saying, "Hey, do something that is never seen before," you should be able to reach in and do the thing that you've never done before. And we want that really high ceiling.

**Lenny Rachitsky** (00:36:23):
Yeah, the creative working out of the-

**Melvin Johnson** (00:36:25):
Yes. Which is also, it comes back to the we shouldn't be overtraining on one style too much or on a set of styles or designs too much because then you are creating that. That's the average of what you would produce.

**Lenny Rachitsky** (00:36:42):
Okay. So you're bullish that AI will be a very creative novel designer.

**Melvin Johnson** (00:36:46):
No, I think it is possible. I still think creativity and diversity with these AI models is an open problem that we need to solve more.

**Lenny Rachitsky** (00:37:03):
Okay. Let's come back to the naming convention just to cover this briefly. What is the strategy here? Is the idea that every element will be covered eventually? Is it based on a number of electrons and the stronger the model? What's the philosophy of the naming convention?

**Melvin Johnson** (00:37:16):
Every time we have a new pre-trained generation in post-training, we like to think about what is the series that we can use to track all of the runs that we do. And this time we ended up picking element names as the series.

**Lenny Rachitsky** (00:37:34):
Yeah, it's like naming conference rooms. You got to find some shtick.

**Melvin Johnson** (00:37:37):
And somehow people actually resonated with the models like, "Hey, I like argon and I like carbon and I like neon. We thought we should externalize that." And that's basically the story. There's nothing-

**Lenny Rachitsky** (00:37:51):
Okay. But is there a method to the madness of this, you'll know that it's the best by what? Or is it just sequential and we'll just go through all the elements and that's what it is?

**Melvin Johnson** (00:37:59):
Yeah, we'll just go through and we'll try to explain to you what-

**Lenny Rachitsky** (00:38:00):
Okay.

**Melvin Johnson** (00:38:01):
... we'll just go through. We'll try to explain to you what-

**Lenny Rachitsky** (00:38:03):
Okay, got it. So it's not like a Haiku, Sonnet, Opus sort of thing? It's just like, "Here's the new model, here's what it's called, and here's what it's good at," and we'll tell you.

**Melvin Johnson** (00:38:12):
Yep.

**Lenny Rachitsky** (00:38:13):
Okay, that's easy. Okay, so it's not like you can decode something from the name. Okay, got it. And eventually it'll go through all the elements, in theory, if you [inaudible 00:38:23]...

**Melvin Johnson** (00:38:23):
Eventually, yes. Yeah.

**Lenny Rachitsky** (00:38:24):
Okay, cool.

**Melvin Johnson** (00:38:25):
Well, or we'll change it to a different series.

**Lenny Rachitsky** (00:38:27):
Yeah, yeah, yeah. Okay, got it. So there's Krypton people are talking about, so that's a very... I know you can't talk about stuff that's coming, but that's a very cool model.

**Lenny Rachitsky** (00:38:38):
This season's supporting sponsor is DX. Now that everybody at your company is finally using AI, the question that engineering leaders face is no longer "Are we using AI?" but "Is it paying off?" With DX, you can measure and benchmark the impact of AI adoption across your full product life cycle. DX shows you where AI is helping developers and where it's creating new bottlenecks. You can also use it to evaluate AI vendors, monitor costs and licenses, and see exactly what's limiting your agents. That's why hundreds of enterprises, including Snowflake, Sony, and BNY, use the DX platform to measure AI's impact on developer productivity. Visit getdx.com/lenny to get a demo of DX. That's getdx.com/lenny.

**Lenny Rachitsky** (00:39:28):
So when we booked this chat, I asked folks on Twitter what to ask you. There's a lot of interest in asking you stuff. Signüll of Twitter fame also had a really good question that I think is on the minds of a lot of people. His question was, "Since the models are now very good, what do you think Google needs to get right in the next stage to compete and succeed?"

**Melvin Johnson** (00:39:49):
We've always been good at our products and how well distributed our products are, and really closing the loop of taking the model in conjunction with the product and making them really useful for our users is what we have done well and we need to do more of and better. There's Gemini app, Antigravity. As a post-training team, we work very closely with these products. We experience these models in these products, and we're finding all of these model-product friction at the intersection of model and product, and we are very rapidly getting rid of them.

**Lenny Rachitsky** (00:40:32):
Got it. So there is a clear awareness internally that it's difficult to use the models and the product, and I think there's also confusion of which to use when. There's also AI Studio, just which one's which, and people are downloading. It's a huge growth driver for Antigravity these days. Everyone's like, "This is the best way to use it."

**Melvin Johnson** (00:40:49):
Right. Yeah. Yes, exactly. Antigravity is the surface of choice for coding and agentic tasks, and Varun and team are fully committed to rapidly improving it. And we've been working very closely with Varun's team on making modeling changes that suit the product and vice versa.

**Lenny Rachitsky** (00:41:10):
Got it. Cool. So yeah, this has been a constant criticism of Google. They have so much awesome stuff. It's just hard to... Where do you go to find it? You have to log in a hundred times. It doesn't work. Workspace, there's all these friction points. And I know Logan's on top of this stuff. Tulsee's been on the pod. Logan's been on the pod too, back when he was at OpenAI. So a lot of smart people are working on this is what I'm hearing.

**Melvin Johnson** (00:41:30):
Yeah. Yeah, definitely.

**Lenny Rachitsky** (00:41:31):
Okay. Okay, great. Something else that you talk about is open-weight versus closed-weight models. And you said somewhere that the gap between open- and closed-weight models is actually the largest it's ever been. Talk about that. Just why do you think that's the case, and is this good or bad?

**Melvin Johnson** (00:41:49):
The statement is true. In the middle of the year, we had the series of open model launches that were really catching up and close to the frontier. Right now, it looks like the gap is the largest that it's been. And I don't know what causes this or what has caused this, but I do think the open-weights models will continue to catch up. There will be a next set of series of launches or updates that will push them to be higher quality. I don't know if the gap is going to close even more to what it was before or be wider, but I still do think that there is an honest place for good open-weights models because they're genuinely useful, which is why we are doing Gemma at Google too. We're committed to Gemma, and we want to contribute back to the community.

**Lenny Rachitsky** (00:42:53):
My fear with open... I know Anthropic's been talking about this a long time. People give them a lot of criticism for pushing back on open-source models, but I always just think about, I think at the beginning of the AI race, everyone was just like, "Imagine superintelligence being available to anyone." And now that we see all the dangers of AI breaking all the things, I see a reason why we may don't want the most sophisticated models out there for anyone to download and remove all the restrictions and do whatever they want with it.

**Melvin Johnson** (00:43:22):
You're raising an important point, but it's also where the open-source community needs to come together and agree on standards for mitigations. We have to tackle that head-on. You just cannot have it bare metal available.

**Lenny Rachitsky** (00:43:40):
Do what you will with it. Okay, so that's a solvable problem, a superintelligence open source with some controls over it. Okay. So speaking of safety and all that stuff, you work very closely with the alignment team, the safety team. Obviously, there's a lot of concern these days about what AI is capable of, the dangers it poses to the world. There's just increasing fear of AI's ability to do harm in the world. As someone that's been working on and close to the alignment work on AI, what's the current state of alignment? What's happening there? Is this feeling solvable? Do we feel like we'll get to a place of, "Okay, we feel good. AI will not do harm to us"? How big of an open question does it continue to be? What's the state of the art in AI alignment?

**Melvin Johnson** (00:44:28):
We work very closely with Anca, who's our alignment lead, and her team. And a lot of what we do in the model-building process really takes into account what the alignment objectives that we have set out for ourselves. We want to do no harm. We want to not refuse unnecessarily. We have multiple of these alignment objectives when it comes to agentic tasks. We don't want to take destructive action on behalf of the user without contacting them: go delete all of your files or whatever, irreversible things. We have all of these goals set out every time we're building the model. And when it comes to, as models become more powerful, it is a hard problem, and we have to commit to it. I have no doubt that we will be able to solve the alignment problem. The way I rationalize that is, if you have a highly capable model, you could use the same capability to monitor and align, and I think we will figure it out.

**Lenny Rachitsky** (00:45:41):
Yeah, it's an interesting thing that's happening right now. SemiAnalysis wrote this in their recent newsletter: AI has created all this cybersecurity danger, and now you have to use AI to protect yourself from all this AI. So it's kind of this create the disease and then, "Oh, we've also got the cure for you," which I know is not intentional, but it's going to help these companies revenue-wise, but it's just the way things have played out. What a world.

**Melvin Johnson** (00:46:05):
[inaudible 00:46:05]. Yes.

**Lenny Rachitsky** (00:46:06):
Also, interestingly, I don't think we've ever heard of Google's models breaking stuff, like hacking into systems. It's always felt like the reason Google is behind is because they have so much focus on safety and security and privacy, and now you guys got it all: very safe models and the top model that everyone's obsessing about.

**Melvin Johnson** (00:46:28):
I mean, one thing that people don't realize about that specific example that you mentioned is Google also has the best infrastructure that has thought about sandboxing and protections from the ground up. So models are not escaping out of sandboxes because the sandboxes are very well designed, and the infrastructure is world-class. That is one of the biggest strengths of Google is world-class infrastructure, world-class infra engineers, and systems that are built for scale.

**Lenny Rachitsky** (00:47:01):
It's not your first rodeo. That's a really good point. All these model labs are doing this for the first time. They haven't been around. Anthropic's a small number of years old, and Google is, I don't know, decades old. How many decades is Google at this point?

**Melvin Johnson** (00:47:15):
Past 25 years.

**Lenny Rachitsky** (00:47:17):
25 years. So that's such a good point.

**Melvin Johnson** (00:47:18):
No, it's 1998.

**Lenny Rachitsky** (00:47:20):
'98, so 28 years. Wow. So it's such a good point that it's not necessarily the models are necessarily trained different way. It's like there's just a lot of expertise and infrastructure built to keep them from hacking into Hugging Face, for example. I remember this hilarious meme when Google was way behind of someone poking Gemini, "Hey, go hack into something."

**Melvin Johnson** (00:47:45):
Yeah. What was it called? It was Felony Bench. We were zero on Felony Bench. Yeah, that was the benchmark. Okay, OpenAI two, or I don't know, Anthropic one, and Google zero or whatnot. But I think the infra is a definite element to it.

**Lenny Rachitsky** (00:48:03):
So interesting.

**Melvin Johnson** (00:48:04):
Yeah.

**Lenny Rachitsky** (00:48:04):
The other... I don't know how much you can talk about this, but it feels like we're getting to this place now where models will not be allowed to be released as often because there's a lot more scrutiny on what they're capable of. There's all this talk of Anthropic, OpenAI have these models that are just too risky. Is that something... That must be frustrating as someone that's like, "Oh, we got such an amazing model. We got to get this out there." What are you seeing there?

**Melvin Johnson** (00:48:25):
I think we have to be very intentional about putting these models out, and we have to intentionally think about what's the standard that we have to set ourselves to release. And at Google and at GDM, we are trying to set our own standard of, "Hey, this is what we believe is our threshold for launching versus not," and we abide by that. And at the end of the day, for me, it's not frustrating if the model's not launched because we agreed to that threshold of utility and launch bar. And if we don't meet the bar, we don't meet the bar.

**Lenny Rachitsky** (00:49:07):
Got it. So essentially, you have internal evals, benchmarks that you need to pass for it to feel secure, safe, ready for people.

**Melvin Johnson** (00:49:07):
Yeah.

**Lenny Rachitsky** (00:49:14):
Okay. A few things along these lines. RSI, recursive self-improvement, something very top of mind for a lot of people, maybe one of the things people most fear when AI can just improve itself and then accelerate and go nuts. What's the current state of RSI at Google?

**Melvin Johnson** (00:49:32):
We are using models more than ever at Google to do things that we have never done before. So that statement is just true. A lot of work that we do is really in conjunction with the human experts on the team and models and trying to figure out what the best way for us it is to build models. The best way for us is to think about evaluation, to think about data, different aspects of post-training. We're trying to use models to increase our productivity, to supercharge us. And I think that is RSI already in my book, is we are improving because we're able to move faster, and we are improving because we are able to have diversity of opinion between our humans and our models.

**Lenny Rachitsky** (00:50:33):
Explain what RSI even is for people. The way I think about it is basically, you're a researcher, you have a team of researchers. Their job: improve the model, try stuff, experiment with different data sets, different training strategies, algorithms, and things like that. And the idea is AI will suggest those things, try these experiments on its own. Is that the way to understand what RSI is?

**Melvin Johnson** (00:50:52):
Yeah, I think that's roughly a good definition, is we have lots of ways in which we could improve the model. Now, you could sequentially try all of those ways, experiment with them, and grade each experiment on whether it passed or failed, and then learn from that and then do another experiment. Or you could, in parallel, because the agents are available, explore multiple, have your agents explore this, come back to you quickly with these other... That's one concrete example of agents improving your flow.

**Lenny Rachitsky** (00:51:27):
So in the case of design that we talked about, in this case, it would be like, okay, the agent would recruit designers, have them work this thing, right? It would do the thing you described, give them prompts, right? Is that the idea of RSI at its extreme?

**Melvin Johnson** (00:51:41):
In the extreme, yes. In the extreme.

**Lenny Rachitsky** (00:51:43):
Yeah. And it shows how hard that would be because feels like a lot of the cutting edge now is stuff that is hard for it to do just purely in software. I don't know if that's true.

**Melvin Johnson** (00:51:51):
Yep. Yep.

**Lenny Rachitsky** (00:51:52):
Okay, sweet. AGI timelines. What does it mean to you, AGI? I don't know. How do you think about when we reach some milestone of AGI, whatever that means to you?

**Melvin Johnson** (00:52:03):
Yeah, this is a very personal thing. Different people have different definitions of AGI. I was looking on X, and people are tweeting that Neon is AGI for them, and it's extremely personal. For some definition of what I thought would be AGI, we are at AGI today, what I thought models, if they did, that would be AGI. So now I have to change my definition of what AGI is, and it's a moving goalpost, but we're truly in an exponential. That part is clear. So we will improve rapidly, and what we think as AGI, our definition of AGI is going to change, and my definition has changed a lot.

**Lenny Rachitsky** (00:52:52):
That's a big deal. Just what you're saying here is we basically have reached what you thought would be AGI, artificial general intelligence. And now that we've reached it, there's an element of, "Wow, we did that." And then also, "Okay, maybe this isn't actually full AGI that I thought it might be." So that's-

**Melvin Johnson** (00:53:10):
Yeah. You're like, "Oh, maybe my definition of AGI was weak."

**Lenny Rachitsky** (00:53:15):
What was it? How did you think about it previously? Was it solve some very hard specific problem or...

**Melvin Johnson** (00:53:20):
I mean, do software engineering tasks end-to-end without any supervision.

**Lenny Rachitsky** (00:53:24):
Right. So easy now. Just like, "Why is that even hard?"

**Melvin Johnson** (00:53:27):
Yes.

**Lenny Rachitsky** (00:53:27):
Why did we think that was impossible?

**Melvin Johnson** (00:53:28):
But think about it a couple of years ago.

**Lenny Rachitsky** (00:53:29):
"No, it's never going to happen."

**Melvin Johnson** (00:53:30):
Yeah.

**Lenny Rachitsky** (00:53:32):
Yeah. Yeah, I remember Dario being like, "AI will be writing all our code." And I just remember, I so remember, "Impossible. That's the hardest thing for AI to do. There's no way this is going to happen." Now, look at us now. "Coding solved," as people say.

**Melvin Johnson** (00:53:48):
Yeah.

**Lenny Rachitsky** (00:53:49):
So along those lines, something I love to ask people: where do you think human brains will continue to be valuable, most valuable over time as AI becomes smarter and smarter?

**Melvin Johnson** (00:53:59):
I think definitely the social elements matter. Even in the new AI world, successful people, I think, need that combination of EQ and IQ. And I don't know, I'm hypothesizing. You still need EQ to talk to your agents and prompt them the right way. So there is value.

**Lenny Rachitsky** (00:54:26):
So EQ, meaning just how to... communication skills.

**Melvin Johnson** (00:54:30):
How to get stuff done. Yeah.

**Lenny Rachitsky** (00:54:33):
So along those lines, you have kids or no?

**Melvin Johnson** (00:54:35):
Yeah.

**Lenny Rachitsky** (00:54:35):
Okay.

**Melvin Johnson** (00:54:35):
I have two boys, five and two.

**Lenny Rachitsky** (00:54:38):
[inaudible 00:54:38]. Okay, awesome. So a lens I find helpful in this kind of direction is to ask folks that are at the cutting edge of what AI is capable of, what you are encouraging your kids to learn and where you're pushing them to be successful in this crazy future we're approaching.

**Melvin Johnson** (00:54:54):
Yeah, I've thought about this a bit because my older one's in TK, and my younger one's just two, and I think the tried-and-tested values that I want them to have is resilience, learning from failure. And that I think personally for me was one of my things that have benefited me in life. I think still what you want them to learn is you want to expose them to different environments. You don't want to remove all of the friction in life still. You want to expose them to some environments where there's friction. You want to expose them to... I enjoy taking my kids back to India, where my parents are, and I want them to experience that society and environment and see different things and see different people and see different walks of life that you don't see here. I genuinely think these are more important than ever, is that sort of exposure to different environments, learning to thrive in different environments, and learning to come back after failure.

**Lenny Rachitsky** (00:56:11):
When do you think you'll get your five-year-old on AI, talking to Gemini?

**Melvin Johnson** (00:56:15):
Okay. When we are on some car journeys, we'll both talk to Gemini on Gemini Live, and he would like to... I ask him, "Hey, what topic do you want to talk about?" And then he'll be like, "Oh, let's talk about X." And then the other day, he wanted to talk about planets, and Gemini was like, "Did you know that a day in Venus is longer than a year in Venus?" And then Jonah was like, "Oh, wow, how can that be?" And then you asked Gemini, and it's like, "Oh, because it takes longer to spin around itself than it can go around the sun." And then it's still hard for a five-year-old to understand. And I told Gemini, " Hey, can you dumb it down for a five-year-old?" And then it said, "Oh-"

**Melvin Johnson** (00:57:00):
Hey, can you dumb it down for a five-year-old? And then it said, oh, it can spin around. It's a fast runner, so it can run around the Sun fast, but it's a slow spinner. Yeah, it's interesting. So many things that they can learn from this interaction is a three-way sort of conversation. He's stuck in the car seat in the back, but-

**Lenny Rachitsky** (00:57:25):
Just talk to it.

**Melvin Johnson** (00:57:26):
Yeah, exactly.

**Lenny Rachitsky** (00:57:27):
Do you give it a system prompt to put it in the right frame or is it just [inaudible 00:57:31]-

**Melvin Johnson** (00:57:30):
No, I have to prompt it saying, "Hey, you're talking to Jonah, he's five years old." Yeah.

**Lenny Rachitsky** (00:57:35):
I was at a parenting circle thing once where we're talking about AI and parenting, and someone had a really fun idea that you can get to give your kids access to the really early models so they can struggle a bit more and not have all the best answers immediately and train themselves on that.

**Melvin Johnson** (00:57:51):
Ah, interesting. Interesting.

**Lenny Rachitsky** (00:57:52):
Don't give them Neon is the TLDR. Give them 3.0 or 1.0 or something. And run a local model, a really slow local model.

**Melvin Johnson** (00:58:01):
Yeah.

**Lenny Rachitsky** (00:58:02):
Okay. So what I'm hearing, resilience, different environments, and then you're basically talk to AI. Don't worry about that too much.

**Melvin Johnson** (00:58:02):
Yeah. Yeah.

**Lenny Rachitsky** (00:58:12):
Yeah. Is there a point where you'll wait until they're just using it for homework and stuff like that? Have you though through that stuff yet? Or is that [inaudible 00:58:19]-

**Melvin Johnson** (00:58:19):
No, not yet. I mean, he's not there yet. Yeah, I think I will have to reckon with it when it comes. Yeah.

**Lenny Rachitsky** (00:58:25):
Yeah, because there's a lot of data now of just if you use AI too much, your brain starts to not actually... Caloric, what was someone called the caloric? We're trying to preserve calories, so why would we do it the hard way? Just have AI solve it for us.

**Lenny Rachitsky** (00:58:40):
Okay, a few more questions here. What do you think is not being priced in, in terms of where things are going? And what will change that you think people maybe aren't grasping yet or thinking enough about, about the future?

**Melvin Johnson** (00:58:54):
I definitely think when a lot of the AI in the physical task barrier is solved, things will go much faster and that's definitely not priced in. Like-

**Lenny Rachitsky** (00:59:07):
Is this robots or is it something else?

**Melvin Johnson** (00:59:10):
Robots, chip design or material design or running experiments in the lab. We're still in the digital realm of using AI for knowledge work and using AI for homework. Yeah.

**Lenny Rachitsky** (00:59:24):
And when you say go faster, basically AI will get even smarter once it can do chip design, once it can do...

**Melvin Johnson** (00:59:29):
Yeah, things will move much faster than-

**Lenny Rachitsky** (00:59:31):
Holy moly. I can't even comprehend what that looks like. Oh my God. Okay, got it. And then how close are we to that where AI can do really good chip design?

**Melvin Johnson** (00:59:42):
Yeah, that is the prediction that I cannot make. Sometimes you think we're very far away and it's quite close. Sometimes you think you're quite close and then the last X percent is the hardest to get through, but it's definitely the new paradigm that we need to think through.

**Lenny Rachitsky** (01:00:00):
And this is AI designing better GPUs basically so that it can run more efficiently. Is that-

**Melvin Johnson** (01:00:05):
TPUs for us.

**Lenny Rachitsky** (01:00:06):
TPUs, I'm sorry. I'm so sorry. TPUs are killing it these days, by the way. Oh my God.

**Melvin Johnson** (01:00:12):
Yeah. Happy that we have it.

**Lenny Rachitsky** (01:00:15):
Yeah, you're like an eighth generation of TPUs now, something like that. I have Amin coming on the podcast, by the way, who runs a lot of that work.

**Melvin Johnson** (01:00:23):
Yeah, Amin's great.

**Lenny Rachitsky** (01:00:24):
Yeah. Okay, cool. One more question here. Another from Twitter. So Anish, who's been on the podcast, a 16Z partner, had this question about how you use swarms internally, which is kind of this trending thing of just using agent swarms to build. What can you share there about how you all work with swarms internally to operate?

**Melvin Johnson** (01:00:45):
I think we have been using swarms internally for different kinds of tasks. Some mundane tasks like, "Hey, go and find all the bugs in this repo," some more interesting tasks. But it's nothing more than a more general instantiation of multiple agents working together towards a shared objective. And you can do interesting things there, each one can... I can think of setting up my swarm where I have a chief of staff and a critique agent and a planner agent or whatever, or I could just let the agents figure out what structure makes sense. So I think there are interesting things that we could do with swarms.

**Lenny Rachitsky** (01:01:38):
All right, cool. I'm going to take us to Fail Corner as a closing segment of the podcast. So Fail Corner is where people like you come on the podcast and it's just like you're killing it. You're just on top of the world, everything's going amazing. Look at this career trajectory you've been on. But it turns out that everyone in your shoes has failed. Things have not always worked out. What's a story of failure when something went wrong? And what'd you learn from that experience?

**Melvin Johnson** (01:02:05):
There are many times in life when I've wanted something and I haven't gotten it, and one of the big things is being a champ about it and not letting that get you down. The more recent ones, I joined Google 11 years ago as an L3, which was the lowest level.

**Lenny Rachitsky** (01:02:23):
Wow.

**Melvin Johnson** (01:02:24):
Right?

**Lenny Rachitsky** (01:02:25):
Incredible.

**Melvin Johnson** (01:02:25):
At some point in that three, four, five, six, seven, whatever trajectory, it was getting hard for me to get to the next level. So the promo committee would be like, "Hey, you're on the wrong ladder. You need to switch to this ladder." And then I thought about switching and then I applied again. It's like, no, no. No, it doesn't make sense.

**Melvin Johnson** (01:02:48):
But through all of that, I knew eventually that, hey, what matters is it doesn't matter what ladder it is, like I'm a research scientist or a software engineer. It matters that the work is impactful. And they were able to recognize that, but you don't let that bother you so much and you don't let that... People switch teams if you've worked in tech. Oh, if you're not getting promoted, you switch projects or go to a different company or whatnot. And I think it worked out well for me in just believing in the work and I genuinely thought that the work was impactful even though I was threading this boundary between research and software.

**Lenny Rachitsky** (01:03:32):
First of all, how long was this period? So what I'm hearing essentially is you're just unsure if you will make it in this field, and you were a software engineer initially, right?

**Melvin Johnson** (01:03:40):
Yeah, so I was a software engineer, but my background is research, so I was always in a research team, but I don't have a PhD. I have a master's and I joined. So Google's policy used to be you don't get a research scientist title unless you have a PhD.

**Lenny Rachitsky** (01:03:53):
Just a master's.

**Melvin Johnson** (01:03:55):
Yeah. Well, at some point, whatever promo committee is like, "Hey, this guy's publishing papers and that's not the software engineer's job. You should be writing code, so why don't you transfer to a research scientist ladder?" But I genuinely thought that this whole thing was a farce. Why are you making me change ladders? And I think I genuinely believed I'm doing research because that's the best thing that the team wants of me at this point. That's the best thing that I am capable of. And I applied again and they said the same things like, "Hey, you're still writing papers."

**Lenny Rachitsky** (01:04:33):
You apply for promotion and they're just like, "No."

**Melvin Johnson** (01:04:36):
Yeah. They're like, "Oh, yeah, still writing papers."

**Lenny Rachitsky** (01:04:37):
Because it doesn't fit into the career ladder rubric.

**Melvin Johnson** (01:04:39):
Yes, exactly. You have a ladder and you have expectations for the ladder.

**Lenny Rachitsky** (01:04:42):
Right, right. He's like breakthrough AI research, but no, he's not working and doesn't engineer well.

**Melvin Johnson** (01:04:46):
Exactly. Yes, yes.

**Lenny Rachitsky** (01:04:46):
He's L3.

**Melvin Johnson** (01:04:47):
Yeah, yeah. Eventually they figured out, okay, this is impactful research. We should just promote the [inaudible 01:04:53].

**Lenny Rachitsky** (01:04:53):
And then you did switch careers?

**Melvin Johnson** (01:04:53):
No.

**Lenny Rachitsky** (01:04:55):
No.

**Melvin Johnson** (01:04:55):
I'm still a software engineer. Yeah.

**Lenny Rachitsky** (01:04:56):
Whoa. You have research-

**Melvin Johnson** (01:04:58):
Because I genuinely believe that the software engineer is a more versatile title because I could do both, I thought. The committee clearly did not think that, but...

**Lenny Rachitsky** (01:05:08):
Did the committee change or was it like someone moved on? Or-

**Melvin Johnson** (01:05:11):
No, it's a random committee each time I think. Yeah.

**Lenny Rachitsky** (01:05:15):
Okay, okay. Wow. And how long was this? Was this a year or two?

**Melvin Johnson** (01:05:18):
No, it was a couple of years, I think.

**Lenny Rachitsky** (01:05:21):
A couple of years of just stuck in this-

**Melvin Johnson** (01:05:24):
Yeah, a year and a half, I think. It's hard to remember. It was a while ago, but I think that was when I was starting to like, "Oh, should I be doing research? Should I be doing more or should I become a research scientist?" I had genuine belief that this shouldn't matter, and I was questioning that like, "Hey, should I go against it and just switch?" I'm not too down generally as a person, so it was like I thrive in being very motivated by what I do, and I felt a little bit of lack of motivation then.

**Lenny Rachitsky** (01:06:01):
That's when OpenAI and Anthropic could've pounced and had their chance.

**Melvin Johnson** (01:06:05):
Yes, I know. This was before OpenAI and Anthropic even existed.

**Lenny Rachitsky** (01:06:06):
Oh, man. So is the lesson just believe in what you believe is important?

**Melvin Johnson** (01:06:14):
Yes, you have to believe in what you are doing is important and sometimes you don't fit into a certain box, but that shouldn't... I was definitely not fitting into that box.

**Lenny Rachitsky** (01:06:29):
I love this story.

**Melvin Johnson** (01:06:30):
Yeah.

**Lenny Rachitsky** (01:06:31):
Melvin, this was so awesome. Is there anything else that you think might be helpful to share or dig into? Anything else you want to leave listeners with?

**Melvin Johnson** (01:06:40):
No, I think we really enjoy all of the love that your community, the X community, everyone outside has been giving Neon, and we take that very seriously. We want to continue to produce delightful models, so keep the feedback coming.

**Lenny Rachitsky** (01:06:57):
Is the best way to share feedback like Twitter or is there some other-

**Melvin Johnson** (01:07:00):
Yeah, X just-

**Lenny Rachitsky** (01:07:02):
X. I'm sorry, X.

**Melvin Johnson** (01:07:03):
... to message me. Yeah.

**Lenny Rachitsky** (01:07:03):
Sorry.

**Melvin Johnson** (01:07:04):
Yeah, Twitter, yes. I keep calling it Twitter too and people [inaudible 01:07:07]-

**Lenny Rachitsky** (01:07:04):
Me too. Me too.

**Melvin Johnson** (01:07:07):
Yeah.

**Lenny Rachitsky** (01:07:08):
And they could just DM you or just tweet at you.

**Melvin Johnson** (01:07:10):
Yeah. Yes.

**Lenny Rachitsky** (01:07:10):
And we'll link to your Twitter handle.

**Melvin Johnson** (01:07:12):
DM or tweet me, I will look at it. I look at a lot of-

**Lenny Rachitsky** (01:07:14):
That's awesome.

**Melvin Johnson** (01:07:14):
I respond to all of them personally. A lot of people at Google are also active. You can talk to Logan or Varun. Yeah.

**Lenny Rachitsky** (01:07:22):
Yeah. I just remember the period where it was just like Theo, I don't know why we keep talking about him, but he just had the tiers of models and he just had Google at the...

**Melvin Johnson** (01:07:31):
Yeah.

**Lenny Rachitsky** (01:07:32):
Google models as the worst.

**Melvin Johnson** (01:07:33):
I mean, I think he genuinely believed in that ranking and I appreciate it because there is some method to his ranking and his videos actually goes into some detail about it. So that was the biggest thing is some people on the team don't even watch the video. I actually think it's genuinely the most helpful thing that we could do is to watch this most critical video and understand what was wrong and it was quite helpful. So thank you, Theo.

**Lenny Rachitsky** (01:08:07):
All right, we'll make sure he hears this. Well, Melvin, with that, we've reached our very exciting lightning round. I've got five questions for you. Are you ready?

**Melvin Johnson** (01:08:15):
Yeah, sure. Go.

**Lenny Rachitsky** (01:08:17):
What are two or three books that you find yourself recommending most to other people?

**Melvin Johnson** (01:08:22):
Thinking Fast and Slow is one that I liked a lot. I really liked a lot of Jeffrey Archer's books as [inaudible 01:08:33] a lot of fiction. Kane and Abel is a popular fiction one. And I used to read a lot of Archer when I was a kid, and I go back to some of those. I like fiction, go back to some of those stories.

**Lenny Rachitsky** (01:08:51):
Favorite recent movie or TV show that you've really enjoyed?

**Melvin Johnson** (01:08:54):
The Diplomat on Netflix. I don't know if you watched it.

**Lenny Rachitsky** (01:08:58):
Yeah, I've watched it. I've been holding off on the last season. It's getting so complicated. I kind of lose track of what the hell's going on.

**Melvin Johnson** (01:09:05):
I enjoy the high stakes.

**Lenny Rachitsky** (01:09:08):
So stressful.

**Melvin Johnson** (01:09:10):
Yeah. Yeah.

**Lenny Rachitsky** (01:09:11):
Sweet. So have you seen the last season?

**Melvin Johnson** (01:09:12):
I have. I have, it's [inaudible 01:09:14]-

**Lenny Rachitsky** (01:09:13):
Okay, cool. Oh, man. Frigging submarines and stuff. Okay. Favorite/most interesting AI product right now. Ideally not Gemini, but that's also acceptable.

**Melvin Johnson** (01:09:26):
Okay, I'm cheating a bit, but we have an internal sort of proactive harness that I'm hooked to, which is it proactively reads all my chat and email and it's telling me what the most important things to get done are. I'm just loving that experience, so I have this sort of nice-

**Lenny Rachitsky** (01:09:48):
Is this a product that's out there or this is internal thing?

**Melvin Johnson** (01:09:48):
No, it's not. It's not. It's an internal one.

**Lenny Rachitsky** (01:09:51):
Is this an AI assistant you guys are working on that will be out there sometime?

**Melvin Johnson** (01:09:56):
Yeah, we'll externalize definitely some version, I'm sure. But it's so cool because I think I'm hooked because I just need to look at this one thing and it's telling me all the things that are on fire.

**Lenny Rachitsky** (01:10:12):
Yes.

**Melvin Johnson** (01:10:12):
Yeah. It's good. Yeah.

**Lenny Rachitsky** (01:10:15):
I love that. I like that it tells you all the things that are on fire. Okay. This is what I've been waiting for. Where the hell is Google's AI assistant? Everyone's got one. They're sucking up all your data. Connect Gmail, connect-

**Melvin Johnson** (01:10:25):
It will come. It will come.

**Lenny Rachitsky** (01:10:26):
Okay. This is it. Okay. I'm excited. Okay. It's about time, guys. Okay. Do you have a favorite life motto that you often come back to in work or in life?

**Melvin Johnson** (01:10:35):
I think as a kid, my grandfather used to write a whole bunch of quotes for me and he would mail it, like he used to live in a different cities. So he would write it in a piece of paper, handwritten, and then he would mail it once every three months because I was doing a lot of debate. And he's like, "Use these quotes in the speeches that you write or the essays that you're going to talk about."

**Melvin Johnson** (01:11:02):
And the thing that has stuck with me, one of those quotes for a long time is the one that goes, "Education is that which remains after everything you've learned has been forgotten." So I've forgotten a lot of what I've learned, but I'm still educated. And it speaks to the kids, raising kids also.

**Lenny Rachitsky** (01:11:24):
And training models.

**Melvin Johnson** (01:11:25):
Yes. Yes. So I think it's something that I still... It rings in my head. And genuinely in life I don't want to do unto others what I cannot experience. So assume the best intent, be kind. That's also how the philosophy for my team and our team is assume best intent, be kind to each other. And we shouldn't be, in this stressful time where it's moving so fast, we're under so much pressure with competition and with our own internal motivation that kindness goes a long way.

**Lenny Rachitsky** (01:12:07):
Feels like you also imbue that in the models you build.

**Melvin Johnson** (01:12:11):
Yeah, try to.

**Lenny Rachitsky** (01:12:14):
Okay, final question. We talked about Jeff Dean briefly. He was going to come on the podcast, did not. Famous Jeff Dean facts as kind of a meme. What's a real Jeff Dean fact, having worked with him for so long, that might be surprising to people?

**Melvin Johnson** (01:12:29):
He is genuinely one of the kindest people that I have worked with. When I joined Google as an L3, I was lucky to work on one of the first projects was related to what... I had a joint project with Jeff.

**Lenny Rachitsky** (01:12:46):
I love that you were as an L3 engineer, basically a lowest level engineer, you worked with Jeff Dean.

**Melvin Johnson** (01:12:52):
I know. I happened to be lucky, right place at the right time. So I came in and then they said, "Hey, there's some people in Brain building these neural nets to automate translation." So I worked on Google Translate, so for the first six years at Google. I go work with these guys in Brain, and Jeff used to lead Brain. And we worked on it, and then we finally had a translation model, a neural net that's better than any of the other models that was built.

**Melvin Johnson** (01:13:18):
And at that point, I thought Jeff would be unreachable, but he actually messaged me with feedback. And he would interact and was like, "Hey, why don't you try this idea when you're doing the next thing? These are two things that you can think about." And the thing about Jeff is he's always thinking 10X. His ideas would sound crazy, but they would definitely be achievable. And through the years, Jeff has been a pillar to Brain and GDM.

**Lenny Rachitsky** (01:13:55):
And so many things.

**Melvin Johnson** (01:13:56):
Yes.

**Lenny Rachitsky** (01:13:56):
Oh my God. All right, that's amazing.

**Melvin Johnson** (01:13:58):
I mean, I think the fun fact is that there are not... When I was on Translate, we would have, you know what an index is, right? It's storing information. We used to have a large index that stored these translation text pairs from one language to another, and that index was slow. And at some point they had asked Jeff to rewrite it, so he actually made it 10X faster or something. So the actual code is all written by Jeff at some point.

**Lenny Rachitsky** (01:14:33):
This explains Neon's success. I was able to train on Jeff Dean's handwritten artisanal code.

**Melvin Johnson** (01:14:39):
Oh, definitely. Yeah.

**Lenny Rachitsky** (01:14:42):
Oh, man. All right, Melvin, this was incredible. I learned so much. Final question, how can listeners be useful to you?

**Melvin Johnson** (01:14:49):
Yeah, I mean, if you really liked Neon, you liked its taste and judgment, you think you are somebody with high taste and judgment on sophisticated domains, reach out to us, work with us, come help us build the next Neon, come help us build the next version of Gemini. I think in post-training, we not only want oral experts and modeling experts, we want real-world experts across domains with taste and judgment.

**Lenny Rachitsky** (01:15:19):
Yeah. It feels like the model's solved, now you need the product work. So that's the opportunity here if you're a PM.

**Melvin Johnson** (01:15:23):
Yes. Yes.

**Lenny Rachitsky** (01:15:24):
So much opportunity. Melvin, this was amazing. Thank you so much for being here.

**Melvin Johnson** (01:15:28):
I enjoyed it a lot. Thank you so much, Lenny.

**Lenny Rachitsky** (01:15:30):
Bye, everyone.

**Melvin Johnson** (01:15:32):
[inaudible 01:15:32].

**Lenny Rachitsky** (01:15:32):
Thank you so much for listening. If you found this valuable, you can subscribe to the show on Apple Podcasts, Spotify, or your favorite podcast app. Also, please consider giving us a rating or leaving a review, as that really helps other listeners find the podcast. You can find all past episodes or learn more about the show at lennyspodcast.com. See you in the next episode.
