---
title: The biggest cut in code came first
description: The same five programs, from 1955 machine code to a prompt. Most of the saving happened by 1958.
topic: Software
---
How many lines does it take to write a program, and how has that changed since the 1950s? The question is Boris Cherny's. He ran [the original experiment](https://github.com/bcherny/universe-of-programs-over-time), with 100 programs, and wrote [an essay](https://borischerny.com/ai/2026/12/21/software-singularity.html) about what it means.

This post builds on his idea. I asked Claude to write the same five programs over and over: in IBM 704 machine code, in 16 more language versions up to Java 17, and finally as plain prompts to itself.

The five run from "hello" to a small text editor, with a prime sieve, a sort and a payroll report in between. Every version had to run and pass the same tests.

<figure><b>Lines for a typical program</b>
<div>
<div class="row"><span>Assembly, 1956</span><div><i style="--v:161"></i>161</div></div>
<div class="row"><span>FORTRAN II, 1958</span><div><i style="--v:35"></i>35</div></div>
<div class="row"><span>COBOL-60, 1960</span><div><i style="--v:101"></i>101</div></div>
<div class="row"><span>C, 1979</span><div><i style="--v:34"></i>34</div></div>
<div class="row"><span>Java 1.0, 1996</span><div><i style="--v:38"></i>38</div></div>
<div class="row"><span>Python 3, 2008</span><div><i style="--v:11"></i>11</div></div>
<div class="row me"><span>Prompt you type, 2026</span><div><i style="--v:5"></i>5</div></div>
<div class="row me"><span>Python Claude writes</span><div><i style="--v:30"></i>30</div></div>
</div>
<figcaption>"Typical" is the geometric mean of the four programs larger than hello. The <a href="https://chalam.github.io/universe-of-programs-over-time/">full interactive chart</a> has every language and every program.</figcaption></figure>

## One big drop, then a long wander

Going from assembly to FORTRAN cut a typical program from 161 lines to 35, which is 4.5 times shorter. It happened in about two years. The next fifty years, from FORTRAN to Python 3, cut it by another 3.2 times.

There was no steady decline in between. FORTRAN II, LISP 1.5 and C all come out at 34 or 35 lines, though they span two decades. Java arrived in 1996 and was longer than all three. After FORTRAN, what a language was designed for matters more than when it appeared.

## What a prompt saves

A prompt takes about 5 lines, less than half the Python. It's tempting to call that the next big drop, but there are two reasons to be careful.

**The code is still there.** Those prompts turned into about 30 lines of Python, almost as long as the FORTRAN. Someone still has to run it, check it and maintain it.

**Counting lines flatters prompts.** A line of a prompt holds more text than a line of code. Counted in characters, the prompt is 0.75 times the length of the Python, not 0.43.

So the part you write got shorter. The part you have to check didn't.

## What this doesn't show

- **The programs are small.** None of them uses a database, a network or more than one module.
- **One AI wrote all of them.** Another author's numbers would differ.
- **Lines aren't effort.** Nobody measured the time spent writing, debugging or testing.

Cherny's larger experiment found nearly the same shape. Its prompts came out even shorter, because they were deliberately trimmed.

Every program, test and objection is [on GitHub](https://github.com/chalam/universe-of-programs-over-time).

<p class="note">The original idea is <a href="https://github.com/bcherny/universe-of-programs-over-time">Boris Cherny's</a>. He isn't involved in this project and hasn't endorsed it. Claude wrote the programs and prompts, ran the tests and helped draft this post.</p>
