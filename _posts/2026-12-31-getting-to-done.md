---
layout: post
title: "Getting to Done: How I Utilize AI to Help Finish My Writing (Without Letting Go of the Wheel)"
categories:
  - AI
  - "Software Engineering"
  - "Technical Writing"
tags:
  - "Time Capsule"
  - "2026"
---

Getting to Done: How I Utilize AI to Help Finish My Writing (Without Letting Go of the Wheel)

**Author's Note: This text was initially written in the middle of 2026, it is finalized and published by the end of 2026 where a great many things has already changed. I personally find this content valuable for myself as a time-capsule recollecting my own methods and thinking why I chose to finalize it and post it. I will likely write an updated version in 2027.**

I have been writing blogposts for as long as I can remember. My dream is to one day have something clever enough to say that I can stand on the shoulders of giants and publish something that will benefit humankind, civilization, or both. My biggest problem so far has been the final step: getting from draft to done. In the beginning (and to some degree always), the block was imposter syndrome and fear of re-posting something somebody else already covered. Since then, I feel like it has mostly turned into a blockade at the infamous 80% done. I got a full draft, now I need to polish it and get it out the door (ok, so maybe it’s really the 20% done blocker). The crux for me is two-fold. First, getting someone to review and proof-read from a technical side that I’m not spewing madness (and isn’t missing anything). Second, getting someone who actually knows written language to polish off my ramblings.

Now guess who entered the door; AI did. Using simple AI assistant prompting I have managed to create a workflow that helps me release the bottleneck and writer’s blockade, utilizing AI as a tool to lift and aid me in my creativity and catalyze self-realization.

This post is not intended for anyone in particular, but is mostly a writing excercise for myself - thinking through writing and crystalize the process and workflow for prompting and using AIs. I imagine the thoughts and ideas expressed in this post will be useful for someone trying to get their hands dirty with AI/prompting. I will try to cover the "rig" and the process with tool interaction to a detail that leaves no questions unanswered (I myself find that lacking from most current writing on utilizing LLMs)
I imagine this post might also be instructive to any student of writing who wants to use the added benefit of utilizing LLMs for writing and growing personal skills -  and not just generate "AI slop".

Enough introduction, let us get started with some actual content. First I will introduce my own unique situation, overall process and constraints. Then I will go into detail of the review process, prompts into a final "product". Finally I will reflect on how this process came to be, where I choose not to go and how I am playing with improving the workflow. Happy reading!

## My Writing Process
Happily married, and as the father of three children under the age of 10, my writing processes is very fragmented. I write when the house is asleep or otherwise occupied. Waiting for an appointment or on the toilet. Sometimes I have half an hour or more, sometimes only minutes. I usually don’t know how much time I have when I start.

As a result, my telephone is the primary tool/medium. I use the vanilla notebook app for drafting posts. I have a Seinfeld approach of just doing some thing inside the folder each day. Sometimes I write about the same subject for the fifth time, sometimes I simply add a bullet of a point i want to make. Sometimes I simply collect similar topic drafts into a group. 

At some point I have enough meat on something to have a full draft. This is usually an nth rewrite where I write it top to bottom during a short time.

It is then changed into markdown format and transfered to Working Copy where work is continued. Its markdown preview works wonders and has built-in mermaid rendering - and most importantly, allows me to interface with the repository where my blog is hosted/managed. Everything I need to make a final post.

Now, this is where the process then usually got stuck and where I start utilizing AI for feedback. I mostly use the free tier Github Copilot assistant in my Github app. For now, I do three stages where I ask for different feedback looping until I am satisfied.

- Technical review: proof-reading and reference and fact checking
- Style, form and flow 
- Final review and polish

The prompts differ from each stage as I want different results. 
Normally I keep good yielding prompts around and sometimes I try a few times to tweak 
I’ll now discuss some examples of my self-dubbed "inverse ralph wiggum loop" (I made it up for this post just so I could put it in a heading)

## My inverse Ralph Wiggum Loop
Each of these phases I loop until I think "good enough". The Genie will always suggest _something_ but at some point it is not worth the trouble of switching apps anymore and you know you are done.

Every iteration, I ammend the document, and then I copy paste it in full (don’t worry, I de-activated the use my prompts for training option).

I can usually get away with an "initial prompt" and then i simply intermediate with "i have another iteration of the draft, please provide feedback as before" - sometimes I can tweak the context when it’s suggestions are based on whether I was satisfied with the suggestions or not. Sometimes the context vanishes and I simply begin with a fresh prompt.

### Technical Review

```
i have a blogpost that is nearing completion. I would like a critical review on the information presented from a domain expert in ci/cd and devops - i am not interested in feedback on form but i would like to have highlighted areas that does not make sense, or are contradictory. let me know if you have any questions about this task
```

