---
title: "Inside tech’s fastest-growing role: Why everyone is hiring forward deployed engineers | Jack Gaul (Founding Deployed SWE @ Serval)"
date: "2026-12-06"
type: "podcast"
guest: "Jack Gaul"
post_url: "https://www.lennysnewsletter.com/p/inside-techs-fastest-growing-role"
description: "Why everyone is hiring forward deployed engineers, covering product design, team leadership, and B2B products."
word_count: 17911
---

**Lenny Rachitsky** (00:00:00):
The fastest growing role right now in software tech companies is forward-deployed engineering. It's exploding. Just in the past year it grew 400% and I feel like nobody understands what the hell this role is.

**Jack Gaul** (00:00:11):
Forward-deployed engineers traditionally are software engineers that get deployed to a customer to interact directly with a customer, possibly in bed with the customer on site, maybe even with a badge.

**Lenny Rachitsky** (00:00:20):
We're talking about an engineer that is sitting in a customer's office, understanding problems, pain points, looking for opportunities.

**Jack Gaul** (00:00:26):
That loop that has traditionally existed, requests from customer to account executive, to product manager, and then to an engineer for the next sprint back to the customer, that loop can be short-circuited with a forward-deployed engineer where they own the entire process.

**Lenny Rachitsky** (00:00:42):
Why do you think there's been such an explosion of forward-deployed engineering?

**Jack Gaul** (00:00:45):
Two reasons. One, there's actually a need for more Forward-deployed engineers, teaching people how to use these new and upcoming products that are leveraging AI to help configure the product itself. The second thing is FDE is kind of becoming a buzzword. People are rebranding things like solutions engineers, implementation consultants as FDE.

**Lenny Rachitsky** (00:01:02):
You think PMs are cooked, FDEs take over?

**Jack Gaul** (00:01:05):
I don't think PMs need to be worried. There's a reason product managers have always existed because engineers can build incredibly interesting things, but if it's disconnected from a problem that's being solved, nobody's going to be using it.

**Lenny Rachitsky** (00:01:21):
Jack, thank you so much for being here and welcome to the podcast.

**Jack Gaul** (00:01:25):
Thanks for having me.

**Lenny Rachitsky** (00:01:26):
Okay, so I'm going to set the stage for this conversation. You were the founding forward-deployed engineer at a company called Serval. I imagine most people listening to this podcast have never heard of Serval. It's actually one of the most successful, fastest growing under the radar AI companies out there. Right now, you guys recently did a very fancy series C with Sequoia. You're worth something like $3 billion now. You are coming after a company called ServiceNow, which is also another company many people have not heard of, but it's actually something like the seventh biggest B2B SaaS company in the world right now. You guys are eating their lunch. And most interestingly to me is you have no product managers. You have never hired product managers. You guys have gone all in on forward-deployed engineers, what you called Deployed Software Engineers. It's working extremely well. This is very interesting to me. So we're going to be basically doing a big deep dive on forward-deployed Engineering.

**Lenny Rachitsky** (00:02:26):
Before we get into it, is there anything else to set the stage, anything else that's important for people to know broadly?

**Jack Gaul** (00:02:32):
Yeah, I think maybe a little context around Serval. So Serval is an enterprise service management platform that allows anyone in an organization to leverage the tools that AI have brought software engineers across an organization. So people in HR, people in IT or in finance can use Serval to build automations to automate their work using AI and code gen tools.

**Lenny Rachitsky** (00:02:56):
So the reason that I wanted to have this conversation, the reason I'm really excited to have you on is I recently did this report on the state of the tech job market where I looked at trends in hiring, what roles are growing, what roles are shrinking, and there's a ton of insights there. I'll link to it in the description.

**Lenny Rachitsky** (00:03:12):
The most striking takeaway to me was that the fastest growing role right now in software tech companies is forward-deployed engineering. It's exploding. A few years ago, there were maybe like 40, 50 globally open forward-deployed engineer roles, basically all at Palantir.

**Jack Gaul** (00:03:30):
Yeah, right.

**Lenny Rachitsky** (00:03:32):
Today, just in the past year grew 400%. There's something like 1,500 open roles now globally. It's growing incredibly fast. So something really important is happening here. Also, it's a really cool, interesting career path for engineers and for product managers and other roles. And I feel like nobody understands what the hell this role is, how to get into it, what you need to be good at.

**Lenny Rachitsky** (00:03:53):
So that's what we're going to be talking about. So let's start with this, just like the question I think on the minds of a lot of people, what the hell is a forward-deployed engineer?

**Jack Gaul** (00:04:00):
Forward-deployed engineers traditionally are software engineers with a strong product sense and communicative ability that get deployed to a customer to interact directly with a customer, possibly embed with the customer on site, maybe even with a badge, that's what I've been doing for the last six months at an organization, hearing feedback on the product and directly delivering those product features to the customer so that we solve their problems. Especially as a startup and we're going against a company like ServiceNow who's been in business for over a decade, they have a lot of features that maybe we don't have, especially early on.

**Jack Gaul** (00:04:38):
And so shorting the iterative request from customer to account executive, to sales engineer, to product manager, to engineering manager, and then to an engineer for the next sprint back to the customer, that loop that has traditionally existed can be short-circuited with a forward-deployed engineer where they own effectively the entire process for that deployment of that feature.

**Lenny Rachitsky** (00:05:03):
Again, to summarize what a forward-deployed engineer is, it's basically an engineer sitting often... And this is like, let's call it the strong version of forward-deployed engineer versus just a fancy sales engineer. So when we talk about FDE, we're talking about an engineer that is sitting in a customer's office working with that team, understanding problems, pain points, looking for opportunities to improve their product. So this is not exactly what Palantir originally did was just like, "We're just going to build something new for you fresh out of scratch." In this case, it's a step back from that of like, "Okay, we have a product. Let's just iterate it to work better for you." And so you were sitting there working on, and you own the full loop of discovery to research, to prototyping, building, deploying essentially.

**Lenny Rachitsky** (00:05:55):
Is that roughly right?

**Jack Gaul** (00:05:56):
That's correct. And we actually have sales engineers, solution engineers at Serval. We have another role within deployment called deployment strategist. So we kind of worked hand in hand with deployment strategists, which actually calls back to Palantir. So Palantir had two FDEs, they had an Echo and a Delta. And so we have deployment strategists who primarily own the relationship and are more product-minded. And then we have deployed software engineers who are effectively product engineers. And the two of us work together to both help the customer implement their solution in Serval, but then also iterate on the product so that we can solve this problem not only for this customer, but the next 10 customers who might have a similar request.

**Lenny Rachitsky** (00:06:40):
**Jack Gaul** (00:07:48):
Yeah, it's a good question. I think it boils down to there's so much opportunity right now in the market. I've heard a lot of people talk about this, especially on X. Pat Grady, who works at Sequoia and has been involved in the rounds that we've done, has talked about this discrepancy between the tech that exists right now that I'm using on day-to-day basis, that you're using on a day-to-day basis, and what has actually distributed out into the market and is being used by these enterprises. There's a wide gap. You would maybe argue there's been the widest gap in all of history where the tools that are capable, the underlying technologies, technologies that do exist, are so vastly different than what's actually being used. And so what really matters is effective use of time.

**Jack Gaul** (00:08:42):
Our biggest resource are the engineering hours that are put in every day by our engineers to build the product. FDEs allow us to have better decisions from the get-go. And I'll give an example where a customer traditionally has talked to an account executive who then talks to the SC, who then talks to the PM. And I've gone through this line already, but that chain of communication during that process, it's possible that actual strong features get dropped by the account executive because they're like, "Oh, product's never going to build this." By the SC, same thought, "Product's never going to build this" or, "We don't have time to build this." And it never even reaches the product manager. Additionally, the drift from what the customer requested to the thing that's actually built now has to play this game of telephone that I don't think I've ever played a successful game of telephone in the 30 years of my life. So nothing I've ever said comes back to me and it's the same thing.

**Jack Gaul** (00:09:48):
And so we have this problem where things that probably should be built get dropped, and then things that are built can drift from the actual solution that is requested. Those two things happen. If strong features never make it to the engineer, then we are actually building things that maybe should be prioritized below the thing that never made it there. And so we're building things that should be lower in the rank of prioritization. The second thing is if.

**Jack Gaul** (00:10:13):
There's drift, we might be building the wrong thing. So now we're wasting this engineer's time building something that shouldn't be built anyways. Now maybe it's a good feature, but it doesn't solve. There's this $10 million deal on the table and we need to deliver this functionality and the engineer built it in the way that they were told and the way that the product manager ideated it based on the signal that they were given after this chain of communication. It's no individual's fault in that process. It's the system that is propagating the information to the engineer to deliver. And so man-hours are just incredibly important.

**Jack Gaul** (00:10:46):
And I almost capture this as potential energy. There's so much potential in the market where the tech that exists is incredible, the SaaS products that these Fortune 100 companies are using is not. There's no AI penetration into these fundamental products. And so many companies are sprinting to capture that and to actualize that out of this potential kind of elusive value into actual market share and market cap.

**Lenny Rachitsky** (00:11:21):
That is an awesome answer. What I'm thinking as you say this, there's kind of this convergence of the capabilities of the technology are so accelerating so quickly and increasing so quickly. And so you want to get this to customers as quickly as possible from a competitive advantage. The speed at which you can move now is so much faster, so being really close to the customer is very important. And then the speed of competition is also very fast. And so having any edge where you can move faster, release things more quickly, listen, adapt to the market more quickly. It's kind of this convergence of these things creates an environment where engineers and PMs working much closer to customers is a huge opportunity.

