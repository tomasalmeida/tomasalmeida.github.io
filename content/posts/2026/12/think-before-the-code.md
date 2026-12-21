---
title: "The problem, the customer and the pain"
date: 2026-12-20T12:00:00+01:00
draft: false
tags: ["engineering", "product-thinking", "ai"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

Many conversations I have about Kafka start with a solution. Someone asks how to increase the number of partitions, or if a topic can keep its records for one year, or how many brokers to add. Usually, my answer to this questions is another question: what do you want to achieve, and who is waiting for it?

It sounds like a tentative of deviation, time gathering, and sometimes it is, but not really. I really think it is the most useful thing I can do. Giving the commands or the explanations are easy, understanding the real problem is a way harder.

![From chaos to success: a developer with a tangled head talks to the customer, shows a prototype, iterates and delivers a happy result](think-before-the-code.jpg)

## The problem and what I propose

**The problem.** Code is cheap now. With an AI assistant, I can get a working implementation in minutes, so it feels wasteful to stop and think first. It is easier to ask for code and see what happens. The result is that we skip the hard part: understanding the problem. We build fast, but we may build the wrong thing, for a person we never talked to. The cost did not disappear. It moved from writing the code to reviewing it, running it, and fixing a solution nobody needed. 

> When an assistant does not know what we want, it guesses, and the guess looks sure of itself.

### The questions

Before we talk about solutions, we answer three questions, in this order:

1. What is the pain, and why does it hurt? This is about the problem, not about how to solve it.
2. Who has this pain? This is our customer, a real person we can talk to.
3. What would make them happy? How would they know the pain is gone?

Only after this we look for a solution. Then, fail fast: test your doubts with the cheapest experiment you can find, and decide before you start what result would make you stop. Cheap code makes this easy, and that is good. But a fast experiment only helps if we know which problem it is for.

## A tail of failure

I was designing an internal tool, and the design did not work. I tried a few ideas and none of them felt right. It took me too long to understand why: I did not know who would use the data, or what they would do with it.

Without this, every decision was a guess. Should the data be detailed or summarized? Should I calculate it in backend or frontend? Which fields matter? A real user can answer these questions. An imaginary user cannot. I was improving a solution for a problem I had not written down.

The fix was not a better design. I had to find the people who would use the data and ask what they needed. After that, most design questions were easy to answer. I just did not know the real pain.

### Understand the pain, not the solution

"Reduce Kafka's footprint" is a request for a solution. In [Reducing Kafka's Footprint](/posts/2026/09/reducing-kafka-footprint/) I wrote that this question comes up when a cluster is growing, when a platform team reviews capacity, or when an architecture must be more efficient. These are different pains. Each one needs a different answer, and none of them is about Kafka itself.

So I try to understand the pain first. What is not working today? Why does it matter? What does it cost: money, time, risk, or someone's patience? If I cannot explain why it hurts, I am not ready to talk about solutions. The same is true for a request like "add more partitions" or "keep the data for one year".

## Who is your customer?

I use the word "customer" in a wide sense. Nobody has to pay. It is the person who will use, read or operate what you build, or who will get a call at night because of it.

For my internal tool, the customers were the people using the data, and I never gave them a name. For a platform team, the customer is the developer who creates a topic and often cannot see the cost of that choice. I wrote about this gap in the footprint post. It is a customer problem before it is a technical problem. For a test, the customer is the person who reads the failure message in a pipeline six months later.

When you name the customer, two things get easier. You can ask them what they need. This sounds obvious, but we skip it all the time. And you can say no, because a feature that no real person needs is usually a feature nobody will use.

Sometimes I pick the wrong person. That is fine. It is cheaper to find out early than after the release.

## What would make them happy?

The last part is the one we forget most. Once we know the pain and who has it, we ask how they would know it is solved. What would they see or feel? What would they stop doing?

For my internal tool, the answer came from the people using the data, not from me. For a Kafka cluster that is growing, the answer could be a lower bill, more free capacity, or fewer alerts. These are different results, and a good solution for one can be useless for another. When we can describe "happy" before we start, we can also see later if we reached it. We write it in a few sentences, in the customer's words, not ours.

"Happy" does not mean perfect. The customer does not need the full solution on the first day. If we reduce the pain a little, that is already a victory, and it is better than a perfect answer that arrives late. Then we ask again: is it better now? What still hurts? 

> <a href="https://goalsandprogress.com/progress-over-perfection-practices/" target="_blank" rel="noopener noreferrer">Progress over perfection</a> also keeps us honest, because each small step gives the customer a chance to tell us if we are going in the right direction.

## Fail fast, but know what you are failing at

Fail fast is good advice, but it is easy to use in the wrong way. If nobody understood the problem, a fast failure teaches you little. The prototype broke, but was the idea wrong, or only the prototype?

### when to fail fast
A customer once asked me a question and I was not sure about the answer. I also had my own doubt. Instead of discussing it for a long time, I built a demo to test it. It was fast, I could repeat it many times, and the customer was happy with the result. In that case, I was not wrong, my assumptions were right. But it would have been just as useful if I was wrong: a small, cheap experiment with one question, and an answer I could show instead of argue about. That only worked because we had a real problem, a clear customer, and a clear idea of what the customer wanted to achieve.

> Before you build anything, decide what result would make you stop. It is much harder to agree on this after two weeks of work.

Failing fast is also a property of systems, not only of teams. [KIP-937](/posts/2026/08/why-kip-937-is-important/) is a good example. A producer can send a timestamp in nanoseconds instead of milliseconds, and a topic can fill with records dated centuries in the future. If the broker accepts them, the mistake stays hidden until retention stops working, and then someone must look back through weeks of data. If the broker rejects the record, the producer team sees the error on the first bad send, close to the line that caused it.

> One warning. Failing fast means making your mistakes where they are cheap: a demo, a script, a temporary branch, a conversation. It does not mean shipping broken things quickly and calling the incident a lesson.

## Final thoughts:

### Code early is fine

I am not saying you should never write code early. The demo above is code, and it helped. What matters is that it was an experiment with one question, and I was ready to delete it. Deleting is the hard part. When code exists, people start to defend it.

I cannot state how much definition is enough before starting. A few sentences, a excalidraw, some aggreement are my usual answers, but I am not sure it works for every team or every size of problem.

### What to remember

* Code is cheap now, so the hard part is understanding the problem, not writing the solution.
* Start with the pain: what hurts, and why it matters. Do not start with the solution.
* Find the customer, a real person you can ask.
* Describe what "happy" means for them, in their words. Reducing the pain a little is already a victory, and progress is better than perfection.
* Fail fast, but only when you know what you are testing. Decide before you start what result would make you stop.
* Coding early is fine if it is an experiment with one question, and you are ready to delete it.
