---
layout: post
title: Bach Suite
date: 2026-12-20 12:00:00 -0500
categories: []
---

I am taking a break from working on Bach's Suite #2 in D Minor to write down a few thoughts regarding the recent advances involving AI-generated solutions to the most challenging mathematical problems ever considered. The [Clay Mathematics Institute Millennium Prize Problems](https://claymath.org/millennium-problems/) are a set of seven of the most difficult problems that mathematicians have ever considered. Recent headlines have been filled with news of how different AI models have made dramatic advances in solving these problems. But what does that mean, anyway? Is it like when you were a kid in a high school math class and were told to factor a polynomial, or maybe do long division? In this blog post, I am going to explore this question: How does generative AI solve math problems?

To get to the bottom of that question, we need to take a step back and consider the concept of a mathematical proof. On page 1 of his text *Analysis with an Introduction to Proof* (Prentice-Hall, 1986), Steven Lay writes, "To be able to understand mathematics and mathematical arguments, it is necessary to have a solid understanding of logic and the way in which known facts can be combined to prove new facts." A proof is, as Dr. Lay states, using known facts in combination to prove new facts. I am reminded of an old joke:

An engineer, a physicist, and a mathematician all attend a conference. In the middle of the night, a fire starts on the first floor of the hotel. The engineer, who is sleeping on the first floor, wakes up and sees their curtains on fire. They run to the bathroom, fill an ice bucket with water, throw it on the curtains, and are able to climb out and be rescued. When the fire reaches the second floor, a physicist finds themselves in a similar situation. They wake, see the fire, know of the ice bucket, and immediately grab a sheet of paper to scribble down some equations. Then they run into the bathroom, measure out a precise amount of water, and throw it on the fire. The last drop of water extinguishes the last bit of fire on the curtains, and they too are able to climb out the window and be rescued. Finally, the fire reaches the third floor, where the mathematician is. They wake up and note that the curtains are on fire. They know that there is an ice bucket in the bathroom and water available in the faucet. They jump up and exclaim, "Eureka! The curtains are on fire, but I know that there is an ice bucket in the bathroom and water in the faucet. Therefore, there is a solution to this problem, and I can prove it!" Then they promptly climb back into bed with a satisfied smile and go to sleep.

Anyway, let's take a look at a really simple proof and build from there.

Here is a very simple proof. We begin with a statement:

**The sum of two odd numbers is even.**

The proof goes like this:

An odd number is simply an even number plus one. For example, 2n + 1 (where n is a whole number). Now, let's consider another odd number and write it as 2m + 1 (again, where m is a whole number). If we add these together, we have:

$$ 2n + 1 + 2m + 1 = $$
$$ 2n + 2m + 2 = $$
$$ 2(n + m + 1) $$

Because that is always evenly divisible by 2, we have shown that the sum of any two odd numbers is even.

That is great... but how is AI being used to solve these problems? The answer involves something called [Lean](https://lean-lang.org), which is a kind of programming language for proofs. Lean was created in 2013 by Leonardo de Moura at Microsoft Research. The language is now maintained by the Lean Focused Research Organization (Lean FRO). At the core of Lean is a community-maintained library called Mathlib. This library contains hundreds of thousands of formalized theorems and definitions. The language itself is a way to express and connect these definitions in order to prove new statements, just as Dr. Lay describes proofs.

So, let's take a look at how we could write the proof that the sum of two odd numbers is even in Lean. (To do this, you can either run Lean in your own Microsoft VS Code IDE, or you can use the web version at <https://live.lean-lang.org>.)

Here is the code:

```lean
import Mathlib

-- 1. The sum of two odd numbers is even
theorem odd_add_odd (a b : ℕ) (ha : Odd a) (hb : Odd b) : Even (a + b) := by
  obtain ⟨m, hm⟩ := ha        -- a = 2*m + 1
  obtain ⟨n, hn⟩ := hb        -- b = 2*n + 1
  exact ⟨m + n + 1, by omega⟩ -- a + b = (m+n+1) + (m+n+1)
```

Let's break this down a bit. The `import Mathlib` statement brings in the definitions and theorems that we already know. From this library, we will be using `Odd` and `Even`.

The next line, `theorem odd_add_odd`, states what we are trying to prove. Here we see that a and b are natural numbers. `ha` and `hb` are our hypotheses, or a way for us to declare that a and b are odd. `Even (a + b)` is what we are trying to prove.

The next line is a bit more confusing:

`obtain ⟨m, hm⟩ := ha`

What this does is unpack the fact that a is odd. Behind the scenes, Mathlib defines "odd" to mean that there is some number m such that:

a = 2 * m + 1, where m is a natural number (that is, 0, 1, 2, 3, and so on).

The next line does the same thing for b.

The final line uses the fact that we are trying to show that a + b is even. Mathlib defines even as r + r, so we need:

a + b = r + r

The first part of the `exact` statement tells Lean what to substitute for r, namely m + n + 1. That gives us:

a + b = (m + n + 1) + (m + n + 1)

The second part, `by omega`, is a built-in arithmetic checker. It confirms that this equation really does follow from the facts we unpacked about a and b. That check is what makes "it compiles" meaningful: Lean will not accept the proof unless it succeeds.

And we are done.

Clear as mud. It takes some time, I will admit, to sort through that, but once you see how it works, it really starts to make sense.

Now, where AI comes into play is that it is able to generate the Lean code to prove certain things. How it does that is really the magic of AI, and of the prompts that we feed into the large language models that produce the Lean code.

At the end of the day, the Lean code that AI is generating compiles. Great. That means that there are no logical problems with the proof... The challenge, however, is how do we know that what we prompted the model with, or rather what we *intended* to prompt the model with, is actually what is represented in the code?

If we overlook that HUGE issue, the amazing thing showing up in the resulting proofs that AI has coded in Lean is that the AI seems to be able to draw connections from other areas of mathematics to help solve them. This is explained in some detail in the December 2nd episode of *The Rest Is Science* podcast with Hannah Fry and Michael Stevens.

Some of the mathematical solutions that AI is responsible for do or will have a profound impact on the world around us. The Riemann Hypothesis proof may be an example in cryptography, since a deeper understanding of how prime numbers are distributed bears on the security of the encryption we rely on. In the broader history of the world, this kind of thing has happened before. Consider the printing press, the steam engine, the MRI machine, and the atomic bomb. All of these inventions dramatically impacted the trajectory of civilization. And I am sure that AI's impact on mathematics will be no different.

As I have worked on Suite #2 in D Minor on my bass, I have come to realize that some of the great works of mathematics are similar to great musical compositions. I can easily load Suite #2 into music editing software and play it back. Now we are starting to find ourselves with tools that would allow us to program in complex mathematical proofs and have them verified. But the "art," if you will, or maybe the fun, or the spiritual experience of truly understanding these proofs, is where I find the real joy in mathematics. So, will AI destroy math as we know it? Well... just because my computer can play Bach doesn't mean music is dead.

(Note:  In keeping with the subject of this post: I wrote every word myself, and an AI caught my typos. I'm still the one responsible for any mistakes that remain.)