**Jack Gaul** (00:12:05):
Yeah. And it's so fun to build at this time. It's related to product market fit too, because I think you get stronger signal of product market fit when you have this disparity between tech that is actually valuable and what has been propagated out into the market. And again, I don't think we've seen a disparity like this before. The one before this, I would probably argue, is the movement to cloud. There was all of these problems with on-prem self-hosting of software systems. And by the way, that's what ServiceNow took advantage of. ServiceNow's move and capture of the market was the migration to cloud because the legacy incumbents were not able to change their product fast enough to take advantage of cloud. And so today we have legacy incumbents, because of their systems being so complicated and being built in a pre-AI landscape, it's difficult for them to change and take true advantage of the new technologies that have popped into existence, I mean, in the last three years.

**Jack Gaul** (00:13:12):
Attention is all you need came out in 2017. The modern version of ChatGPT came out three years ago. The fact that our world has changed this much, of course, main SaaS products that are running organizations have not implemented AI correctly because there are these behemoths of software and it's tough to fit in AI. They can't just tack it on. People are trying to tack it on and it just doesn't go well. So yeah, it's a huge opportunity because in order to leverage the current technology that we have, you really need to think about how this impacts the way that you would design a product before you start the designing of the product.

**Lenny Rachitsky** (00:13:56):
What a time to be alive. What an opportunity for so many companies, so many people.

**Lenny Rachitsky** (00:14:02):
There's also, I think, a big part of this which you hinted at, which is it's so easy to build stuff. It's not easy to build the right stuff. And because the tech is, one, moving so fast and capable of so much, it is increasingly harder to understand how everything fits together, what to actually do or not do, kind of this idea of what's actually worth building. How big of a deal is that in the emergence of this role, this idea of having to be very close to the customer to know what you should build and what you should not build?

**Jack Gaul** (00:14:34):
Yes, I think that is absolutely involved. It reduces the time to decision for the product team. And by the product team, I mean the deployment and the engineering team. Having an FDE on site who knows... One thing that we haven't talked about really, but is useful in this title of FDE, especially when it's more in line with the traditional Palantir role or D Suite role, is that I know what the data models are that are underlying the Serval product.

**Jack Gaul** (00:15:01):
And so when a customer comes to me and makes a request, an analogy I use is when you're building a tunnel like the BART system here in the Bay Area or you're building a tunnel through a mountain for a train, you actually will build from both sides, and so you'll tunnel from both sides and there's complex engineering math that they do to make sure that they line up correctly. And that's kind of analogous to the way that you can build product where on one side you have the customer request. So they have a problem and maybe traditionally the SE or the account executive are working with the customer to explain, "Hey, how do we solve this problem for you?"

**Jack Gaul** (00:15:37):
And on the other side, you have the engineering and product team who's building and digging from the reverse side of the mountain and you attempt to meet in the middle. It's useful to have an FDE who knows both sides so that the conversation and the trajectory of the tunnel points in a more favorable way to the engineering side. It allows more elegant solutions to be developed because I know, "Hey, actually we're really close to doing this feature if we frame it slightly differently." And then I communicate with the customer that fact and help convince them actually, "I know you're asking for this feature..." I mean, this goes back to all your product managers will understand this. When people come to me and request a feature, really they're saying, "I have a problem that I want your product to solve, and I've come up with a solution on my own and this is the feature that I need."

**Jack Gaul** (00:16:23):
And so it's guiding them... Knowing the underlying product and the data models and what limitations there might be, it allows me to reduce the search space, you would say, to deliver a product feature that actually solves the problem. And so I think that is related to the rise in FDEs because the time of development is so short that we need to get rid of the nodes in that communication pipeline and just say, "Hey FDE, talk to the customer. Figure out what they need and then build it" because we can build so much so quickly and it kind of requires an engineer on the ground.

**Lenny Rachitsky** (00:17:01):
Clearly one of the big challenges here is you're getting feedback from customers. They want a lot of stuff. How do you avoid just building everything and turning into a terrible product? We'll get to that, but let's talk about what it takes to be... How do you get into this role? What does it take to be good at it? Just on the surface, what I would imagine is, one, you have to be good with customers, you have to be personable. Many engineers have a challenge there. And then the other is you have to have kind of this PM element because you don't have no product manager you're working with. You have to be responsible for prioritizing and roadmapping and alignment, all this stuff.

**Lenny Rachitsky** (00:17:36):
So talk about what it takes to... What are the typical backgrounds of a successful forward-deployed engineer?

**Jack Gaul** (00:17:42):
I think you can evaluate someone within the product engineering and even the sales organization along three axes, that being their communication ability, their product sense, and engineering. These aren't totally orthogonal in the sense that product sense and engineering, you can't be amazing at engineering and have zero product sense, so they're related. Personally, I think the relation there comes down to strong systems thinking. Strong product managers have really a strong sense of a systems thinking mindset, so they can think about how customers will use it, how different parts of the system work together, and use that abstraction to reason through problems and engineers do that as well. And so FDEs where they exist is kind of 45 degrees off of each angle, just in the middle of that space, meaning they have a strong communication and they have a strong engineering capability and they have a strong product sense.

**Jack Gaul** (00:18:37):
Now in practice, that kind of fluctuates. Some FDEs are much stronger product sense maybe than they are engineering their technical ability. All of them have a strong communication ability, but there's kind of like a cloud of, "Hey, this is the general area that defines someone that they would be a good fit for FDE." And again, I'd call out too, we have FDE... In my sense, we're a deployed SWE, but we also have this notion of FDE and we call it DS. And that cloud, they overlap very strongly. They're more similar than they are different, but their extremes kind of drift a little bit farther apart.

**Jack Gaul** (00:19:16):
The traditional background for both roles comes from product engineers or PMs. So very technical PMs, maybe actually a TPM who has a coding background or software engineering background, they might fall into our D Suite role. Someone who's more traditional product manager, they oftentimes fall into our DS role. And again, this work hand in hand with our customers on our deployments to think about how we should change the product and make the product better, not only for that customer, but for all customers. Those are the primary places.

**Jack Gaul** (00:19:47):
We also see some DSs come from consulting. It really depends on your background. If you have product in your background or you have engineering in your background, those are kind of the profiles that we look for or that we've seen be successful. And we are iterating as we grow the company. Our deployment team now is around 40 people and the company's around 200 people. So we're scaling this as quickly as we can. So we're learning new things along the way. So that's generally the backgrounds.

**Lenny Rachitsky** (00:20:15):
Okay, perfect. So a couple things here. One is, so we mentioned this a bit, but basically you specifically at Serval decided to not call yourselves for deployed engineers because now that's too broad of a term and everyone's using it for everything. So you call yourselves deployed software engineers. DS, remind us what that is again exactly. Deployed... What's the S?

**Jack Gaul** (00:20:33):
Deployed strategist.

**Lenny Rachitsky** (00:20:35):
Strategist. Okay. And that's more of like a PME consultant mind?

**Jack Gaul** (00:20:40):
Yeah.

**Lenny Rachitsky** (00:20:40):
Okay. I see. Okay, maybe let's talk about the org then because this is a good time to chat about just the org of the... What do you call it? The org, deployed?

**Jack Gaul** (00:20:48):
Deployment.

**Lenny Rachitsky** (00:20:49):
Deployment. Okay, great. Yeah. So what are the buckets within deployment?

**Jack Gaul** (00:20:54):
So deployment exists under our CTO. So we're in the engineering organization. Sales engineers exist under the sales organization. And I just only call that out because they're involved in the initial conversations with our potential customers.

**Jack Gaul** (00:21:10):
So deployment is three buckets. It's deployment strategist, deployed suite, and deployed success engineer. When we first started deployment, it was just FDEs, and FDEs did all three of those things. So we were the deployment strategist where we were the primary relationship owner for a customer who was going through our pilot process. And a pilot is effectively... Nowadays it's so easy for people to try out new things in order to convince them, "Hey, you should actually go off of ServiceNow and come to Serval, this new hot AI startup." They need to see proof. And so we run these pilots for four weeks. Sometimes it's a hackathon over a week to showcase to them, "I know we're new, but the product is very mature for how long we've been around and the capabilities are quite vast."

**Jack Gaul** (00:21:56):
So back in the day, FDE were DS under the hood, they were D Suite, and they were deployment success engineers, and that's post-sales support kind of onboarding and stable state. Now we've separated those into three buckets. So your deployment strategists, those are the people who primarily own the relationship during a pilot process. They're getting the direct feedback. You've deployed software engineers, they get looped into a wider range of deals, especially when there's product requests or feature gaps. And then you have DSE, those are the individuals who get handed the customers after go live.

**Lenny Rachitsky** (00:22:33):
How different are DSs from just product managers? I imagine people might be like, "This is just relayable PMs and that's just a new term. Why not just call them PMs?"

**Jack Gaul** (00:22:42):
They're quite different because of the contact that we have with our customers. I think traditionally you really wanted to protect the man-hours, or woman hours, people hours of the individuals at the company building the product. And so that's protecting the engineer's time, the engineering manager's time, and the product manager's time because there are only so many hours in the day. And so you can't have product managers jumping on calls with customers to hear the requests directly. Now you do have that, but there's a filtering process, right? The account executive loops in the SE on only some calls for only some customers. And then there's another filtration by the SE who says, "Actually, this is something that I'll ask the PM to try to loop them in for." So the contact of the PM to customers was gated by two people and the DS role allows us to get product people in direct contact with the customer on an ongoing regular basis. So it just reduces the nodes in that telephone game and gives them more raw signal to think about how the product should behave.

**Jack Gaul** (00:23:49):
So I'd say that is the change. It's more exposure.

**Lenny Rachitsky** (00:23:52):
Yeah. And it might sound trivial what you're describing the difference, but it's actually... It resonates with what seems to be working in today's environment where there's all these incredible-

**Lenny Rachitsky** (00:24:00):
... in today's environment where there's all these incredible AI tools. There's so much magic out there. And the hard part and the advantage companies have is to help companies actually figure out how to get to that magic, get people trained on it. The hard part is that onboarding step, the training step, the integration step, the customizing to their workflows and things like that. And so this approach is basically leaning into that. Okay, we're going to have engineers on site iterating on the product with you and we're going to have PME types figuring out, actually talking, not just people talk about PMs should be talking to customers constantly. That's often the biggest gap PMs have. They're not actually talking to customers, they're just theorizing. We're just going to have the PM sit in your office and talk to you constantly. That your job now. So this pushes things to where they almost need to be now for you to be successful in today's environment.

