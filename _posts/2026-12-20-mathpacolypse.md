---
layout: post
title: A Mathpocalypse?
date: 2026-12-20 12:00:00 -0500
categories: []
---

![Mathpocalypse](/images/lean1.jpeg)

Recent advances in generative AI have led to possible solutions to some of the most challenging mathematical problems ever considered. The [Clay Mathematics Institute Millennium Prize Problems](https://claymath.org/millennium-problems/) are a set of seven of the most difficult problems that mathematicians have ever considered. Recent headlines have been filled with news of how different AI models have made dramatic advances in solving these problems. But what does that mean, anyway? Is it like when you were a kid in a high school math class and were told to factor a polynomial, or maybe do long division? In this blog post, I am going to explore this question: How is generative AI being used to solve centuries-old math problems, and does it represent a threat to the discipline of mathematics?

To get to the bottom of that question, we need to take a step back and understand what AI is actually being asked to do. It is not calculating numerical solutions to problems you might find in a typical math book up through calculus. What generative AI is doing is helping construct mathematical proofs. What is a mathematical proof? On page 1 of his text *Analysis with an Introduction to Proof* (Prentice-Hall, 1986), Steven Lay writes, "To be able to understand mathematics and mathematical arguments, it is necessary to have a solid understanding of logic and the way in which known facts can be combined to prove new facts." A proof is, as Dr. Lay states, using known facts in combination to prove new facts.

To a very large degree, this is what separates mathematics from other disciplines like physics, particularly experimental physics, and nearly all forms of engineering. Mathematics can be thought of as a vast collection of facts that can be combined with other facts to create a lattice of knowledge. The study of pure mathematics is, in a way, the study of the sometimes surprising relationships between these facts. It is not really about cranking out solutions to things like the square root of the sum of 2432234 and pi.

I am reminded of an old joke:

An engineer, a physicist, and a mathematician all attend a conference. In the middle of the night, a fire starts on the first floor of the hotel. The engineer, who is sleeping on the first floor, wakes up and sees their curtains on fire. They run to the bathroom, fill an ice bucket with water, throw it on the curtains, and are able to climb out and be rescued. When the fire reaches the second floor, a physicist finds themselves in a similar situation. They wake, see the fire, know of the ice bucket, and immediately grab a sheet of paper to scribble down some equations. Then they run into the bathroom, measure out a precise amount of water, and throw it on the fire. The last drop of water extinguishes the last bit of fire on the curtains, and they too are able to climb out the window and be rescued. Finally, the fire reaches the third floor, where the mathematician is. They wake up and note that the curtains are on fire. They know that there is an ice bucket in the bathroom and water available in the faucet. They jump up and exclaim, "Eureka! The curtains are on fire, but I know that there is an ice bucket in the bathroom and water in the faucet. Therefore, there is a solution to this problem, and I can prove it!" Then they promptly climb back into bed with a satisfied smile and go to sleep.

![Joke](/images/lean2.jpeg)


Anyway, let's take a look at some really simple proofs and how AI can be used to derive them.

## Proof 1: The sum of two odd numbers is even.

The proof goes like this:

An odd number is simply an even number plus one. For example, $$2n + 1$$, where $$n$$ is a whole number. Now, let's consider another odd number and write it as $$2m + 1$$, where $$m$$ is also a whole number. If we add these together, we have:

$$
\begin{aligned}
(2n + 1) + (2m + 1) &= 2n + 2m + 2 \\
&= 2(n + m + 1)
\end{aligned}
$$

Because that is always evenly divisible by $$2$$, we have shown that the sum of any two odd numbers is even.

That is great, but how is AI being used to solve these problems? The answer involves something called [Lean](https://lean-lang.org), which is a kind of programming language for proofs. Lean was created in 2013 by Leonardo de Moura at Microsoft Research. The language is now maintained by the Lean Focused Research Organization (Lean FRO). At the core of Lean is a community-maintained library called Mathlib. This library contains hundreds of thousands of formalized theorems and definitions. The language itself is a way to express and connect these definitions in order to prove new statements, just as Dr. Lay describes proofs.

Lean falls into a class of computer languages that are considered "compiled languages." Basically, this means that you write your program in what is essentially a text editor, and then you use a special program to convert your document into executable code that the computer can run. This process of translation is called "compiling" a program. Anybody who has tried to write compiled code before, like C, for example, can tell you that getting the program to compile and run is where a lot of time can be spent. However, in most, if not all, situations, the value comes from executing the compiled code to solve some kind of problem that people have.

![Even and Odd](/images/lean3.jpeg)

Lean, however, is a very interesting language in that what we are interested in is just getting our program to compile. The reason is that, in Lean, we can express our mathematical proofs. If the code compiles in Lean, then that means that our proof, which is a combination of different mathematical facts, is valid.

### Now in Lean...

To get a sense of this, let's look at how we might write the proof that the sum of two odd numbers is even in Lean. Please feel free to code along. To do this, you can either install Lean on your computer, run it in the Microsoft Visual Studio Code IDE, or use the web version at <https://live.lean-lang.org>.

```lean
import Mathlib

-- 1. The sum of two odd numbers is even
theorem odd_add_odd (a b : ℕ) (ha : Odd a) (hb : Odd b) : Even (a + b) := by
  obtain ⟨m, hm⟩ := ha        -- a = 2*m + 1
  obtain ⟨n, hn⟩ := hb        -- b = 2*n + 1
  exact ⟨m + n + 1, by omega⟩ -- a + b = (m+n+1) + (m+n+1)
```

Let's break this down a bit. The `import Mathlib` statement brings in the definitions and theorems that we already know. This is our base library of facts from mathematics. From this library, we will be using `Odd` and `Even`.

The next line, `theorem odd_add_odd`, states what we are trying to prove. Here we see that $$a$$ and 
$$b$$ are natural numbers $$ \mathbb{N} $$ . `ha` and `hb` are our hypotheses, or a way for us to declare that $$a$$ and $$b$$ are odd. `Even (a + b)` is what we are trying to prove.

The next line is a bit more confusing:

`obtain ⟨m, hm⟩ := ha`

What this does is unpack the fact that $$a$$ is odd. Behind the scenes, Mathlib defines "odd" to mean that there is some number $$m$$ such that:

$$
a = 2m + 1
$$

where $$m$$ is a natural number, that is, $$0, 1, 2, 3, \ldots$$.

The next line does the same thing for $$b$$.

The final line uses the fact that we are trying to show that $$a + b$$ is even. Mathlib defines even as $$r + r$$, so we need:

$$
a + b = r + r
$$

The first part of the `exact` statement tells Lean what to substitute for $$r$$, namely $$m + n + 1$$. That gives us:

$$
a + b = (m + n + 1) + (m + n + 1)
$$

$$
a + b = 2(m + n + 1)
$$

The second part, `by omega`, is a built-in arithmetic checker. It confirms that this equation really does follow from the facts we unpacked about $$a$$ and $$b$$. That check is what makes "it compiles" meaningful: Lean will not accept the proof unless it succeeds.

The last line above shows that the sum of our two odd numbers is two times something.  That two means that the answer is even, and we are done!

That one was fun, but let's consider a more difficult case.  We will do the same thing we did last time, and show the proof first as it is typically presented, and then we will show the proof as it could be written in Lean.

## Proof 2: The square root of 2 is irrational.

For a second example of how Lean can be used, we will prove that the square root of 2 is irrational using a classic logic technique called proof by contradiction.

![Square root of 2](/images/lean4.jpeg)

Suppose that $$\sqrt{2}$$ is a rational number, meaning that it can be written as a fraction in lowest terms:

$$
\sqrt{2} = \frac{a}{b}
$$

Here, $$a$$ and $$b$$ are integers, $$b \ne 0$$, and $$a$$ and $$b$$ have no common factor.

Squaring both sides gives:

$$
2 = \frac{a^2}{b^2}
$$

Multiplying both sides by $$b^2$$, we obtain:

$$
a^2 = 2b^2
$$

Therefore, $$a^2$$ is even. If the square of an integer is even, then the integer itself must be even. Thus, $$a$$ is even, so there is some integer $$k$$ such that:

$$
a = 2k
$$

Substituting this into $$a^2 = 2b^2$$ gives:

$$
(2k)^2 = 2b^2
$$

Therefore:

$$
4k^2 = 2b^2
$$

Dividing both sides by $$2$$ gives:

$$
b^2 = 2k^2
$$

Therefore, $$b^2$$ is even, which means that $$b$$ is also even.

We have shown that both $$a$$ and $$b$$ are even. Consequently, they have a common factor of $$2$$. But we began by choosing $$\frac{a}{b}$$ to be in lowest terms, meaning that $$a$$ and $$b$$ have no common factor.

This is a contradiction. Therefore, our original assumption must be false.

$$
\boxed{\sqrt{2}\text{ is irrational}}
$$

### Now in Lean...

So, how might we go about writing this in Lean? 

Well, all I have to do is translate the above proof into Lean code and if it compiles, great. But... Lean code is hard!  I don't want to spend an hour doing that.  I know...  I'll just have Gemini (or Claude, or GPT 5.6, or QWEN, or ....).

Heck, let's try it.

<pre>
import Mathlib

-- If the square of a natural number is even,
-- then the natural number itself is even.
lemma even_of_even_square {n : ℕ} (h : 2 ∣ n ^ 2) : 2 ∣ n := by
  exact Nat.Prime.dvd_of_dvd_pow Nat.prime_two h

-- There are no coprime natural numbers a and b
-- satisfying a² = 2b².
theorem sqrt_two_irrational_fraction :
    ¬ ∃ a b : ℕ, a ^ 2 = 2 * b ^ 2 ∧ Nat.Coprime a b := by
  rintro ⟨a, b, hab, hcoprime⟩

  -- Since a² = 2b², the number a² is even.
  have ha_squared_even : 2 ∣ a ^ 2 := by
    exact ⟨b ^ 2, hab⟩

  -- Therefore, a is even.
  have ha_even : 2 ∣ a := even_of_even_square ha_squared_even

  -- Write a as 2k.
  have ⟨k, hk⟩ := ha_even

  -- Substituting a = 2k shows that b² is even.
  have hb_squared_even : 2 ∣ b ^ 2 := by
    use k ^ 2
    nlinarith [hab, hk]

  -- Therefore, b is even.
  have hb_even : 2 ∣ b := even_of_even_square hb_squared_even

  -- Thus, 2 divides both a and b, contradicting
  -- the assumption that a and b are coprime.
  exact Nat.not_coprime_of_dvd_of_dvd
    (by norm_num)
    ha_even
    hb_even
    hcoprime
</pre>

BOOM!  Slap that into Lean and see if it compiles.  If there are no complaints, you are golden, and you have just proved that the square root of 2 is irrational.

But why stop there...

## Proof 3: Not every constructible angle can be "tri-sected" using only an unmarked straight edge and a compass.

![Trisected Angles](/images/lean5.jpeg)

It is important to state the result precisely. Some angles can be trisected with an unmarked straightedge and compass. For example, a $$90^\circ$$ angle can be trisected because a $$30^\circ$$ angle is constructible. The theorem is that there is no straightedge-and-compass construction that trisects every angle.  In order to prove the hypothesis, we will use a technique called proof by counterexample.  In other words, we will find an angle that cannot be trisected.  That angle will be that the constructible $$60^\circ$$ angle cannot be trisected.

### Constructible numbers

Begin with a line segment of length $$1$$. Every length that can be constructed from it using an unmarked straightedge and compass is called a *constructible number*.

A fundamental result about straightedge-and-compass constructions states that if a number is constructible, then the degree of its minimal polynomial over the rational numbers must be a power of $$2$$. In other words, its degree must be one of:

$$
1,\ 2,\ 4,\ 8,\ 16,\ \ldots
$$

This follows because each new point in a straightedge-and-compass construction is obtained by intersecting lines and circles. Finding such an intersection requires solving either a linear equation or a quadratic equation. Consequently, each step can increase the degree of the associated number field by at most a factor of $$2$$.

### Assume that a $$60^\circ$$ angle can be trisected

A $$60^\circ$$ angle is constructible because it is one of the angles of an equilateral triangle.

Suppose that it were possible to trisect this angle using only an unmarked straightedge and compass. We would then be able to construct an angle of:

$$
\frac{60^\circ}{3}=20^\circ
$$

If the $$20^\circ$$ angle were constructible, then the number $$\cos 20^\circ$$ would also be constructible. This can be seen by drawing the angle inside a unit circle and projecting its endpoint onto the horizontal axis.

Let:

$$
x=\cos 20^\circ
$$

The triple-angle identity states:

$$
\cos(3\theta)=4\cos^3\theta-3\cos\theta
$$

Setting $$\theta=20^\circ$$ gives:

$$
\cos 60^\circ=4\cos^3 20^\circ-3\cos 20^\circ
$$

Because $$\cos 60^\circ=\frac{1}{2}$$ and $$x=\cos 20^\circ$$, we obtain:

$$
\frac{1}{2}=4x^3-3x
$$

Multiplying by $$2$$ and rearranging gives:

$$
8x^3-6x-1=0
$$

It is slightly more convenient to let:

$$
y=2x=2\cos 20^\circ
$$

Substituting $$x=\frac{y}{2}$$ into the equation gives:

$$
y^3-3y-1=0
$$

Thus, $$y$$ is a root of the polynomial:

$$
p(t)=t^3-3t-1
$$

### The polynomial is irreducible

A cubic polynomial with integer coefficients is reducible over the rational numbers only if it has a rational root.

By the rational root theorem, the only possible rational roots of $$p(t)$$ are $$1$$ and $$-1$$. Checking them gives:

$$
p(1)=1-3-1=-3
$$

and:

$$
p(-1)=-1+3-1=1
$$

Neither value is zero, so the polynomial has no rational root. Therefore, $$p(t)$$ is irreducible over the rational numbers.

It follows that the minimal polynomial of $$y=2\cos 20^\circ$$ has degree $$3$$.

### The contradiction

If the $$20^\circ$$ angle were constructible, then $$x=\cos 20^\circ$$ would be constructible. Multiplying a constructible number by $$2$$ preserves constructibility, so $$y=2\cos 20^\circ$$ would also be constructible.

But $$y$$ has degree $$3$$ over the rational numbers, and $$3$$ is not a power of $$2$$. Therefore, $$y$$ is not constructible.

This contradicts our assumption that the $$60^\circ$$ angle can be trisected with an unmarked straightedge and compass.

Therefore, a $$60^\circ$$ angle cannot be trisected using only an unmarked straightedge and compass. Since even this one constructible angle cannot be trisected, no straightedge-and-compass procedure can trisect every angle.

This is a fascinating proof because it takes the geometric problem, and uses techniques from trigonometry and number theory in the proof.  This is a great example of how this problem in Geometry is related to other mathematical topics.  More on that a bit later.

## Now in Lean...

Anyway, let's look at this in Lean.  (Again, I am gonna have Gemini do it because...  "Lean is mean." Yeah.  I just made that up.)

A complete formalization of straightedge-and-compass geometry is not currently connected in Mathlib to the algebraic theory of constructible numbers. The following Lean 4 code formalizes the decisive algebraic obstruction in the proof: trisecting $$60^\circ$$ would require constructing a root of $$X^3-3X-1$$, an irreducible polynomial of degree $$3$$, but constructible numbers must have degree equal to a power of $$2$$. That last fact is Wantzel's theorem, which the code takes as an assumption rather than proving.

<pre>
import Mathlib

open Polynomial

/-
The polynomial obtained from the triple-angle identity.

If y = 2 cos(20°), then:

    y³ - 3y - 1 = 0
-/
noncomputable def trisectionPolynomial : ℤ[X] :=
  X ^ 3 - 3 * X - 1

/- The same polynomial, with rational coefficients. -/
noncomputable def trisectionPolynomialℚ : ℚ[X] :=
  X ^ 3 - 3 * X - 1

/- X³ - 3X - 1 is irreducible over the integers. -/
theorem trisectionPolynomial_irreducible :
    Irreducible trisectionPolynomial := by
  unfold trisectionPolynomial
  polynomial_irred

/- By Gauss's lemma, it is also irreducible over the rational numbers. -/
theorem trisectionPolynomialℚ_irreducible :
    Irreducible trisectionPolynomialℚ := by
  have hmonic : trisectionPolynomial.Monic := by
    unfold trisectionPolynomial
    monicity!
  have hmap : trisectionPolynomial.map (algebraMap ℤ ℚ) = trisectionPolynomialℚ := by
    simp [trisectionPolynomial, trisectionPolynomialℚ, Polynomial.map_ofNat]
  rw [← hmap]
  exact (hmonic.irreducible_iff_irreducible_map_fraction_map).mp
    trisectionPolynomial_irreducible

/- y = 2 cos(20°) really is a root. (π / 9 radians is 20°.) -/
theorem two_cos_twenty_is_root :
    aeval (2 * Real.cos (Real.pi / 9)) trisectionPolynomialℚ = 0 := by
  -- The triple-angle identity, with θ = 20°
  have h := Real.cos_three_mul (Real.pi / 9)
  -- 3θ = 60°, and cos 60° = 1/2
  rw [show 3 * (Real.pi / 9) = Real.pi / 3 by ring, Real.cos_pi_div_three] at h
  simp [trisectionPolynomialℚ, map_ofNat]
  linear_combination (-2 : ℝ) * h

/- So the minimal polynomial of 2 cos(20°) has degree 3. -/
theorem two_cos_twenty_degree :
    (minpoly ℚ (2 * Real.cos (Real.pi / 9))).natDegree = 3 := by
  have hmonic : trisectionPolynomialℚ.Monic := by
    unfold trisectionPolynomialℚ
    monicity!
  rw [← minpoly.eq_of_irreducible_of_monic
    trisectionPolynomialℚ_irreducible two_cos_twenty_is_root hmonic]
  unfold trisectionPolynomialℚ
  compute_degree!

/- Three is not a power of two. -/
theorem three_is_not_a_power_of_two :
    ¬ ∃ n : ℕ, 2 ^ n = 3 := by
  rintro ⟨n, hn⟩
  cases n with
  | zero =>
      norm_num at hn
  | succ n =>
      rw [pow_succ] at hn
      omega

/-
The conclusion: 2 cos(20°) is not constructible, so 60° cannot be trisected.

Wantzel's theorem (every constructible number has a minimal polynomial whose
degree is a power of two) is NOT proved here. It is taken as an assumption,
named `wantzel`, about whatever `Constructible` means.
-/
theorem sixty_degree_trisection_impossible
    (Constructible : ℝ → Prop)
    (wantzel : ∀ x, Constructible x → ∃ n : ℕ, (minpoly ℚ x).natDegree = 2 ^ n) :
    ¬ Constructible (2 * Real.cos (Real.pi / 9)) := by
  intro h
  obtain ⟨n, hn⟩ := wantzel _ h
  rw [two_cos_twenty_degree] at hn
  exact three_is_not_a_power_of_two ⟨n, hn.symm⟩
</pre>

Wow.  Ok.  Cool!

## So Where Does This Leave Us?

So, as you can see in the last example...  I don't want to write that Lean code.  I could... but it would take forever.  That is where AI comes into play.  Generative AI (GPT, Gemini, Claude, Qwen, etc.) are all able to generate the Lean code to prove certain things. How it does that is really the magic of Gen AI and of the dark art of writing prompts that feed into the large language models that produce the Lean code.

Lately, I have been working on playing Bach’s Cello Suite No. 2 in D Minor on my bass. In doing so, I've come to realize that some of the great works of mathematics are a lot like great musical compositions. Now, I could easily load Suite Number 2 into music-editing software and have the computer play every note correctly, probably with greater precision than I ever will. But that is not the point of playing music.  The point is the experience of wrestling with the music, discovering its structure, and gradually coming to understand what those notes mean.

![MathMusic](/images/lean6.jpeg)

Mathematics may be arriving at a similar moment. Lean, combined with generative AI, can produce complex proofs and verify that every logical step is valid. That is remarkable, but having a computer spit out Lean code, even correct Lean code, is not the same as doing mathematics. Mathematics is not merely the mechanical construction of a proof. It is also the act of finding the right question, forming a conjecture, *understanding* why a result is true, and seeing how it connects to things around it.

For all their power, AI models need something to investigate. The models are, essentially, mathematical functions that have to have some kind of INPUT to act on. We must give them that input in the form of a conjecture, a hypothesis, or at least a direction in which to search. Sometimes they uncover surprising connections along the way, including connections to areas of mathematics that humans had not thought to explore. That does not make mathematical discovery obsolete. It may instead give us a much more powerful way to pursue it. Perhaps mathematicians have been like astronomers working without telescopes, and AI has suddenly placed an extraordinary new instrument in their hands. The telescope does not replace the astronomer. It reveals a larger universe and gives the astronomer more to wonder about.

![Math Telescope](/images/lean7.jpeg)

So, will AI destroy mathematics as we know it? I do not think so. A computer can play Bach, but that does not make music dead. And a computer can produce a proof, but that does not exhaust the meaning or joy of doing mathematics. In both cases, the art lies not only in reaching the end, but in understanding the journey.

--Disclaimer:  Generative AI was used, in part, to create this post, particularly the images.  The selection of the examples, the analogy to music and astronomy, and the spelling and grammar mistakes are all mine exclusively.
