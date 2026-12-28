---
title: "Can Rational Individuals Form Knowledge as a Group?"
description: "Individually rational judgments can hinder collective knowledge formation. I look at information cascades and epistemic diversity."
publishedAt: "2026-12-28T12:58:00+09:00"
---

Relying on other people’s judgment can be a rational way to gain knowledge we could not obtain on our own.
But when several people are investigating the same question and trying to reach a conclusion, is it still desirable for each person to rely on the others’ judgment?

## Information Cascades

[Bikhchandani et al. (1992)](https://doi.org/10.1086/261849) discuss what they call an information cascade, a situation in which observing what others did before you makes it rational to do the same, regardless of the information you have.

Suppose five engineers decide in turn which of two technologies, A or B, is more suitable.
Assume that exactly one is the right choice and that both are equally likely to be right at the outset.
Whichever technology is right, the engineers’ findings are independent of one another, and each person’s findings point to the right choice with the same probability (greater than 50% and less than 100%).
Using only their own findings and the choices of those who went before them, each engineer picks the option more likely to be right. If the probabilities are equal, they follow their own findings.

| Engineer | Own findings | Choice |
| --- | --- | --- |
| First | A | A |
| Second | A | A |
| Third | B | A |
| Fourth | B | A |
| Fifth | B | A |

If the second engineer’s findings had favored B, the first engineer’s choice and the second engineer’s own findings would have carried equal weight, so the second engineer would have chosen B.
The third engineer can therefore infer from the first two choices that both engineers’ findings favored A.
That makes A the rational choice even though the third engineer’s own findings favor B.
The fourth engineer knows that the third would choose A regardless of which option the third engineer’s findings favored, so the third engineer’s choice offers no new information.
The fifth engineer chooses A for the same reason.

So even though all five engineers choose A, the findings of three of them favor B.
Individually rational decisions can leave some of the group’s information unused in later decisions.

## Epistemic Diversity

When a group solves a problem, the information each member has and the way they search for a solution both shape the outcome.

[Hong and Page (2004)](https://doi.org/10.1073/pnas.0403723101) use the term *functional diversity* for differences in how people frame a problem and search for solutions.
Using a mathematical model, they identify conditions under which a randomly selected group can find a better solution than an equally large group selected for individual problem-solving ability.

The problem must be difficult enough that no one can always find an optimal solution alone. For every suboptimal solution, there must also be someone in the population who can improve on it.
The model also assumes that the group keeps searching as long as one of its members can improve the current solution, and that there is a unique search method that yields the best individual performance. There are conditions on the number of candidates and the size of the group as well.
Under these conditions, if the most capable individuals use similar search methods, there is an advantage to bringing together people who search in different ways.

This does not mean that diversity is always more important than ability.
We need to distinguish how well someone solves a problem on their own from how much they can contribute when solving it with others.

## When to Hear Others’ Judgments

I considered two ways a development team might choose a technology. One is to share the judgment of a member with deep expertise at the outset. The other is to have each member consider the question independently, then bring their conclusions and reasons together.

If one team member clearly has deep expertise in the area and the team can draw on that knowledge to address the problem, I would choose the first approach.
If the problem is unfamiliar to the group, I would choose the second so that we can draw on each member’s perspective and way of searching for a solution.

The studies I read do not directly establish whether this is a sound way to choose between the two approaches.
Still, when making decisions as a group, I want to consider how we gather information and search for solutions alongside how capable and rational each person is.