**Jack Gaul** (00:24:51):
I think the speed of development is kind of the driver of this. So our engineers are able to do so much more now. So we have core eng and core eng is structured into pods on different parts of the product with a pod lead. And so we work really closely with the pod lead and the engineers. I mean, we loop them in on calls as well. We want our engineers to hear feedback directly from customers. So that still happens. But I guess the speed of development requires that we talk to customers directly as quickly as possible because we can build so quickly while historically there was just a lag. A feature was requested. A bunch of things were requested from customers actually, and only certain things could be prioritized and worked on because of the requirement of every character on a page or sorry, every character in a code file be typed by a human. And that's not necessarily happening.

**Lenny Rachitsky** (00:25:40):
Remember those days? Oh my God.

**Jack Gaul** (00:25:41):
Yeah. I mean, that was the way it was when I joined. When I joined, I remember seeing an article that Cursor released about their new tab model. Oh, our new custom-

**Lenny Rachitsky** (00:25:50):
Auto complete.

**Jack Gaul** (00:25:50):
... tab model is so good. Right, it's auto complete. And it was great for boilerplate sections of the code. We were just using the chat to learn about new services. So oh, I'm going to work on this service that somebody else on the team built. Let me learn about it before I make modifications to it. And that has drastically changed in the last year and a half.

**Lenny Rachitsky** (00:26:10):
Okay. So I just found, I have this at my office, this is a tab that Cursor sent out to people when this was the thing where you tab to auto complete and that was the state of the art. And now it's just like, what is this thing? It's tab.

**Jack Gaul** (00:26:22):
Totally.

**Lenny Rachitsky** (00:26:23):
Such a relevant from not long ago.

**Jack Gaul** (00:26:25):
Yeah. I would love to see the chart of utilization for the tab model over time, especially now with... I remember when Cursor launched the agent view where you're actually talking with an agent to do development and the files went away and it was actually hard to see the files I was changing or there was more friction involved in the user experience and I did not like it. I feel so disconnected from the actual modifications I'm making. And now everybody is working out of Claude Code, the desktop UI, Codex desktop UI, or directly in terminal with the agents. And the code is then looked at after the fact in a different experience as opposed to directly as you're iterating.

**Lenny Rachitsky** (00:27:09):
How has this felt as an engineer going through this insane transition that the specialty of software engineering has gone through in the past year?

**Jack Gaul** (00:27:16):
Overall, I think it's just incredibly exciting because it allows you to build so much faster. And there's so many things that I wanted to do before that I just didn't have time to do. And so now with the unlock of handing things off to effectively junior engineers, which are becoming more and more senior as we are seeing over time, it just allows you to multitask more. So an example is I'm talking to a customer on a pilot or I'm sitting with them and I'm sitting on a Zoom call or I'm sitting with them in person and they're giving feedback.

**Jack Gaul** (00:27:50):
You get these oh duh moments where people provide feedback on the product and it's oh duh, of course that should exist. I don't even need to think too hard. There's certain attributes of how a product, certain types of requests that kind of fit that category and it's more of when you see it's obvious as opposed to making a heuristic that could define what an oh duh product feature is. But so while we're talking, I can just spin off an agent to build me a prototype right away so I can see what that would look like. And then by the end of our conversation I turn my screen and I have it running in a dev environment. I'm like, "Is it something like this?"

**Jack Gaul** (00:28:25):
And they're like, "Yes, it's that."

**Jack Gaul** (00:28:26):
And then later that night I can actually go and refine it. But the time to prototype and then time to completion of the full feature is just so quick and you can never do that before we had these coding agents and code gen, which is actually the kind of cool part of Serval is because that's what you do inside of Serval. Really when people come up with feature requests for us, most of the time I'm actually talking to Catalyst, which is our coding agent inside the product, which builds these automations and configures the system. So by the time we're done with the conversation of them expressing how they want the product to behave, it's already configured and I'm showing it to them in the product. But it kind of flips between doing that directly in the product and doing a new feature. But yeah, before code gen, there's no way that you could iterate as quickly as you can now.

**Lenny Rachitsky** (00:29:11):
Okay. A few tactical questions and then I want to kind of zoom out again. One is how many companies do you work with at once and what's the typical idea of how many companies a deployed software engineer works with in parallel?

**Jack Gaul** (00:29:24):
It ranges per FDE, per DS and per D-SWE. I've been at one company for the last few months because it's one of the largest companies in the world. And so I'm on site and they just require a lot of product development, but also guidance because we're rolling out across the entire organization. But some of my counterparts, they'll be on five customers and also ranges. D-SWEs oftentimes are more tactical. We have less of them compared to DSs. And so they overlay more deals, but it can range from, in my case, one, I have a few other deals or customers that I meet with on a regular basis all the way up to six or seven and then similar count for DSs.

**Lenny Rachitsky** (00:30:14):
Okay, cool. So you being dedicated to one company tells me your ACVs are very high as a business. And this begs the question of just what kinds of companies is this model right for? Is there a certain amount of contract value you have to be achieving with most customers? Is there complexity of a type of product or market? When people are listening to this and thinking, "Should I do this?" What's your advice there?

**Jack Gaul** (00:30:40):
Yeah. My circumstance with this particular company that I'm deployed at is a unique circumstance for Serval. And so traditionally this isn't the way that we deploy one individual to a particular company at once, but it definitely requires a high average contract value. And then we also have tiers of our segments for the business. So we have Strat, which is the companies that I'll be dealing with all the way down the mid-market. And so there's minimum contract values for each of those, but our DS at the mid-market are running 30 customers at once. And that's because we have this automation agent inside of Serval where you just tell Serval how you want the product to behave and it helps build out the data types inside of Serval to configure it for you. And so the simpler the end customer is and what they require, the more hands off we can be.

**Jack Gaul** (00:31:35):
And so yeah, like I said, DSs, I think we have two DSs on the mid-market right now that have 30 active pilots that are going smoothly. And then as you scale up and the complexity of the implementation scales, there's a little more hands-on effort that's required to walk that customer over the line. And then it's a give and take on how large is this deal going to be? And we have to be strategic about where we allocate resources.

**Lenny Rachitsky** (00:31:58):
And then what about just more broadly outside of even how much you need to make for a customer? Do you feel like this is something every, let's say AI or B2B SaaS company should be doing? Do you think PMs are cooked, FTEs take over, or is this appropriate for a certain type of business?

**Jack Gaul** (00:32:15):
It's actually not just FTEs. It's something happening in the engineering organization as well. You saw in that report as well that engineer hiring is going down and that's slowing. And so it's an extremely tough market for engineers. I think a lot of the top companies are hiring very strong engineers who also have a strong product sense. And so it's this kind of mutual growth where the engineering team, because they can iterate faster, they can actually take a step back and think about product more. And then you have the D-SWEs and the deployment team who also can iterate on the product quickly. And so they can take a step back and think about the product holistically. I think that's what's driving this, the fact that we can make prototypes so quickly and deliver value to the customer right away. I don't know if PMs are cooked for all products.

**Jack Gaul** (00:33:10):
In our case, with the way that our product is designed, it's useful to have people who are interacting with customers on a higher frequency basis. And the traditional PM role just didn't do that. And so we've had to modify that role, which means we need way more. So product managers I think would be incentivized to join deployment teams. I mean, we're seeing deployment teams at other places as well, things like Sierra, Decagon, a lot of these organizations have some of those, they call those agent PMs or agent engineers. I think deployment as a whole, and different places call it a different org or a different name, deployment as a whole is a very attractive option for product managers where they will see huge impact on the product. It's just kind of the future of where I see the market going.

**Lenny Rachitsky** (00:34:00):
Okay. And that is really interesting. I think some companies call them for deployed PMs actually. So I think a few stats here. One is this report that we'll point people to. PM openings are actually the highest they've been in four years. Of all product roles, it's actually growing fastest. So PM should not be super worried about the future PM. And also this DS role is essentially a PM that is very focused on being at a customer, talking to customers. So if you're an existing PM, feels like a cool career path. You talked about different companies call this role different things, agent PM. So that's cool. There's basically a path for both functions here, engineers to get into deployed engineers, PMs to become deployed strategists. And maybe the trend that we're talking about here is just companies shifting what has historically been what you call PM, which is sitting in an office thinking about strategy, having a user researcher do all this work for you to figure out opportunities and vet ideas. Now it's like you at the customer doing this yourself with an engineer side by side.

**Jack Gaul** (00:35:05):
Yeah. I don't think PMs need to be worried. Builders are only more leveraged now than ever. So if you're a strong builder, you have a strong product sense, I don't think it matters too much what the title of your role is. There will always be a role within tech to build product, right? It's just maybe slightly changing. I remember back in my freshman year of computer science, I was required to read a book in my intro to CS class called the Mythical Man-Month.

**Lenny Rachitsky** (00:35:35):
Classic.

**Jack Gaul** (00:35:35):
Yeah, it's a classic book. And it really opened up my mind into human systems when you're developing software because you have pages on things they never even considered where it's how do we structure teams? Now the problems that they were trying to accomplish or tackle are slightly different than we have now, but how do you structure software teams at scale to build things like operating systems? It's easy if it's one person. Okay, you scale that person to be a hundred. Well, how do you share documentation? I mean, that book even goes into details of should you highlight the changes in a book and you place it near the copier? Should you print out a new version of the changes and put it on every person's desk every day?

**Jack Gaul** (00:36:14):
So it's weird things like that I though were just so fascinating. But I bring that up because development of software back then at things like Dell and IBM is vastly different than it is right now or let's rewind maybe three years. It's very different from three years ago and that is just going to change. So the tech is always evolving. And so I don't think it's anything new that responsibilities and ways that we're operating are changing and that titles are changing as well.

