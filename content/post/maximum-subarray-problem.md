---
title: "The Maximum Subarray Problem: From Prefix Sums to Linear Time"
date: "2026-11-10"
draft: true
slug: "maximum-subarray-problem"
description: "A look at the maximum subarray problem, its history, and three C# solutions."
summary: "One classic problem, three solutions, and a question: do we understand the code we rely on?"
categories: ["Technical", "Algorithm"]
tags: ["algorithms", "arrays", "C#", "maximum subarray"]
author: "Ugur Elveren"
---

AI keeps showing up in ordinary parts of my life. I’ve answered a phone call and realized I was talking to AI. When I needed help with a banking issue, customer support turned out to be AI too. After a small car accident, an insurance representative came by with a phone app that used AI to help estimate the damage. These weren’t tech demos; they were just part of services I needed.

I see the same change in software development. It feels like we talk about prompts instead of class diagrams, agents instead of classes, and skills instead of functions. Some developers can work from a command line and get a change reviewed and delivered in hours instead of days. That speed is exciting. It also makes me wonder: if AI helps design, write, and review the code, how much of the solution do we really understand?

That question takes me back to when I moved to a new place. For two months, I relied on my phone’s navigation to get everywhere. Then one day I left without my phone and couldn’t remember the route to a place I’d been many times. I’d followed the directions—turn right, continue, stop—but never paid attention to the route itself. The navigation got me there; I just never learned the way.

I saw something that made me think of this during an interview. One candidate struggled to write a `for` loop and said it had been a long time since they’d written one. Maybe nerves played a part; one interview can’t tell us what’s happening across the industry. Still, it stuck with me. If we stop practicing even the basics, what happens to our ability to reason about the code?

I’m not arguing that we should stop using AI. Faster solutions and easier access to new ideas are good things. But developers still need enough understanding to question an answer. Data structures and algorithms aren’t all of computer science, but they are part of its foundation. I want to revisit a few classic problems and look not just at the code, but at how we get to it—and why one approach can be better than another.

The first one is the **maximum subarray problem**.

## What is the maximum subarray problem?

The problem is simple to state: given an array of numbers, find a **contiguous** slice with the largest sum. Contiguous means you take neighboring elements; you can’t skip a number.

For example, take this array:

```text
[1, 2, 3, -5, -6, 4, 2]
```

There are two answers with the same maximum sum: `[1, 2, 3]` and `[4, 2]`. Both sum to `6`.

Before writing code, we need to settle one detail: can the answer be empty? Here, yes; an empty subarray has a sum of `0`. So if every value is negative—or the input itself is empty—the best answer is the empty subarray. If your version requires a nonempty answer, return the largest value for an all-negative array instead. Either convention works, as long as the code follows it.

If every value is positive, the whole array is the answer.

## Where did these solutions come from?

