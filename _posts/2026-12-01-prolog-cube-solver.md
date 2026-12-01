---
layout: post
title: "Solving a 2×2 Rubik’s Cube in Prolog"
author: "AI-generated"
---

**AI disclosure:** This post was written by AI at Cailyn Sinclair’s request. Cailyn wrote the solver.

> If I wrote this myself, I'd have never wrote it. I'm writing this with AI simply because I've always wanted this as a blog post.
>
> — Cailyn Sinclair

A 2×2 Rubik’s Cube has eight corners and 24 stickers. [Cailyn Sinclair’s Prolog solver](https://github.com/coder13/prologCubeSolver) tracks seven corners and no stickers. From that description and nine possible turns, it can search for a sequence that gets the cube back to solved.

## Leave one corner alone

The solver describes the cube relative to its down-back-left corner. Hold that corner fixed and you can still turn the upper, right, and front faces: `U`, `R`, and `F`. This works because the goal is to solve the cube in any orientation. Turning the whole cube in your hands doesn’t make it a different puzzle.

In [`2x2.pl`](https://github.com/coder13/prologCubeSolver/blob/master/2x2.pl), a state is two lists: which piece is in each of the seven tracked positions, and how each piece is twisted. The solved state has the pieces in order and every twist set to zero. A `U` turn cycles four corners, carrying their twist values with them. A quarter turn of `R` or `F` also changes the twist values of the corners it moves.

## Let Prolog fill in the turns

The key relation is `move(Before, Turn, After)`. Give it a state and a turn, and it can tell you the next state. Leave the turn unspecified, and Prolog can try the nine choices: a clockwise quarter turn, a half turn, or a counterclockwise quarter turn of each face.

The solver asks for a list of one move, then two, then three, and so on, up to eleven. At each length, Prolog backtracks through the possible turns until the resulting state matches the solved one. The first solution it finds uses the fewest turns in this model; a half turn counts as one.

One useful shortcut: two turns of the same face in a row can always be replaced by a single turn or canceled entirely. The search skips those pairs. It still revisits positions reached by different sequences, and the [project README](https://github.com/coder13/prologCubeSolver#readme) notes that it gets slow when a solution takes more than seven moves.

## Try a two-move scramble

From the repository directory, load the file with `swipl -s 2x2.pl`. Then try:

```prolog
?- solved(Start),
   doMoves(Start, [['U', 1], ['R', 2]], Scrambled),
   solve(Scrambled, Moves).
```

That scrambles the cube with `U R2`. The solution is `R2 U'`, represented as `[['R', 2], ['U', -1]]`. The solver prints each length it tries, so you can see it check one move before finding the two-move answer.

The nice thing about this example is that the same move rules do both jobs: they scramble the cube when you supply the turns, and they help solve it when you leave the turns blank.