**Lenny Rachitsky** (00:36:43):
Yeah, that's a really good... And there's this theory that why not just hire someone that is great engineer and has product sense and communicates well? The issue is very few people are good at all of those things. It's hard to find someone good at one of those things. And so it makes sense that you can't just have engineers with amazing product sense and that, well, why do you PMs? Because those are hard to find. Usually people are really good at one of those things. And even in your case, you're splitting them up. There's the PME person and the engineer person. So I think that's another element of this. And so I guess just to come back to that, what makes a strong forward deployed engineer, and you can even split them into these three roles you have is communication, great communicator, great product sense, great engineer.

**Lenny Rachitsky** (00:37:29):
That's kind of the things to work at, work on, and you can come into this. If you're wondering, "Should I get into this career? How do I get into this career?"

**Lenny Rachitsky** (00:37:36):
What I'm hearing is you can come at it from just, I am a software engineer and I'm going to become a forward deployed software engineer. I'm a PM, I'm going to move into deployed strategist or agentic PM or whatever. And then I guess any other advice for people that are like, "I want to get into... This is the future. I got to get into this." Say they're in college. Any advice for what they should study? Is it just computer science and whatever PM study?

**Jack Gaul** (00:37:59):
You can never go wrong with a computer science because at the core of computer science is just problem solving and being able to articulate your thoughts in an algorithmic way. I mean, it reminds me of that funny video of the dad sitting with his kids, and I think the dad is a computer scientist and he's like, "Make instructions for how I should make this peanut butter sandwich."

**Jack Gaul** (00:38:20):
And the kids are like, "Okay, grab the knife." And he grabs the knife by the blade. And they're like, "No, no, no, by the handle."

**Jack Gaul** (00:38:24):
And he's like, "Okay, I'll grab it by the handle."

**Jack Gaul** (00:38:26):
And then they say, "Put the knife in the peanut butter."

**Jack Gaul** (00:38:29):
And he drops it handle first into the peanut butter. That illustrates that in order to effectively teach computers to do what we want, we need to be very precise about our language and be able to think about how you would explain a procedure to anybody to make sure mistakes aren't made when executing that procedure. Computer science effectively is just the extrapolation of that process where you figure out what's the best way to search things, which we do on a day-to-day basis. I walk into the kitchen and I'm looking for the forks. I'm doing a process to search the kitchen for forks, and we all do that and we all have learned to do that. Computer science is just the way of like, okay, well imagine there's three million drawers and none of them are labeled. How do you find the forks?

**Jack Gaul** (00:39:13):
So I don't think anybody should drift off of their major of computer science. It's going to be useful in the future that we have. So my vote's computer science. I also think computer engineering is quite cool. Electrical engineering is also quite interesting. Anywhere where you're learning systems thinking, you'll be able to apply that basically to any career path that you choose.

**Lenny Rachitsky** (00:39:38):
Just to double down on that hardware kind of engineering, electrical engineering piece, I'll show this chart also on YouTube as we're talking, but outside of software, the fastest growing role is actually hardware engineering. So there is a massive opportunity there. It's beyond everything, beyond even security engineers now.

**Jack Gaul** (00:39:55):
Yeah.

**Lenny Rachitsky** (00:39:56):
This season's supporting sponsor is DX. Now that everybody at your company is finally using AI, the question that engineering leaders face is no longer are we using AI, but is it paying off? With DX, you can measure and benchmark the impact of AI adoption across your full product life cycle. DX shows you where AI is helping developers and where it's creating new bottlenecks. You can also use it to evaluate AI vendors, monitor costs and licenses and see exactly what's limiting your agents. That's why hundreds of enterprises, including Snowflake, Sony and BNY use the DX platform to measure AI's impact on developer productivity. Visit getdx.com/lenny to get a demo of DX. That's getdx.com/lenny.

**Lenny Rachitsky** (00:40:46):
What does your day-to-day look like? So you get into big company that you work at, mysterious big enterprise company. What does your day look like? Are you coding? Are you talking in meetings all day as just like a forward deployed engineer, a typical forward deployed engineer/deployed software engineer?

**Jack Gaul** (00:41:03):
Yeah, I would say the typical is probably what my role was like rewind four months ago. And I can talk a little bit about my day-to-day, but your day-to-day is you are working across a few what we call pilots, and pilots are where we spin up an instance for the customers to connect their own systems, build in the product and test the product out. And so it might involve jumping on a call to see progress of what have they done so far? How does it meet their business cases? I think this is where communication is key, being able to extract the business processes that they actually care about. Oftentimes these people are coming from using a system like a legacy ticketing system and when they come to us, they'll say, "Oh, I need Serval to do this." Really what they're saying is, "This is how we've done it in the legacy system."

**Jack Gaul** (00:41:54):
And so communication is key to sympathize with them, empathize with what they want, and explain to them, "Hey, that's how you implemented it in that system before, but what is the functional requirement that you have in order to solve the problem? You're talking about the solution in another product. The solution in Serval will be different."

**Jack Gaul** (00:42:13):
And so you have meetings like that to discuss that. During that process, you're continually thinking, "Can I do this in Serval? Can I do this in Serval? Can I do this in Serval?" And if you can't, then that's the moment where you think, "Okay, how do I make Serval more generalizable? How do I build a data type or build a process inside of Serval that is applicable to solve their problem as well as other people's problems so that the next meeting, the next day..."

**Jack Gaul** (00:42:38):
I mean, this is the best part of the role for sure. I'll be on a call on Monday, Monday morning and they're making a request. They say, "We need this."

**Jack Gaul** (00:42:46):
And maybe one of those oh duh moments that I mentioned before. And we have a subsequent call on Wednesday, a check-in, and we jump on that call and like, "Oh, before we start, you were mentioning this on Monday. Here it is in the product. Why don't you share your screen and open up your screen?"

**Jack Gaul** (00:42:59):
And we do reverse demo where they get to click through and see the feature that they requested actually built inside the product live. That's empowering for the FTE, the Serval employee, but it's also empowering for them because they see, "Wow, I came to this company, provided a feature request, and two days later I'm using that feature."

**Jack Gaul** (00:43:21):
They feel like they're being listened to, which they are, because our best features are coming out of requests from our customers. And then second, they feel like they're part of the building process. So Serval isn't some vendor that doesn't deliver on what they ask, that they have just this contractual relationship with. They feel like they're actually co-designing the product because that's what they're doing. They're co-designing the product where they bring us features, and that ranges per customer. There's this notion of taste that really matters when a customer brings features, which again, I'm sure the product management audience is very well aware of.

**Lenny Rachitsky** (00:43:57):
If I had a nickel for every time taste has been mentioned on this podcast.

**Jack Gaul** (00:44:01):
Yes, of course, of course.

**Lenny Rachitsky** (00:44:02):
Which is also very important.

**Jack Gaul** (00:44:04):
Yeah.

**Lenny Rachitsky** (00:44:04):
And we could spend time there. So my PME brain is listening to this and I'm just like, this sounds like a recipe for disaster. You have all these engineers at companies building things they're asking you to build with obviously filters. And that's kind of the question is how do you avoid just building a bunch of this slop of product that does everything everyone wants with this distribution of engineers and PMs at all these companies? What are systems you've put in place, processes, cultural components that help you build something that you're actually proud of and doesn't dissolve into... Devolve? Devolve into just everything for everyone.

**Jack Gaul** (00:44:43):
It's the relationship between the different roles plays a part. The first one I'll get out of the way, which is worth mentioning but doesn't actually solve the problem totally is a very high talent bar. So we have very high requirements for the people that we hire for these roles. So that allows you to have a distributed kind of product motion where each individual is owning a little part of the product in a distributed manner where you don't have this one single council necessarily where one person makes a decision. And the only way to do that is with a high talent density along those axises that I mentioned. Okay, but putting that aside, because once you scale to a thousand people, that will only carry you so far. And so it comes down to the relationship of the different roles. So DSs are hearing all of this feedback from all of these customers that they're working with, and they're thinking about how is this solved in the product? How might a feature be built to solve this?

**Jack Gaul** (00:45:42):
You have the overlay of DS deployed software engineer that will get looped in when DSs think, "Oh, actually this is important. There's a generalizable solution here that would be impactful not for this customer, but my other customers and for the other customers of the person sitting next to me who's another DS, who's another 10 customers."

**Jack Gaul** (00:45:59):
So they loop in a D-SWE to discuss. We work together and decide, should we build this product? And D-SWEs are overlaid across the whole product. So I'm thinking about how does this impact not only this part of the product, but the other parts? How do these work together? I kind of look at it as one other factor of if I decide to build something is related to the time to build. And so if the cycle of building that I can deliver it quickly, really that comes to the depth of the change. Am I touching fundamental data models in the product? Is this mostly a UI change? Can the product basically do it, but I'm just adding a small little additional Boolean somewhere in the product that acts as a toggle? Things like that.

**Jack Gaul** (00:46:46):
If it's deeper, if it's more fundamental, if it's a brand new product suite, then we loop in the pods. And so I'll talk with the pod lead who owns one part of the product and they have a suite of engineers. And the people that we put in place with the pod leads are also very product minded and customer facing. And so I think it's a higher bar across the board and then this new system that we've built where, which it's not groundbreaking in the sense that it's a brand new system. These communications and these processes have basically existed in other forms and other architectures of the product engineering organization, but this new one allows us faster iteration. And you can't get away from the fact that there is a distribution or sorry, there's a distributed aspect, but I think that's actually a strength in many ways. And as we scale, new processes will be put in place once we're a thousand people in the deployment team. You can't have a thousand people merging disparate changes into the product, but for now it's been extremely useful to have this new architecture.

**Lenny Rachitsky** (00:47:53):
Yeah. And these kinds of things, it's never going to be black or white. It's always trade-offs. There's probably downsides to this approach, but the trade-off is as much move a lot faster, you...

