---
categories:
- business
- cloud
- technology
date: 2026-12-02T09:34:42Z
published: true
status: publish
title: Will AI eliminate engineering?
tags: []
type: post
---

On the one hand, it is not surprising. People build for what they know and understand, so technologists built
their LLMs to be really good at building... technology! It is not surprising that they speak (or spoke) of
AI "eliminating engineering" or "replacing software" or "the SaaSpocalypse" (yes, people used that word, although
I do not believe it ever will make it into the Oxford English Dictionary).

Technology is also particularly useful as the results can be measured: did the software complete the task or not?
What are the performance numbers? How much CPU and memory did it use? This is really well-suited to something
that you want to be able to leave to run independently and then measure the results.

On the other hand, it is somewhat surprising sociologically and psychologically. What sort of person builds
the tool that they believe will wipe out their industry? Past technology innovations, especially coming from the software
industry, tended to make *other* industries more efficient, i.e. replace labour with capital. Excel (and before it, Lotus-123)
eliminated those famous rooms of people calculating the summaries of large businesses. Credit cards eliminated back offices
of credit processors. Email cut into the postal services. We can go on. I am sure there are examples of people
eliminating their own jobs, but it is rare.

The question everyone is struggling with is, will AI eliminate engineering?

My view is that the answer is a resounding no. I do believe it will change the industry, dramatically, over an extended period of time.
But it will not eliminate it, certainly not today. 

Let's start with the second part, the timeline. Even if we argued that AI could replace software engineering, we in the technology sector,
and especially those of us who live deep in "the bubble" of Silicon Valley/San Francisco, Tel Aviv/Herzliya, etc., forget that the rest of the
world moves at an enormously slower pace. The companies *really* spending money on technology - the Goldman Sachs/JPMorgan/Morgan Stanley/Barclays/HSBC/etc
of the financial world, the GE/Boeing/Airbus/etc. of the manufacturing world, not to mention the US Government, UK government and every other one -
will not upend everything because someone in San Francisco's Dogpatch neighbourhood says, "this is the future!"

Sure, they are adopting various parts, cautiously and carefully, subject to compliance and controls and risk management and budgets, not to mention
regulatory approval, and sure, they really *really* want people to advise them what they can and cannot do with it. But they take years if not longer
to make significant changes. Five or six years ago, I worked with a large financial deploying a new system entirely into the cloud. It took a CEO mandate
to make them *not* deploy at least, part, just a small part, maybe these few pieces, pretty please, into their own data centers. Ignore for the moment the
cloud repatriation movement. The cloud had been used by the US Government, including the Department of Defense, for *years* by that point. If this is something
that made sense to put in the cloud (and it did), it still took a CEO mandate to make it happen.

How long do you think it will take for these organizations to start having critical software written by fleets of agents with minimal human supervision?

Let's return to the first question.

Every other improvement in efficiency of a process has led to *increased* demand for the services, not *decreased*. This is known,
famously, as the [Jevons Paradox](https://en.wikipedia.org/wiki/Jevons_paradox) (read it, or Google for some other explanations, or ask your favourite chatbot; it is worthwhile).

Let's assume for argument's sake that software that used to be written by a team of 5 people over a period of 6 months, can now be done by 1 person and $20,000 in token
spend over 6 weeks. Let's even take it as a given that this is production ready, scalable, performant and secure, at least to the level that it would have been
if written by that team of 5. Software just cost a *lot* less than it used to. That doesn't just mean this company doesn't need to hire and manage 5 people for
6 months. It also means that a lot of other projects at that company that did not make sense economically, suddenly do. For that matter, a lot of other organizations
and individuals can start to do things at a cost that makes sense.

For some great examples, check out the [exe.dev blog](https://blog.exe.dev/), with thanks to Roman Shaposhnik, co-founder of [Ainekko](https://nekko.ai), for pointing
them out to me. A number of the exe.dev blog posts write about how them simply writing some complex networking software
when they needed to solve a solution. By writing, I mean, "I planned it out with an agent, and they did it, and it passed all of the tests I cared about,
and I went on vacation, and it was great." They [wrote a new multi-tailnet Tailscale client](https://blog.exe.dev/a-tale-of-two-tailnets), created
[a near-instant distributed DNS server](https://blog.exe.dev/claude-is-not-a-compiler), we can keep going.

Has this happened before? Of course it has! Right here in software.

1. How many people wrote "software" when it was punchcards? A vanishingly small number.
1. How many people wrote software when it was straight machine language? Really small, but larger than before.
1. How many people wrote software when it was assembly? Still pretty small, but at least several multiples of those who wrote machine language.
1. How many people wrote software when we had the first higher-level languages, not to mention the first broadly popular one, C?
1. How many people wrote software when we had easy-to-write (for humans) languages like Python, JavaScript, Perl, PHP, etc.?

With each new level of abstraction, people were convinced that it is the end of software engineering. If it used to take a 3-person team 2 months to write some
machine code, all of those jobs are gone when someone can do it in a week with assembly. And when C came along, and compilers can do all of that? Who needs software
engineers?

Now only did each level *increase* the number of software engineers, in many cases, it increased the number of people doing the lower-level task. As the business task
of writing certain software skills became significantly cheaper, the demand for such skills grew massively, far outstripping the efficiency gains in terms of jobs "lost".

Is it possible that we are wrong, and this will be the end, that Jevons paradox finally will be broken. I don't think so. Every previous stage has heralded a new
"golden age" of engineering. I believe the next one is on its way.