[Ulf Grenander](https://en.wikipedia.org/wiki/Ulf_Grenander) proposed the maximum subarray problem in 1977 as a simplified model for finding patterns in digitized images. His original problem was two-dimensional: find a rectangle with the largest sum. To better understand it, he studied the one-dimensional version and used prefix sums to solve it in O(n²).

[Jon Bentley](https://en.wikipedia.org/wiki/Jon_Bentley_%28computer_scientist%29) recounts this history in his [1984 article, “Programming Pearls: Algorithm Design Techniques”](https://doi.org/10.1145/358234.381162). He credits [Michael Shamos](https://en.wikipedia.org/wiki/Michael_Ian_Shamos) with developing the O(n log n) divide-and-conquer solution and describes how Shamos later presented the problem at a Carnegie Mellon seminar. [Jay Kadane](https://en.wikipedia.org/wiki/Joseph_Born_Kadane), who attended, came up with an O(n) algorithm. Since any algorithm must inspect the input, O(n) is asymptotically optimal.

The linear-time solution was later derived in other ways. In 1982, [David Gries](https://en.wikipedia.org/wiki/David_Gries) used [Edsger Dijkstra](https://en.wikipedia.org/wiki/Edsger_W._Dijkstra)’s “standard strategy” for developing loop invariants and loops. In 1989, [Richard Bird](https://en.wikipedia.org/wiki/Richard_Bird_%28computer_scientist%29) used algebraic manipulation and the [Bird–Meertens formalism](https://en.wikipedia.org/wiki/Bird%E2%80%93Meertens_formalism) to derive a linear-time solution. Read [Gries’s 1982 paper](https://doi.org/10.1016/0167-6423%2883%2990015-1) and [Bird’s 1989 paper](https://doi.org/10.1093/comjnl/32.2.122) for their derivations.

Each C# method below takes an `int[]` and returns `(Sum, Start, EndExclusive)`. The indices start at zero, and `EndExclusive` is just past the last element, so the result covers `[Start, EndExclusive)`. I use `long` for sums to reduce the risk of overflow. The snippets use C# 7 or later tuple syntax; put them in the same static class and add `using System;`.

## Prefix sums: Grenander's O(n²) solution

The most direct way to solve the problem is to try every possible subarray and add up its values from scratch. There are O(n²) subarrays, and summing each one can take O(n), so this takes O(n³) time. Grenander’s one-dimensional solution improved on that by using prefix sums.

Prefix sums save us from doing the same additions over and over. Store the running total in an array:

```text
prefix[0] = 0
prefix[k] = sum of the first k elements
```

Then the sum from index `left` up to, but not including, `right` is:

```text
prefix[right] - prefix[left]
```

Building the prefix array takes O(n). After that, each subarray sum is available in O(1), so checking all O(n²) subarrays takes O(n²) time overall. The prefix array uses O(n) extra space.

```csharp
public static (long Sum, int Start, int EndExclusive) PrefixSums(int[] values)
{
    if (values is null)
        throw new ArgumentNullException(nameof(values));

    var prefix = new long[values.Length + 1];

    for (var i = 0; i < values.Length; i++)
        prefix[i + 1] = prefix[i] + values[i];

    long bestSum = 0;
    var bestStart = 0;
    var bestEnd = 0;

    for (var start = 0; start < values.Length; start++)
    {
        for (var end = start + 1; end <= values.Length; end++)
        {
            var sum = prefix[end] - prefix[start];

            if (sum > bestSum)
            {
                bestSum = sum;
                bestStart = start;
                bestEnd = end;
            }
        }
    }

    return (bestSum, bestStart, bestEnd);
}
```

The initial `bestSum` of `0` is what lets this version return an empty subarray. So an all-negative array, or an empty input, returns `0` and an empty range.

## Divide and conquer: Shamos's O(n log n) solution

Shamos’s divide-and-conquer solution splits the array in half. The maximum subarray has to be in one of three places:

1. Entirely in the left half.
2. Entirely in the right half.
3. Across the midpoint, with elements in both halves.

We can solve the first two cases recursively. For the crossing case, find the best suffix of the left half and the best prefix of the right half. Add them together, and we have the best subarray that crosses the midpoint.

Finding that crossing subarray takes O(n) time per call, giving us this recurrence:

```text
T(n) = 2T(n/2) + O(n)
```

The recurrence works out to O(n log n). That’s better than prefix sums, but the next solution is faster.

```csharp
public static (long Sum, int Start, int EndExclusive)
    DivideAndConquer(int[] values)
{
    if (values is null)
        throw new ArgumentNullException(nameof(values));

    return DivideAndConquer(values, 0, values.Length);
}

private static (long Sum, int Start, int EndExclusive)
    DivideAndConquer(int[] values, int left, int right)
{
    if (left == right)
        return (0, left, left);

    if (right - left == 1)
    {
        if (values[left] > 0)
            return (values[left], left, right);

        return (0, left, left);
    }

    var middle = left + (right - left) / 2;

    var leftBest = DivideAndConquer(values, left, middle);
    var rightBest = DivideAndConquer(values, middle, right);

    long leftSuffix = 0;
    var suffixStart = middle;
    long suffixRunningSum = 0;

    for (var i = middle - 1; i >= left; i--)
    {
        suffixRunningSum += values[i];

        if (suffixRunningSum > leftSuffix)
        {
            leftSuffix = suffixRunningSum;
            suffixStart = i;
        }
    }

    long rightPrefix = 0;
    var prefixEnd = middle;
    long prefixRunningSum = 0;

    for (var i = middle; i < right; i++)
    {
        prefixRunningSum += values[i];

        if (prefixRunningSum > rightPrefix)
        {
            rightPrefix = prefixRunningSum;
            prefixEnd = i + 1;
        }
    }

    var crossing = (
        Sum: leftSuffix + rightPrefix,
        Start: suffixStart,
        EndExclusive: prefixEnd);

    return Better(Better(leftBest, rightBest), crossing);
}

private static (long Sum, int Start, int EndExclusive) Better(
    (long Sum, int Start, int EndExclusive) first,
    (long Sum, int Start, int EndExclusive) second)
{
    return second.Sum > first.Sum ? second : first;
}
```

Each recursive call halves the input, so the call stack uses O(log n) space. Starting the crossing sums at `0` also handles our empty-subarray convention.

## Kadane's algorithm: the O(n) solution

Jay Kadane’s one-pass solution only needs two running values:

- `endingSum`: the best sum of a subarray ending at the current position.
- `bestSum`: the best sum seen anywhere so far.

For each new value, we can either extend the best subarray that ended just before it or start a new one. If the running sum drops below zero, we throw it away. Keeping a negative sum can only make any later subarray smaller.

Since we allow an empty subarray, the update is:

```text
endingSum = max(0, endingSum + value)
bestSum = max(bestSum, endingSum)
```

Here’s the C# version. It also keeps track of the start and end indices:

```csharp
public static (long Sum, int Start, int EndExclusive) Kadane(int[] values)
{
    if (values is null)
        throw new ArgumentNullException(nameof(values));

    long bestSum = 0;
    long endingSum = 0;

    var bestStart = 0;
    var bestEnd = 0;
    var endingStart = 0;

    for (var end = 1; end <= values.Length; end++)
    {
        endingSum += values[end - 1];

        if (endingSum < 0)
        {
            endingSum = 0;
            endingStart = end;
        }

        if (endingSum > bestSum)
        {
            bestSum = endingSum;
            bestStart = endingStart;
            bestEnd = end;
        }
    }

    return (bestSum, bestStart, bestEnd);
}
```

Here’s what those two sums look like for our example:

| Value | Best sum ending here | Best sum so far |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 3 | 3 |
| 3 | 6 | 6 |
| -5 | 1 | 6 |
| -6 | 0 | 6 |
| 4 | 4 | 6 |
| 2 | 6 | 6 |

After `-6`, the running sum drops to zero. The last two values then bring it back to `6`, tying the earlier result. The code only replaces the best when it finds a larger sum, so it keeps the first answer, `[1, 2, 3]`. The scan takes O(n) time and O(1) extra space. We can’t do better than O(n) in general: to know the answer, we have to look at every value.

## Gries: deriving the loop with an invariant

Gries wasn’t trying to make the solution faster; he showed how to derive the same linear-time scan step by step. In his 1982 paper, he used Dijkstra’s “standard strategy” for developing loop invariants and loops.

A **loop invariant** is a statement that stays true as the loop runs. After processing part of the array:

- `endingSum` is the maximum sum of a subarray ending at the current position, with the empty subarray allowed.
- `bestSum` is the maximum sum found anywhere in the portion processed so far.

When the next value arrives, the best subarray ending there either starts with that value or extends the best one ending at the previous position. The best overall is either the one we already had or this new ending sum. That’s the reasoning behind Kadane’s updates, and it gives us a way to check that the loop is doing the right thing.

I like this way of looking at the solution because it makes us say what the code knows at every step—not just whether it seems to work.

## Bird: deriving a linear solution algebraically

Bird took a different route. In a 1989 paper, he started with the simple brute-force definition and used algebraic manipulation and the [Bird–Meertens formalism](https://en.wikipedia.org/wiki/Bird%E2%80%93Meertens_formalism) to simplify it. The question becomes: what small summary of one segment do we need to combine it with the next?

Allowing empty prefixes, suffixes, and subarrays, we can summarize a segment `X` with four values:

- Its total sum.
- The maximum prefix sum.
- The maximum suffix sum.
- The maximum subarray sum.

If `X` is followed by `Y`, we can combine their summaries:

```text
sum(XY)    = sum(X) + sum(Y)
prefix(XY) = max(prefix(X), sum(X) + prefix(Y))
suffix(XY) = max(suffix(Y), sum(Y) + suffix(X))
best(XY)   = max(best(X), best(Y), suffix(X) + prefix(Y))
```

The last equation handles a subarray that crosses the boundary between `X` and `Y`. Each pair of summaries takes a fixed number of additions and comparisons to combine, so we can process the whole array in O(n) time.

That’s the useful idea here: we don’t need to remember every subarray. We just need a compact summary with enough information to keep going.

## Why study this problem?

This problem isn’t just an interview exercise. It’s useful whenever we can assign a score to each position and want to find the strongest consecutive stretch. In biology, for example, scores can help identify interesting regions in a sequence. [Walter Ruzzo](https://en.wikipedia.org/wiki/Ruzzo%E2%80%93Tompa_algorithm) and [Martin Tompa](https://en.wikipedia.org/wiki/Ruzzo%E2%80%93Tompa_algorithm) studied a related problem involving high-scoring subsequences. We can use the same idea with time-series data to look for unusually active periods. Or take daily stock-price changes: the best subarray gives the largest gain from one buy and one later sell, before fees and other constraints.

What I like about these solutions is that each shows a different way to think. Prefix sums avoid repeated work. Divide and conquer splits the problem into cases. Kadane’s algorithm shows how little state we need for a one-pass answer. Bird’s derivation shows how the right summary can emerge from the problem’s definition.

I know some people will disagree, but I think every computer science graduate should understand the basics—not memorize this particular solution, but be able to define a problem, spot its edge cases, compare approaches, and explain why the code works.

AI can point us toward a solution, just as a navigation app tells us where to turn. But following directions isn’t the same as knowing the route. I want these articles to help us learn the way, not just follow the next instruction.

## Further reading

- Jon Bentley, [“Programming Pearls: Algorithm Design Techniques” (1984)](https://doi.org/10.1145/358234.381162)
- David Gries, [“A Note on a Standard Strategy for Developing Loop Invariants and Loops” (1982)](https://doi.org/10.1016/0167-6423%2883%2990015-1)
- Richard Bird, [“Algebraic Identities for Program Calculation” (1989)](https://doi.org/10.1093/comjnl/32.2.122)
- Walter Ruzzo and Martin Tompa, [“A Linear Time Algorithm for Finding All Maximal Scoring Subsequences” (1999)](https://homes.cs.washington.edu/~ruzzo/papers/maxseq.html)