**Lenny Rachitsky** (00:48:00):
But the trade-off is much that move a lot faster, you help big companies adopt your product more successfully. The product evolves quickly. So I think it's important to note this isn't going to be like, "Okay, there's zero issues, there's zero things we've shipped that we regret." Talk a little bit more about this pod structure. I forget exactly how that fits in. Is that in-house engineers and PMs that own a section of the product?

**Jack Gaul** (00:48:28):
It's the way that our engineering org, our core eng... Deployment exists inside of eng. And so I report... My boss is actually the CTO. We have a whole deployment team where the DS and the D-SWE live, which I'm also adjacent to. On the core eng, we have pods who own the ticketing part of our system.

**Lenny Rachitsky** (00:48:47):
And they're just in the office working, not at a customer?

**Jack Gaul** (00:48:49):
Correct. Correct.

**Lenny Rachitsky** (00:48:51):
Okay, cool. And so then there's someone that owns a part of the product. And these teams still have no PMs, they're just engineers. Is that-

**Jack Gaul** (00:48:57):
Yes.

**Lenny Rachitsky** (00:48:58):
Wow.

**Jack Gaul** (00:48:58):
That's correct. And we have designers that overlay all parts of the product.

**Lenny Rachitsky** (00:49:04):
Got it. So teams, talk a bit more about that. What is the team? There's an engineer, designer, any other functions?

**Jack Gaul** (00:49:09):
No, just those two.

**Lenny Rachitsky** (00:49:10):
Just those two, engineers and designers. So would you call that the product org or what do you call that?

**Jack Gaul** (00:49:17):
That would be our engineering... Well, I guess-

**Lenny Rachitsky** (00:49:19):
Engineering org.

**Jack Gaul** (00:49:20):
Yeah, we're designers. I would say we don't have a product org in this [inaudible 00:49:26] titled product org, but that's this marriage of this new model where we have deployment and core eng, and our designers who aren't assigned to a pod, they're overlaid and kind of pulled into where we think design... And it goes back to this level of requirement that we have for product sense across all of our engineers, not just core eng, but D-SWE as well.

**Lenny Rachitsky** (00:49:51):
Okay. This is so fascinating. I love this. And what's interesting is there are companies that work this way. No PMs, engineers drive the ship, but they're almost always engineering tools that they're building. They're building tools for people like them. Linear is a good example. They wait a long time to hire engineers.

**Lenny Rachitsky** (00:50:10):
There's a bunch of companies that are like, "We don't need PMs." Claude and Anthropic didn't have PMs for a while. Now there are PMs everywhere. But what's interesting about this is your product is very user-centric and very UX-oriented. Mostly non-technical people use this. And so it's very important that you get the interaction right, the design is great, it all fits together, all these things. And it's working really well. That's what's really interesting about this. No PMs.

**Jack Gaul** (00:50:39):
Well, people join from a traditional PM background as a DS and they're working with the customer every day. And so they are very quickly spinning up to the user behaviors of IT, HR, finance, how they expect the product to work. And so there is this feedback loop. It's just that we've kind of removed...

**Lenny Rachitsky** (00:51:01):
There's basically no central PM in the office. That's a big difference I'm feeling here. They're all sitting at a customer working with a customer or two or five versus in the office just talking to customers occasionally.

**Jack Gaul** (00:51:14):
Yeah. Most DS and D-SWE are in office. So most of them are in the San Francisco office. We have a few in our New York office, but they're going and traveling. I have two colleagues that were the first three FTEs, myself, my friend Spencer, and my friend Derek. Spencer is in London right now on site with a customer. Derek was just in Europe with customers, but they're traveling across the country to different places to do these few day hackathons. But the primary location is out of the home office.

**Lenny Rachitsky** (00:51:51):
Okay. So that's an important clarification. So they're not sitting at a customer constantly, but they're traveling constantly, and constantly they're much more leaned into working side by side with the customer versus locally.

**Jack Gaul** (00:52:05):
Correct. Yeah.

**Lenny Rachitsky** (00:52:05):
Okay. And again, I think this is important. There are PMs, they're just called something different, but they're not traditional PMs and they're much more encouraged, and a big part of their job is working within specific customers, not just relying on user research, not sitting in office all day.

**Jack Gaul** (00:52:25):
I think it has to do with the fact that the product ticketing as a whole is a complicated foundational system for any large enterprise. There are so many decisions that have to be made inside the product that we can't sit here in our ivory tower of San Francisco and make decisions on how you build a ticketing system or an enterprise service management system that are going to run the Fortune 20 companies in the world.

**Jack Gaul** (00:52:53):
We don't have the 20 years IT experience to do that. And so it's a requirement that we meet with those people with 30 years of IT experience who have been working... Even the predecessor to ServiceNow, they've been in the game for a long time and they just intuitively know and we need that information as quickly as possible.

**Jack Gaul** (00:53:13):
And so the disconnect that has historically existed between customer feedback and product manager, we just can't do that because we will make incorrect decisions on how we develop the product. Even if it feels nice, we look at it like, "Oh, this is a good user experience." We might be missing glaring things that are obvious to the people who have been in the industry.

**Lenny Rachitsky** (00:53:35):
Okay. So let me come back to this question again of just who this model is right for. So it's clear that for a ticketing, very integrated workflow enterprise, large company product makes a lot of sense to be very close to the customer, constantly building things that are missing. Is this right? So you mentioned Sierra works this way. What do you think is the pattern of companies that are most likely to succeed in this model versus the traditional approach of PMs, engineers, designers, researchers in an office?

**Jack Gaul** (00:54:11):
I would reframe a little bit on... So ticketing is important because it's the historical record of all actions taken at a company. And so that's the foundation of Serval and that's where we started because it's a requirement. We need to track all work that's being done. But the primary thing we're solving is actually doing the work. So we're building personal AI agents to handle all of these tickets autonomously.

**Lenny Rachitsky** (00:54:39):
Okay. This blows my mind and opens my mind to what you guys are doing now. Basically you're competing with Anthropic is what I'm hearing. Because not to create controversy here, but I get the opportunity here, and people today go to Claude and like, "Do this work for me." And what you're saying here is people are already kind of putting things they need to get done into these ticketing systems. If you just do that for them, that's a big use case of all these foundational models, which is a very cool opportunity.

**Jack Gaul** (00:55:08):
For sure. It's a very exciting opportunity. And one thing I'd call out is where we started for the automation was actually on things people can't do for themselves. So for example, I can talk to Claude all I want to put-

**Lenny Rachitsky** (00:55:21):
For permissions.

**Jack Gaul** (00:55:22):
... permissions in. Yeah. I can't add an alias to my user in Gmail. I can't create a new distribution list in Gmail for the new pod that spun up because we want to schedule meetings. I can't do any of those actions on my own. I can create a ticket in Serval, and the Serval agent who is using the permissions of the IT team because of the way that we orchestrate and build integrations in our system, it can do that with all the approvals that you want.

**Jack Gaul** (00:55:50):
Maybe you want a human approval for something like... The alias example is actually a good one because most organizations would be totally fine with saying everybody gets one alias. You join the company, you can ask for your one token alias and there's maybe some reg expression that we require to follow, nothing profane or something like that. Maybe it's just your first name and if hey, if your first name's already taken, then too bad.

**Jack Gaul** (00:56:19):
There's no way to do that in Google. There's no way to say everybody can only ask for one. With Serval, you build a workflow, you verify, "Does this person already have an alias?" They don't. Cool. "Are they just asking for their first name?" They are. Cool. "Is it taken already?" It's not. Cool. Give them their alias. So now I've expanded the scope in a very restricted way of what a user can do for themselves, which is different than connecting a bunch of personal MCPs and doing my own work, which also Serval can do that as well, but it's both. It's the expansion.

**Lenny Rachitsky** (00:56:47):
There it is. All right. Wow. All right. I'm not an investor in Serval. I wish I were. I feel like people, listeners are like, "Just promoting this company." This is incredible. No, this is awesome. Okay. Okay. Let me ask you a question from your CEO, Jake. I asked him what I should ask you, and kind of doubles down on something we were just talking about, which is how to build stuff that is not terrible with all these engineers all over the place shipping features. So this question is, now that it's easier than ever to build, how do you make product decisions in the field? When do you just build something they need versus push back? I find this particularly interesting in a world where conversations have shifted from, "We can't build this" to "We won't build this."

**Jack Gaul** (00:57:30):
Yes. Your favorite word kind of has to become no, and not all the time, right? Being the person who is building, I think historically a solutions engineer might be sitting with a customer and requests are being made to the solution engineer and they can always fall back on, "Oh, I'll talk to the product team. I'll talk to the engineering team." But when you're the person who might be doing the development for that feature, you don't really have that advantage.

**Jack Gaul** (00:57:59):
And so this goes back to that axis I'm talking about, being able to understand the way the product works fundamentally at a data model level allows you to quickly think about, "Oh, how can I handle this conversation about a feature request?" which is really about solving a pain point the customer has, and convince the customer, "Actually, I'm hearing this feature request, you want it to work this certain way, but really this is the problem you have. We can solve it right now. We just have to reframe it and do it this way." And show them that and say, "This is how it works and this is how you do it in Serval." So there's a lot of pushback on, "Hey, the product is extremely capable in the current state. Let's try it and see how it works in Serval." And majority of the time they're more than happy.

**Lenny Rachitsky** (00:58:46):
This is the communication skills you were speaking of.

**Jack Gaul** (00:58:48):
Now, the second thing is just this distributed manner where everybody's thinking about the product on their own, and that just comes back to internal communication. So I'm talking with the engineers. Deployment all sit on the same floor. And so we're talking with each other continuously, expressing ideas. There's just such a high level of communication and frequency about where the product's going that it's kind of like the gossip protocol, which is a manner of communicating information across distributed systems that you'll learn in your CS class.

