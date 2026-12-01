---
layout: post
title: "Solving a 2×2 Rubik’s Cube in Prolog"
author: "AI-generated"
---

## AI disclosure

> If I wrote this myself, I'd have never wrote it. I'm writing this with AI simply because I've always wanted this as a blog post.
>
> Cailyn Sinclair

At university, I took a course on functional programming languages. I learned Standard ML (SML) and Prolog there. Neither language was mainstream, but both sparked my love of programming languages.

Prolog is a logic programming language. Logic programming uses facts and rules to answer questions. Functional programming applies functions to values to build results. I fell in love with Prolog because I described what made an answer valid, then asked Prolog to find it. I did not have to write each step of the search.

I can ask whether 2 + 2 equals 4. I can also describe the rules of a word problem or a Sudoku puzzle, then ask Prolog to find values that satisfy them. I saw how to use the same idea to solve a Rubik’s Cube.

A 3×3 Rubik’s Cube has about 43 quintillion legal positions. A simple search needs rules that skip most possible turn sequences. I started with a 2×2 because its state is simpler to describe. My solver still slows down when an answer needs more than seven moves.

## How I represent the cube

A 2×2 cube has eight corner pieces. I track seven because the last corner’s position and twist follow from the other seven. I store each state in two lists. The first list records which piece sits in each tracked position. The second list records how each piece is twisted, with a value of 0, 1, or 2.

I leave the down-back-left corner out of my lists and treat it as fixed. I use turns on the upper face (`U`), right face (`R`), and front face (`F`). These turns leave the fixed corner in place. I do not record how the cube is rotated in my hands, so I can solve it in any orientation. In the solved state, each tracked piece sits in its matching position, and each twist value is zero.

## How Prolog searches for a solution

A relation describes how values connect. In my script, `move(Before, Turn, After)` connects a state before a turn, the turn, and the state after it. When I provide a state and a turn, Prolog can find the next state. When I leave the turn unknown, Prolog can search for a turn that matches the rules.

I define three moves for each face: a clockwise quarter turn (90 degrees), a half turn (180 degrees), and a counterclockwise quarter turn. I encode them as `1`, `2`, and `-1` in each move list. That gives nine turns across `U`, `R`, and `F`. Each move rule cycles four corners. A `U` turn carries the corners’ twist values with them. A quarter turn of `R` or `F` also changes some twist values.

My `solve` relation first tries lists with one turn, then two, then three, up to eleven turns. Backtracking means returning to an earlier choice and trying another turn. Prolog uses it when a move sequence does not reach the solved state. Since I test shorter lists first, the first answer uses the fewest moves in this model. A half turn counts as one move.

My `doMoves` relation rejects two turns of the same face in a row. I can combine `U U` into `U2`, or cancel `U U'`, so those pairs cannot appear in a shortest solution. The search does not remember states that it already reached, so different turn sequences can still lead to the same state. My project README notes that the search slows down for answers longer than seven moves.

## Try a two-move scramble

From the repository directory, I load the file with `swipl -s 2x2.pl`. Then I ask Prolog to scramble the solved state with `U` and `R2`, and to find a path back:

```
?- solved(Start),
   doMoves(Start, [['U', 1], ['R', 2]], Scrambled),
   solve(Scrambled, Moves).
```

Here, `doMoves` applies `U` and then `R2` to the solved state. The solution is `R2 U'`, represented as `[['R', 2], ['U', -1]]`. Prolog prints each length it tries, so I see it check one move before it finds the two-move answer.

The same move rules let me scramble the cube when I provide the turns and solve it when Prolog searches for them.
