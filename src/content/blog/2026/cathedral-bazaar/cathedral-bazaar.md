---
author: "Ian Bull"
pubDatetime: 2026-11-27
title: "The Cathedral and the Bazaar, 3 Decades Later"
postSlug: cathedral-bazaar
ogImage: /assets/og_images/cathedral-bazaar.png
featured: false
tags:
 - Software Engineering
 - AI
description: "Rethinking what it means to be responsible for the software we ship."
---

![Cathedral Bazaar](./cathedral-bazaar.png)

_Rethinking what it means to be responsible for the software we ship._

Almost 30 years ago, Eric Raymond wrote [The Cathedral and the Bazaar](https://www.amazon.ca/s?k=cathedral+and+the+bazaar&gad_source=1&hvadid=788534047107&hvcampaign=1682499573&hvdev=c&hvexpln=0&hvlocphy=9001591&hvnetw=g&hvocijid=6421721694206109909--&hvqmt=e&hvrand=6421721694206109909&hvtargid=kwd-299011583245&hydadcr=16079_13869059&mcid=1a4c8ae2307f3183b080fecdd26e524c&tag=googcana-20&ref=pd_sl_236bhbodx2_e), an essay that challenged many of our assumptions about how software could be built.

At the time, the idea that a loosely coordinated group of people on the Internet could produce serious software was still controversial. Open-source software (OSS) was seen as something for hackers and hobbyists. It was fine for personal projects, but _"real software"_ required _"Real Programmers"_.

In 2003, Microsoft's Steve Ballmer questioned the [trustworthiness of open-source software](https://mcpmag.com/articles/2003/10/22/ballmer-open-source-is-not-trustworthy.aspx).

Today, much of the world's most critical infrastructure runs on OSS.

I wonder if we're having the same conversation again.

Over the past two years, I've heard remarkably similar arguments about AI-driven development:

- AI is great for weekend projects, but I wouldn't use it to build production software.
- I wouldn't trust code unless I've read every line of it.
- I'll spend more time reviewing the generated code than writing it myself.
- You are ultimately responsible for the software you ship.

It's that last statement that I find particularly interesting. I've heard it repeated over and over again, often as a justification for why our software engineering practices shouldn't change all that much.

_I agree with the statement, I'm just not sure it tells us what people think it does_.

## The Cathedral and the Bazaar

Raymond described two fundamentally different approaches to software development.

The cathedral represented a carefully coordinated development process. Software was constructed with considerable care, craft and deliberation by individuals or small groups working in isolation, with infrequent releases.

The bazaar represented the seemingly chaotic world of Linux development. People contributed independently, software was released frequently, and the system evolved through continuous feedback.

When evaluated against many of the established software engineering practices of the time, OSS looked like a terrible way to develop software. And yet, it worked remarkably well.

The developers weren't less concerned about quality, they just had a different mechanism for achieving it.

In particular, Raymond explored how frequent releases and a large community of contributors fundamentally changed the economics of finding and fixing bugs.

I think it's worth revisiting some of these ideas in the context of AI-driven development.

## You Are Ultimately Responsible for What You Ship

_What does this actually mean?_

Does it mean that I should carefully inspect every line of code before shipping? Should I be embarrassed when someone discovers a bug in my software? Should every design be carefully considered and every implementation stand the test of time?

Or does it mean that I should understand what I've shipped, be available when something goes wrong, and be prepared to fix it?

These are two very different interpretations of responsibility.

Imagine I've shipped a new dashboard and a customer discovers that one of the columns isn't sorting correctly. I reproduce the problem, fix it, add a regression test, and deploy the fix ten minutes later.

Was I irresponsible for shipping the original implementation and would spending another day reviewing the code have been a more responsible use of my time? Is there any guarantee that I would have even found the issue?

Now imagine that the bug resulted in a customer being charged twice. Suddenly, I'm much less comfortable with that same development process.

In both cases, I'm responsible for the software I shipped. But the way in which I exercise that responsibility is different.

**"You are ultimately responsible for the software you ship" is a statement about ownership, not software engineering methodology.**

This tells me that I own the consequences of shipping a change. It doesn't tell me whether I should personally inspect every line of code, invest in automated verification, release incrementally, or build better mechanisms for detecting and correcting problems.

These are engineering decisions and they should be informed by the consequences of getting things wrong, the cost of establishing confidence, and the cost of making changes.

AI is changing the economics of many of those decisions, it doesn't change who is ultimately responsible for them.

## Given Enough Eyeballs

One of the most interesting ideas in Raymond's essay is Linus's Law: a sufficiently large and diverse group of people examining a problem can make even difficult bugs easier to find and fix.

A problem that might take me several days to understand could be immediately obvious to someone else with a slightly different background.

For most of my 25 year career, bringing additional eyeballs to a problem has been expensive. Every hour another engineer spends examining my code is an hour they're not working on something else.

What happens when some of those eyeballs belong to AI agents?

I can have one agent examine a change for concurrency issues, another look for security problems, and another investigate whether the implementation actually satisfies the original requirements. I can have agents construct test cases, explore edge cases, and compare alternative implementations.

And I can do this for virtually every change I make!

Of course, having ten instances of the same model examine a piece of code isn't necessarily equivalent to having ten independent engineers examine it. The agents may share the same assumptions and the same blind spots. Getting ten agents to agree that an implementation is correct isn't particularly useful if they're all wrong for the same reason.

But the economics of bringing additional scrutiny to a problem have changed considerably.

I'm particularly interested in what happens when we invest some of the time we currently spend manually reviewing code into developing better mechanisms for verifying it.

## Release Early, Release Often

Another central idea in Raymond's essay was the importance of frequent releases. We now call this CI/CD, but 30 years ago this was unheard of.

The sooner software was released, the sooner people could use it, discover problems, and contribute to its improvement and this is particularly interesting in the context of AI.

If I can implement a feature in an afternoon and correct many of its problems in minutes, how much time should I spend trying to anticipate how people will use it?

I've spent a considerable amount of my career in discussions about how a feature should work, only to discover that many of our assumptions were wrong once someone actually started using it.

Historically, we had good reasons for having those discussions as implementing the feature was expensive, and changing it afterwards was often even more expensive. But if the cost of implementing and changing the feature decreases, the relative value of getting feedback increases.

There is a cost associated with shipping a bug, but there is also a cost associated with delaying a release. _And there's an even larger cost associated with building the wrong thing._

For some changes, the responsible thing to do is spend another week verifying the implementation. For others, it's to get the software in front of people, observe how they use it, and be prepared to make changes.

I don't think we should paint every change with the same brush.

## Moving the Cathedral

One of the things I find most interesting about AI-driven development is how it changes the cost of structural changes.

Consider an abstraction that has found its way into several hundred files across a codebase.

Historically, replacing that abstraction might have required a team of engineers working for weeks. Given that cost, it made sense to spend considerable time discussing the abstraction before introducing it.

Today, an AI agent might be able to perform much of that refactoring over a weekend.

We still need to establish that the behaviour of the system is correct. We still need to understand the implications of the architectural change. But much of the mechanical work involved in making the change has become much cheaper.

This changes how much time I'm willing to spend discussing certain architectural decisions upfront.

If I can replace an abstraction in an afternoon once I understand the problem better, perhaps I'm better off introducing something simple and learning from it.

We often talk about architectural decisions as being either one-way doors or two-way doors. I suspect many of the decisions we've historically considered one-way doors were simply expensive two-way doors.

Of course, there are decisions that remain genuinely difficult to reverse. Once we've exposed a public API, migrated customer data, or established a contract with another system, changing the implementation might be the least of our problems.

But I think it's worth revisiting which of our architectural decisions actually fall into that category.

## We Already Ship Code We Haven't Read

Imagine telling an engineer in the late 1990s that they were ultimately responsible for the software they shipped, and therefore they needed to personally read every line of the open-source software they included in their product.

Today, that would be an extraordinary position.

The software I build depends on operating systems, compilers, databases, networking libraries, container runtimes, and hundreds of other pieces.

_Hot Take:_ I haven't read every line of Open-Source Software I've shipped.

Yet I'm responsible for the systems I build.

Over time, we've developed mechanisms for establishing confidence in software we didn't write. We rely on testing, documentation, operational experience, community reputation, security analysis, and an understanding of the contracts between components.

The adoption of open-source software didn't change who was responsible for the systems we built. It changed the mechanisms through which we exercised that responsibility.

There is, of course, an important distinction between depending on a mature open-source library and introducing AI generated code into an application. The library may have been running in production environments for a decade. The generated code may be ten minutes old.

We need to account for that difference.

But I don't think it follows that personally inspecting every line of the new code is the only way to establish confidence in it.

As I discussed in [Code Reviews Are the Wrong Abstraction](https://ianbull.com/posts/change-reviews), I'm increasingly interested in reviewing the change rather than reviewing the code.

I can read every line of an implementation and still completely misunderstand its impact on the system.

## Responsible Engineering

Many of the software engineering practices we've developed over the past several decades are extremely valuable. But it's worth distinguishing between the principles behind those practices and the practices themselves.

Reading code is one way to establish confidence in an implementation. Extensive upfront design is one way to reduce the cost of future changes. Infrequent, carefully coordinated releases are one way to manage operational risk.

None of these practices is inherently synonymous with responsible engineering.

When I'm preparing to ship a change, I'd like to be able to answer a few questions:

- What behaviour am I changing?
- What evidence do I have that the new behaviour is correct?
- What are the consequences if I'm wrong?
- How will I discover that something has gone wrong?
- How difficult will it be to reverse or correct the change?
- Am I prepared to maintain it?

Depending on the answers, I might spend several hours carefully inspecting an implementation. I might invest in additional automated verification. I might introduce the change behind a feature flag. Or I might simply ship it.

A 10,000-line mechanical refactoring could require considerably less human scrutiny than a three-line change to a payment calculation.

If our development and review process doesn't account for that, I'm not sure it's a particularly good mechanism for exercising responsibility.

I'm also not convinced that spending more time reviewing code is necessarily a sign of greater responsibility. If I spend an afternoon inspecting a relatively low-risk implementation rather than improving our ability to detect and recover from production failures, have I actually made the system more reliable?

These are the trade-offs I think we should be discussing when we talk about responsible AI-driven development.

## Not Everything Is a Cathedral

There are parts of our systems that deserve thought, verification, and a great deal of human attention. The cost of getting these things wrong hasn't changed just because the cost of writing the code has.

But I wonder how much of what we currently build as _cathedrals_ could be developed more effectively as _bazaars_.

One of the great accomplishments of the open-source movement was demonstrating that software developed in a fundamentally different way could still be reliable, maintainable, and suitable for serious commercial use.

I don't think that responsibility has changed much in the past 30 years.

But I certainly hope our software engineering methodology has.