**Jack Gaul** (00:59:29):
All machines have a record of state and there's an update to one machine state and how it communicates effectively to reduce latency of a convergence state across all machines where like, "Hey, I've changed the name of this field, make sure everybody is aware of that fact." And so you just need to have strong communication channels internally to make sure everybody's in line with the direction of the company and what actions are being taken.

**Lenny Rachitsky** (00:59:56):
Sounds like a lot of Slack and conversation.

**Jack Gaul** (00:59:59):
A lot of Slack. And my favorite is in-person. That's why we're all five days at the office just talking all the time.

**Lenny Rachitsky** (01:00:06):
What I'm imagining is it must be so tempting just to... There's a massive company, I don't know who you work with, but let's say Apple and they're just like, "We just need this one feature. Come on. We just need to ship, this thing's going to make our lives easier. Just build it for me, please." And it just must be so tempting to be like, "Okay, it's fine. Just another radio button." I don't know. Is there a story there of just like, "Nope, can't do this. I know this will close $100 million contract, but we're not going to do it"? Anything else more specifically that helps you avoid those sorts of traps?

**Jack Gaul** (01:00:35):
That has been my current deployment. No, it's not Apple, but that's basically what my role has been at that customer. And I think you have to build a really strong relationship with the customer. So one of the things that we haven't talked about, and maybe it's along the lines of communication, but the customer has to like you. We hire people who are nice people, who you want to work with, and that's not just who I want to work with internally at Serval, but that our customers like.

**Jack Gaul** (01:01:10):
We have a whole Serval channel called Serval Wins where customers are providing feedback of, "You need to give George a raise because he performed so well," or "Do not take George off our account." So there's a shared love between the customers and the people at Serval, the deployed SWEs and the DSs that they work with. So because you have that strong relationship, you're able to push the boundaries of what you can say no to.

**Jack Gaul** (01:01:36):
Yes, they're demanding this feature and you can push back. And there has to be goodwill between the two parties. I think what often happens is if we firmly do not want to build it, they will escalate it up their management cycle and then it will get to a certain point where their management sees the request that they're making and either they want the request as well and they communicate with us or it goes up our leadership cycle as well.

**Jack Gaul** (01:02:05):
Or their leadership says, "Guys, this is an opinion that you hold that might not even be what our end users who are going to be submitting tickets to Serval want. We should not do this. We don't need to do this. If Serval doesn't want to do this, we'll figure out another way." And that's just holding firm. The only way you can do that is if you have a good relationship with the people you're working with so that you can have disagreements, but continue to work in a productive manner.

**Lenny Rachitsky** (01:02:29):
I love that. And I feel like, as you said, a core part of this, it reminds me of Netflix's culture, which is very high talent density and very high trust. And you can only do that when you hire only people that are very high product taste, very high communication skills. This is such an interesting experiment that we'll see where it goes. Because this feels hard to scale and I imagine there'll be more rules and processes you put in place, but it's working. That's the thing, right? This company is killing it.

**Jack Gaul** (01:03:01):
Yeah, we're growing really quickly. I think the deployment architecture we see at other places that are also growing extremely fast and providing solid product. Yeah, it's super fun to work at a place like this. I think there's a middle ground or you have these two poles that have traditionally existed in the last 15 years. You have these engineers and you have product managers and people who kind of fit in the middle had to choose.

**Jack Gaul** (01:03:29):
I personally found myself in that span, and I think fulfillment and just general life happiness is when what you're doing, kind of like the vector in this life or work space aligns with your skillset when the similarity between those vectors is as high as possible, you get more fulfillment out of life. Nobody wants to be doing things that they aren't good at. Nobody wants to not be doing things that they are good at. And so this new deployment role, I think there's a lot of people who fall into that category that this is an opportunity to actually excel in a way that historical roles didn't allow them to.

**Lenny Rachitsky** (01:04:08):
I don't know if you know this, but I was actually an engineer and moved into product management when I got to Airbnb, and so I went exactly through this transition and actually my original vision was, "I'll be this hybrid, I'll be both, it'll be great." And at a company you cannot. You must fit into a bucket and a career path and a management hierarchy and you can't just say you're this hybrid combo thing.

**Jack Gaul** (01:04:28):
What did you miss when you left engineering and went to product manager?

**Lenny Rachitsky** (01:04:30):
I so missed just the flow... and it may not exist anymore anyway, but just the flow state of building and the satisfaction of solving a problem in code, seeing it work, just the flow state of building and coding, which might have already disappeared too for engineers.

**Jack Gaul** (01:04:48):
Yeah.

**Lenny Rachitsky** (01:04:49):
Oh, man. So it's interesting as you talk about the role, it's like a combination of sales and PM and engineering. Which of those is the hardest piece to find when you're hiring? Is it the hardest to find someone that's strong enough as an engineer? Or going back to your framework, product taste, communication, engineer, what's the hardest corner of the triangle in your experience to find?

**Jack Gaul** (01:05:14):
One thing I would call out is it's my opinion that all communication, and I mean all, email, anytime that you're sending any sort of information in the meta sense to the customer, that is sales, if they haven't paid yet. And even if they have paid because there's upsells, there's expansion. So when I bring an engineer in the historical context, when a product manager would be brought onto a sales call or even an engineering manager be brought onto a sales call, they are selling.

**Jack Gaul** (01:05:45):
Even if they're answering questions, even if they don't think they're selling, they're impacting the emotional state and the mental model that the customer has of the product, and that will impact whether or not the customer buys. So every interaction with customer is selling, regardless of if your title says solution engineers or account executive. So I just call that out. The hardest part in the three, I'm not going to mention the T word, being taste.

**Lenny Rachitsky** (01:06:15):
But that is product sense in a sense, right?

**Jack Gaul** (01:06:16):
It is.

**Lenny Rachitsky** (01:06:17):
Which might be the answer.

**Jack Gaul** (01:06:18):
Yes, yes. Well, that's what I'm saying. The product axis is quite difficult. And I think there are people who have universal product sense or it's more like they have the potential to develop product sense in any vertical. That is an attribute that people have, and that's really hard to judge right away. So you basically have to look at their historical work that they've done and, "Hey, do you think this is applicable? Do they have more of the general problem solving or they just were especially good at consumer tech?"

**Jack Gaul** (01:06:52):
So product is probably really difficult, to understand a solid product sense. I would say next is communication, which is kind of the sales axis. Most of the people we're hiring have not had a sales role or had a role that we would traditionally call sales. Luckily, you don't have to be a salesperson to fit this role. It goes back to that relationship that I was talking about that you have with the customer. The people that I'm working with on a day-to-day basis, they don't look at me as a solution engineer. They don't look at me as a sales rep. They don't look at me as though I'm selling them the product.

**Jack Gaul** (01:07:28):
I am selling them the product because I'm excited about the product. They like me as a person because we get along well and they're excited. So I'm selling it from a value perspective. That's the communication we care about. We don't need people to be closing deals. The moment contracts are involved or pricing is involved, I step back. I'm like, "I don't need to be involved in this. I don't want to be involved in that part of the process."

**Jack Gaul** (01:07:53):
And it's not useful really. You shouldn't have your champion from a relationship perspective, who's this technical advisor to the customer, be involved in any hard conversations. The hard conversations I have are me telling them, "No, I can't build that feature. We should do it a different way," which we can recover from. I can't go into week-long negotiation meetings and recover from that.

**Lenny Rachitsky** (01:08:16):
What's really interesting, as you described, the hardest part of finding a great forward-deployed engineer is actually the PM-y side, which is something I've been predicting would be the hardest thing now that engineering and building has become easier. The part that is harder is what should we build? Is this right? What should we prioritize? How do we say no? Is this right? Is this thing great? Is this ready? The vision, alignment, buy-in. And that's kind of what you're saying.

**Jack Gaul** (01:08:44):
Yeah. Which is why I think more product managers should consider the general archetype of deployment, whether it be at Serval or other places as a career opportunity to make impact.

**Lenny Rachitsky** (01:08:56):
What a twist. The most important hardest part of forward-deployed engineers is the product management element. Twist.

**Jack Gaul** (01:09:06):
Yeah. I think maybe based on the title, it's a twist, but I think your audience will know because I think a lot of your audience are product managers themselves. Go on Twitter. Look at all the people who are building their own products or building their own side products because they're telling Claude to build something, this massive thing.

**Jack Gaul** (01:09:28):
There's a reason product managers have always existed because engineers can build incredibly interesting things, but if it's disconnected from a problem that's being solved, nobody's going to be using it because it's not solving a problem. If it's a solution looking for a problem, you're kind of done from the get-go, and product managers are critical. Product-minded people are critical in that flow.

**Lenny Rachitsky** (01:09:52):
Yeah. There's something about that term that just turns people off when really if you think about what is the skill of being a great PM, it's a lot more interesting and important than just this title product manager. Manager innately is just like, "What are you doing? What are you managing? Do you manage me?"

**Jack Gaul** (01:10:05):
Right, right.

**Lenny Rachitsky** (01:10:07):
Oh, man. Okay. There's a few frameworks and ways of working that you mentioned that you use that you find helpful in your work as a deployed software engineer, FDE. One is something you call counter-excavation.

**Jack Gaul** (01:10:21):
Yes. Knowing the product deeply, not just how the UI works, but how the fundamental primitives work, allow me to guide the conversation that I have with customers when they're making requests. So if I know... I think this is a trap that historically you would find solution engineers or account executives getting themselves into where they guide the conversation with the customer when they make a feature request down a path which is forming the customer's opinion on how a solution should be developed that is out of line with what's capable and what should be built in the product.

**Jack Gaul** (01:10:59):
And now you've been talking about a solution for three weeks and their opinions are only more strengthened in a direction that you could have avoided if you started from the beginning and know, "Hey, which trajectory should this conversation and this mutual building process go?" FDEs and DSs can do that because they know the other side of the mountain.

**Lenny Rachitsky** (01:11:22):
And basically the vision.

**Jack Gaul** (01:11:23):
Exactly.