This prompt was highly effective. It was one of my first attempts, if not the first, at getting the AI to proof-read my content. It flagged areas where I was vague or ambiguous in use of terminology, where I to introduce definition. It also caught discrepancies or overloaded terminology which could be a source of confusion in examples.

#### Framing

```
i have a blogpost that is nearing completion.
```

Being clear about what the text is helps it to give better and concrete advice. I am not sure how or whether it affects the technical review, but for the latter phases I won’t ommit it.


#### Stating the Task and Role
```
I would like a critical review on the information presented from a domain expert in ci/cd and devops 
```

"Critical review" as opposed to just "review" makes it think harder. Also being explicit about the topics in which it should pose as helps. I imagine it otherwise needs to extrapolate that from the content.

#### Scoping
```
i am not interested in feedback on form but i would like to have highlighted areas that does not make sense, or are contradictory. 
```

The more concise you are about a given task, the easier it is to carry out, right?

There a loads of memes on the pleasing nature of Genies - this is just applying that knowledge to do good.

#### Check for Ambiguity/Vagueness

I picked it up somewhere to ask it for clarification when needed. I think it is a good guard-rail as a way of getting fast feedback so I true to include it into my instructions (and sometimes I even do get questions back).

### Style Review
```
i have written a technical article to be used for a blogpost. i would like feedback as from the perspective from a technical writer. i would also like proof-reading based on resources mentioned and like to know where i might make more unsubstantiated claims. I would also like to know if there are "missing" parts, things I should cover here. I would like highlighting where i should define something better or link to one. The text is technical but informal. I will paste and then i would like your feedback. I will then address some of your feedback and paste new iterations.
```

As before, I used
- Context
    - `i have written a technical article to be used for a blogpost.`
- Role
    - `i would like feedback as from the perspective from a technical writer.`
- Task/Scope
    - `i would also like proof-reading based on resources mentioned and like to know where i might make more unsubstantiated claims. I would also like to know if there are "missing" parts, things I should cover here. I would like highlighting where i should define something better or link to one.`

I also tweaked it a little with

#### Intent
```
The text is technical but informal.
``` 

This helps it generate better suggestions, I found that asking for review from a technical writing perspective made it try to remove the human tone/formulations. I previously added who my intendws audience was (e.g. seniors or juniors etc) - I now omit this as I learned to formulate this as part of the introduction instead.

#### Direction
```
I will paste and then i would like your feedback. I will then address some of your feedback and paste new iterations.
```

The Genie has a tendency to home in on particular phrases or paragraphs - it feels like it has something concrete in mind and won’t let go until that exact formulation is there. It reminds me of me when I am at my worst reviewing code. This was an attempt to help it "let go" of the feedback I chose not to incorporate.

### Final Draft Review
```
You are a technical writer and subject matter expert in DevOps, continuous delivery, and trunk based development.
You are to give a final review on the  following text to be published on a personal technical blog.
```

This particular version was short and concise. The purpose was to catch anything outstanding, accidental typos or bad phrasing.
When I am concerned about anything in particular, I can steer it - but steering always comes with the danger of the agent homing in on just those things -- so for a final review I find better results with letting it do its thing and provide me with a safety net catching the typos I have become blind to, rather than getting it to re-think logic.


### Reflection: Applying Feedback (and when not to)
I generally get good results getting suggestions for flow and form with suggestions for segues or highlighting of when my sentences are clumsy, unclear or even ambiguous. I feel I have changed my writing improving my techniques - and also notice how other authors use the medium. When asking about the background for feedback i find the agent is technically strong goes into a mentoring mode. This is the kind of feedback I would seldom get otherwise. As mentioned it can be very rigid and biased towards something concrete - I usually let it suggest an alteration and pick something in between, sometimes I use the feedback to rewrite an entire paragraph or section. For minor changes, it is a great aid helping me with succinct and clear formulations but sometimes it can also help with complete sentences or paragraphs - more often than not, the larger text it starts guessing, the more I don’t think it is capturing what I actually try to say.

It is also clear that when providing references for printed material, it is very strong and can argue for misconceptions or sometimes even calling me out pointing to the wrong material or only if I am interpreting it. I think this is where biasing it for being a subject matter expert comes in handy.


## Conclusion: What I Get Out of This Symbiosis

First and foremost, having a sparring partner helps me get done. Writing is hard work, and I have loads of ideas that I write and rewrite. Once that part is matured, and I finally have something substantial, then next part, the hard part of finalizing just got a great deal easier.

Not only do I get expert advice along the way to improve my writing style, I get proof reading, a mentor, and a sparring partner.

I might not be standing on the shoulders of giants just yet, but one more in the done drawer will get me there eventually.