**Lenny Rachitsky** (01:11:23):
The vision and the strategy. Let me actually ask, I was meaning to ask this earlier, who owns that in the end? Is it the CEO or is there folks under him that own the vision and the strategy of product lines that are the ultimate, "No, we're not doing this," that says, "No, this doesn't fit"?

**Jack Gaul** (01:11:39):
It's Jake and Alex, our CTO and our CEO. So they worked together and it's one of the major reasons why I joined Serval. They worked together at Verkada for around five years as head of product, head of engineering of different product lines, and the business units at Verkada acted as kind of their own independent...

**Jack Gaul** (01:12:00):
Business units at Verkada acted as their own independent business unit, like their own company effectively. So Jake acted as the CEO of the Alarms platform and Alex acted as the CTO of the Alarms platform. And so they worked together designing how the product should look and figuring out how technically it should behave for over five years. And so when we talk about, hey, what's the vision of the company? Alex and Jake have already been doing this together for seven years now, including the time at Serval. So they're just so in sync. It's hard not to provide an answer to this without providing context of Serval. I know your audience wants to just hear generally about product management, but Jake and Alex basically communicated the exact thing we're building in text messages three and a half years ago where at our sales kickoff, they will bring back that text screenshot that defines the vision of Serval.

**Jack Gaul** (01:12:55):
And we really haven't drifted from the initial ideas that they had. We've added things and there's been some modifications, but fundamentally a system of record that tracks automated work done by AI has been at the core since the beginning.

**Lenny Rachitsky** (01:13:15):
Got it. So there's been a clear vision in the sense of what you're building and that makes this analogy you shared of this tunnel from two directions. One end has always been pretty consistent of like, here's where we're heading. We're not changing course.

**Jack Gaul** (01:13:26):
Correct.

**Lenny Rachitsky** (01:13:27):
So that makes it easier. And everyone that comes in imagine is steeped in, here's what we're doing, here's what we're not trying to become.

**Jack Gaul** (01:13:33):
Yeah.

**Lenny Rachitsky** (01:13:34):
Awesome. Okay, another framework that you find helpful is something you call pilots as proof.

**Jack Gaul** (01:13:40):
Yes, this is really useful in growing the company. So when you have a product that's going to touch so many systems, I mean people deploy... And really you're talking about a system of record. So it's not just Serval, it's things like the Salesforce CRM as well. When you're deploying something like that, it's going to tap into fundamental business processes at the company that's purchasing and it's going to drive revenue at that company because of efficiencies that are being gained. And possibly if it's deployed wrong or incorrectly, hinder the success of that company, right? It's not just, hey, here's this tool that allows you to pull information about a customer and populate a CSV so that we can have more effective outreach. Which that's a valuable tool that should be used, but you can test that super easily. There's a lot of products where I can sign up for a free trial online and I can roll out and test the capability with a few checks and then say whether or not it's worth it to buy.

**Jack Gaul** (01:14:42):
Serval is a complicated system that's going to drastically change the way that the business operates that is leveraging Serval and make it more efficient, but make them also rethink how work should be done in the modern age with AI. And so we run pilots. We spin up an instance that's dedicated to them. They connect their sandbox instances and they actually build automations and automate work. And that's what we have found to be successful to prove, "Hey, I know Serval is claiming that we can do a lot. We'll put our money where our mouth is and show you." It also gives us opportunity, and I mentioned this already, to change the product and add features that match their requests. So it's not, "Hey, can Serval solve this problem for me? Oh wow, the company's moving so quickly that they're delivering features that would've taken six months or gotten ignored by my current vendor." And so pilots are an opportunity to have this level of engagement.

**Jack Gaul** (01:15:40):
Oftentimes, we'll go on site too. We'll go on site for a three-day hackathon where they fly people in to their headquarters and we have this just sandbox building environment where people are working with coding tools, which goes back to... We're really building code gen to the rest of the enterprise. So many people have been left out of the Claude code and the Codex because they're like, "Oh, I'm not working on code. Yeah, I use AI." You see those charts where most people are not using AI, they're using it as a search engine effectively. They're not using it to automate work. And Serval's an opportunity to show them, "Hey, actually right now you can use AI and build automations with code that will make your life easier. You don't have to be this software engineer to leverage these tools. You can do it today." And pilots are the method in which we do that.

**Lenny Rachitsky** (01:16:30):
As the more I learn, the more I am optimistic about how well you guys are going to do as a business. Oh my God.

**Jack Gaul** (01:16:36):
That's good to hear.

**Lenny Rachitsky** (01:16:38):
We're recording this on the Day of Anthropics IPO and I'm excited to see where you guys end up. Okay, one more framework that you talk about is something you call match the rigor to the work. What is that all about?

**Jack Gaul** (01:16:48):
This goes back to the depth of the cycle it might take to build a feature. So if it's an oh duh moment and it's a clear like, oh wait, we didn't have a filter on this page. Where we didn't think, oh, people might want to filter the list of entities in this particular page in the system by a certain flag. And you think about it and you're like, wait yeah, of course you should be able to filter that. We just missed it. That's something that the FDE is going to do basically on that call. If the request is going to fundamentally change an underlying data model, maybe it's touching our auth system or it's touching our execution system for workflows, we will loop in the pod lead of the pod that owns that part of the product. And so that is the step function. We basically do a classification because we know the underlying data model and we hear the direct feedback of the customer.

**Jack Gaul** (01:17:47):
We do a classification on our own to say, how much rigor should be mapped to this work and this feature request if we've already decided to do it. And then we allocate the resources to execute. And so the higher rigor for more detailed and more intrusive change to the product is going to be handed off to the pod lead. We might even bring that pod lead on a call to talk about it more deeply with the customer and then they will work on it as a pod to execute and deliver it to the customer as opposed to something that I do in a few hours after the call.

**Lenny Rachitsky** (01:18:20):
As you've been mentioning these examples where you hear something from a customer, prototype, build it and then show it to them. We've had a few people on the podcast that go further and their agent is constantly listening to calls and just builds. It ships a PR by just listening and then here you go, try this out without even asking. Maybe that's the next step.

**Jack Gaul** (01:18:39):
Yes. I think the level of automation and this notion of software factory that is coming up quite a bit, I mean it's incredible and it's wild the pace at which these things are being developed. So we have that internally. I don't have the feature request directly to Granola note to... Pull in the Granola note on a scheduled basis to building the PR yet. I don't have that yet. I still am in the loop to throw things at my agents.

**Lenny Rachitsky** (01:19:13):
For now, for now.

**Jack Gaul** (01:19:13):
For now. Yeah, yeah.

**Lenny Rachitsky** (01:19:16):
[inaudible 01:19:16]. One maybe last question, who are other companies? What other companies are doing FDE really well, investing heavily for deployed engineering?

**Jack Gaul** (01:19:25):
Yeah, the one that jumps out, it's also based in San Francisco, is Sierra. Sierra does it. I think it's a similar model. There's actually something I haven't mentioned yet, which is it depends on what market you're primarily going after. And so we very quickly scaled as high as we could to go after the largest companies in the world. And in that circumstance, it's incredibly valuable to have this FDE role. And so companies that are doing that, FDEs are quite useful. Ramp also has an FDE organization. Ramp actually uses Serval, so we chat with them all the time. Those two jump out at me. Decagon is quite similar to Sierra. They also have this FDE role. And you can't forget Palantir having led the way in this notion of an FDE.

**Lenny Rachitsky** (01:20:22):
Palantir, Ramp, Serval, and Sierra. Some of the fastest, biggest, most successful companies ever. It's a trend here, maybe correlation-

**Jack Gaul** (01:20:29):
The company, the company.

**Lenny Rachitsky** (01:20:29):
... maybe causation. A great list. Jack, is there anything else that you wanted to mention? Anything else you wanted to share? Any last lesson or piece of advice you want to leave listeners with before we get to a very exciting lightning round?

**Jack Gaul** (01:20:44):
Maybe just that the world is changing so quickly, especially for the people in college still. I mean, as I was leaving my last job or as I was finishing my master's and starting to look for companies, there was a little bit of that fear in myself and coding agents were nowhere near where they are today. There was fear of, oh, am I going to have a job?What's the future of work going to look like for me? And I would probably just tell those people to really explore the options that they have available to them. Deployment is a new thing that hasn't existed before. Now, of course, we've talked about FDE has existed at Palantir, but this notion of actually engaging with the customers, that's not a bad thing. I think people might think, oh, this is actually just rebranding of solutions engineers. Which solution engineers is a great career path, but it's not just that.

**Jack Gaul** (01:21:37):
There's actually product enhancement and product building that goes into this deployment role. So it's worth considering. There's so much fun that you can have actually, delivering a product feature that a customer requested the next day. I love coming into the office every single day. I come in most days, not just the five days of the week. So it's just like when you're utilizing your full self and your skillset, you're just going to be happier in your work. And so I would tell people to broaden their horizon on what they're considering to step into.

**Lenny Rachitsky** (01:22:11):
And I imagine part of that as many people listening to this may feel they will not be great at talking to customers, dealing with these sales conversations, pushing back. Any advice there for someone that's like, "I don't think I'd be great at this."

**Jack Gaul** (01:22:25):
Yeah, I would challenge that doubt that people have in themselves. Again, it goes to the three axes and it's... I really visualize this. I mean, I'm sitting in 3D space in this room and one of these axes being product engineering and sale... Not sales, it's communicative ability. The successful people exist in the cloud. So there's a range along each axis and it's a continuum in 3D space of who is going to be successful. So even if you're lower or you feel like you're lower in sales than other people or than average, I wouldn't count yourself out. Because if you spike in another category, it's almost like that would define a vector through this 3D space and the IJ&K. Really what matters in some sense is the magnitude of the vector, not necessarily the direction of the vector. Meaning if you spike somewhere else, you can make up for a deficiency somewhere else.

**Jack Gaul** (01:23:17):
But I just would challenge the doubt people have. Also, being able to sell, and what I'm talking about selling isn't the classic sales account executive, cold calling, just getting people excited about the product is selling. And that's a skill you develop, so don't cut yourself out.

**Lenny Rachitsky** (01:23:36):
Awesome. The other interesting thread here is just thinking about the future of jobs. And an interesting takeaway from this conversation is if the execution of building a thing is becoming easier, the opportunity is getting closer to customers, closer to sales, closer to the business. And it feels like that's a big thread here is just like if you're worried about the future of software engineering, this is an opportunity where there's still going to be a need. At least for now, but there's a need for someone to be close to the customer, connecting AI's ability to just build a thing with customer needs.

**Jack Gaul** (01:24:11):
Yeah. I'm not too worried about the strong technical architects that are software engineers or will be software engineers that are currently in college or early in their career. We will always need those. Otherwise, you get so disconnected from what the software, what Claude and OpenAI are building, the models that you're enacting with, that you can't understand what the product actually does, what the software systems you're building do. So we'll always need those strong software engineers who are technical architects, but it is a time and an opportunity for the generalist who, "Hey, I'm not as strong as that. I'm never going to be that senior architect because along the axes of engineering, my potential is not as far along as that person. But I have a strong product sense and I enjoy talking to people and people enjoy talking to me, and I can understand what they say." So yeah, I think we have just so much more leverage. It's the best time, at least in my lifetime. But also I would say maybe all of tech to be building because you can do so many things.

**Lenny Rachitsky** (01:25:16):
Amazing. Jack, with that, we have reached our very exciting lightning round. I've got five questions for you. Are you ready?

**Jack Gaul** (01:25:24):
I'm ready.

**Lenny Rachitsky** (01:25:25):
Here we go. What are two or three books that you find yourself recommending most to other people?

**Jack Gaul** (01:25:31):
Honestly, I mentioned Mythical Man Month. I always go back to that one. That's top of my list. And I really like Sapiens. Those are older ones, but those have been foundational to the way that I've though. Oh, I actually have a small one. It's technically a paper, but I have it in the form of a book, Claude Shannon's Mathematical Communication. It's basically the start of Information Theory and it talks about sources of information, propagation of information across channels that are noisy or not. It's this little booklet that I have. Well, it's an actual printed book because it's a large enough paper, but those three have been fundamental to the way that I think.

**Lenny Rachitsky** (01:26:08):
Wow, how cool. What a cool spectrum. By the way, Mythical Man-Month feels like we need an AI version of just how many agents is adding agents to your... That actually does improve. Mythical Man-Month classically is the book that taught us that adding people to a project does not make it move faster, makes it slower. And it's interesting, AI is different.

**Jack Gaul** (01:26:27):
I mean, if you think about the movie, Holes, adding more people to dig the same hole only increases a little bit because you can shift out people where someone might get tired and you put somebody in, but they're occupying the same space. So you can't put two people in the hole and have them work effectively. Yeah, I think that's the classic example and it's totally different than what we have right now. Those restrictions fall down. Yeah, there needs to be a new one for how you-

**Lenny Rachitsky** (01:26:54):
Yeah, the command [inaudible 01:26:55]. Now it's like add all the agents, all the subagents.

**Jack Gaul** (01:26:58):
Yeah.

**Lenny Rachitsky** (01:26:58):
Anyway, next question. Is there a movie or TV show you've recently enjoyed recently or even not recently?

**Jack Gaul** (01:27:05):
I think the best season of television, and it's hands down, is the first season of True Detective. I will re-watch that probably every year, once a year. Yeah, it's Matthew McConaughey, Woody Harrelson, just the chemistry that they have. And then there's the famous no cut scene of Matthew McConaughey running through the projects. It's just an incredibly shot film or shot season. So that is my favorite by far.

**Lenny Rachitsky** (01:27:38):
Favorite or most interesting AI product that you have recently discovered or just use often?

**Jack Gaul** (01:27:45):
My top two are... Well, it's the three. It's Wispr Flow. I use Whisper Flow all the time. I'm the number one leader at Serval actually in Wispr Flow work.

**Lenny Rachitsky** (01:27:54):
Oh, wow. Do you have one of those long gooseneck mics?

**Jack Gaul** (01:27:57):
No, I don't. One of the engineers does. I use my AirPods and I get so frustrated sometimes, especially if you're in public and you're trying to be quiet when you're answering and it's misinterpreting. So Wispr Flow, Muse, I'm using Muse on a daily basis. And I'm actually on the fence between Codex and Claude right now. When they launched Astra and I was using computer use, it was amazing, but then Claude's new model came out and so I'm messing around with that as well, but those are my three. Muse is probably my favorite right now by far.

**Lenny Rachitsky** (01:28:29):
Last podcast episode was the hair product of Muse in case-

**Jack Gaul** (01:28:32):
Yeah, I watched it.

**Lenny Rachitsky** (01:28:33):
Awesome. In case people want to explore the story of Muse. And then Wispr Flow, get a free year of Wispr Flow to become a paid newsletter subscriber to Lenny's newsletter, lennysproductpass.com without self plug.

**Jack Gaul** (01:28:45):
I can attest, it's making my life extremely easier and my productivity.

**Lenny Rachitsky** (01:28:50):
There we go. What a value prop.

**Jack Gaul** (01:28:52):
Yeah.

**Lenny Rachitsky** (01:28:52):
Okay, two more questions. Do you have a favorite life motto that you often come back to in work or in life?

**Jack Gaul** (01:28:58):
Yeah, pressure is a privilege. That's the one that stands out for me. Especially working at a startup, we have these deals that... Especially early on when I joined and the rest of the team was smaller, these were make or break. You really thought they might be. In hindsight, they definitely were. These were make or break moments, and it's a privilege to be in the position to have that impact or to do that work. So when I get stressed about there's a particular thing for a particular customer or a certain deal. All of that's good because I get to grow and develop my skills. I think there's things that you should do to have a healthy life. I like to exercise and meditate and to do things outside, and live a life outside of work as well to handle that pressure. But I get to have the pressure, and it's a good thing.

**Jack Gaul** (01:29:52):
The other one is arrive early, walk slow. So I like to not rush through life and just be prepared. So you get there early so that you're prepared, but then you don't have to rush. Sometimes pushing the limit at the airport. I've been getting closer and closer to take off time, but historically I like to get to the airport and walk through and not worry about missing the flight.

**Lenny Rachitsky** (01:30:14):
I am the same.

**Jack Gaul** (01:30:15):
Okay. Yeah.

**Lenny Rachitsky** (01:30:16):
Yeah. Okay. Final question. You mentioned this before we started recording. There's this really unique approach you all take to new hires where they get to go on vacation before they start. Talk about that.

**Jack Gaul** (01:30:29):
Yes. So for new engineers, we have a referral bonus for... So if somebody wants to apply to Serval and you know someone who works at Serval, we have a referral system where each person gets paid out a certain amount on the joining of Serval. For engineers in particular, the refer and the referee get 30K and the referee who's joining gets their first week of work off and 10K to spend on a trip anywhere that they want. The idea being we want people to come in and do the best work of their life. The people that we're hiring are usually doing quite impactful work at their current company, and we want to give them the time to do a reset. Everybody knows the experience when you're joining a new company and you feel bad about asking... At least that's the way I feel. I feel bad about like, "Oh, can I delay my start date?" And then you have to work with your company you're currently working out, put your two weeks notice in.

**Jack Gaul** (01:31:28):
And oftentimes there's this overlap where you're like, "Well, looks like I'm taking a weekend to reset for the new career." We're going to give you that, a full week off, 10K to do any type of trip that you want. It's super exciting. It's fun. I've been sent on a trip through the company, a thank you to the three original FDEs. We got sent on a trip, so it was the prototype of that. It was great. It was awesome.

**Lenny Rachitsky** (01:31:54):
That is awesome. What a fun tradition. Jack, this was awesome. Final question. How can listeners be useful to you?

**Jack Gaul** (01:32:02):
I mean, obviously join Serval. We're hiring.

**Lenny Rachitsky** (01:32:04):
What are you hiring for?

**Jack Gaul** (01:32:05):
Primarily for product managers who might be listening, we're hiring across our deployment team. So that's deployment strategist that I've talked about, that's DSE, there's Deployed Success Engineer. We also have this notion of an automation engineer who also gets deployed to a customer. Those are all the three roles that we're hiring as fast as we can, as many people as we can, where you can have direct impact on the business, both from a product sense. But also financially, how the business functions because we're directly involved in closing deals and adding value to the company. So it's an incredibly fulfilling set of roles. Those are three. Of course, we're hiring across... I mean, literally every single role we're hiring here at Serval. We can't hire fast enough. When I joined, I was the eighth employee and now we're over 200 people in the last two years, and just growing as fast as we can. So anybody listening, there's a role for you.

**Lenny Rachitsky** (01:33:01):
And then where do they apply? Is it serval.com/careers or something like that?

**Jack Gaul** (01:33:04):
Yeah, serval.com/careers.

**Lenny Rachitsky** (01:33:06):
There, nailed it. Okay. We'll link to it too.

**Jack Gaul** (01:33:08):
Yeah.

**Lenny Rachitsky** (01:33:09):
Jack, thank you so much for being here. This was amazing. I learned so much. I feel like we've spawned a new generation of FDEs just from this conversation, so thank you.

**Jack Gaul** (01:33:16):
Yeah, absolutely. Thank you so much for having me. It's been a pleasure.

**Lenny Rachitsky** (01:33:19):
Bye everyone.

**Jack Gaul** (01:33:20):
Bye-bye.

**Lenny Rachitsky** (01:33:21):
Thank you so much for listening. If you found this valuable, you can subscribe to the show on Apple Podcasts, Spotify, or your favorite podcast app. Also, please consider giving us a rating or leaving a review, as that really helps other listeners find the podcast. You can find all past episodes or learn more about the show at lennyspodcast.com. See you in the next episode.
