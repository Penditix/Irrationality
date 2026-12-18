# Irrationality

**Two proof duels with a skeptic.** Prove that √2 is irrational and that there are infinitely many primes: compute by hand, find a move that always wins, then answer the skeptic's objections one step at a time.

**两局和怀疑者的证明对弈。** 证明 √2 是无理数、素数有无穷多个：先亲手算，再找一招必胜，最后逐条回答怀疑者的追问。

The name is a pun: *irrationality* as in irrational numbers, and a wink at rationality itself.
名字是个双关：数学上的“无理性”，也是对“理性”的一种戏称。

<p>
  <img src="screenshots/home-zh.png" width="250" alt="Home screen, Chinese">
  <img src="screenshots/sqrt2-fold-en.png" width="250" alt="The folding level of the √2 duel, English">
  <img src="screenshots/primes-review-en.png" width="250" alt="Proof review after winning at the Lean level, English">
</p>

## Play

- Open `index.html` in a modern browser, or publish the repository with GitHub Pages (see below). No build step, no dependencies.
- Switch between 中文 and English at the top right. The choice is remembered in the browser.
- Keep pen and paper nearby. The √2 duel also asks you to fold a paper triangle.

## What is inside

### The √2 duel

1. **So close.** Check the skeptic's fractions 3/2, 7/5, 17/12, 41/29 and 99/70 by hand. For each of them, p² and 2q² differ by exactly 1.
2. **Folding.** Apostol's paper-folding proof: an isosceles right triangle with whole-number sides folds into a smaller one, forever.
3. **Questions.** The skeptic interrogates the proof at one of three strictness levels: Classmate, Referee or Lean.
4. **Finale.** The near misses from level 1 turn out to be the folding machine run backwards, the solutions of the Pell equation p² − 2q² = ±1.

### The primes duel

1. **Definition.** Decide by the definition alone: 1, 91, 57 (the “Grothendieck prime”), 97 and 2. Showing “not prime” takes one divisor; showing “prime” means ruling out all of them.
2. **The list.** Euclid's move, with two traps: the list {3, 5} gives N = 16, and {2, 3, 5, 7, 11, 13} gives 30031 = 59 × 509. Then assemble the general proof step by step; every correct choice comes with a short explanation of why it is the right step.
3. **Questions.** The same three strictness levels. At the Lean level the skeptic even asks about the empty list.
4. **Finale.** Keep applying Euclid's move and you get the Euclid–Mullin sequence, which leads to a question nobody can answer yet.

Winning level 3 of either duel at the **Lean** level unlocks a **proof review**: the whole proof in logical order, what each step rests on, and what goes wrong without it.

## 内容简介

**√2 对弈**：第一关亲手验算 3/2、7/5、17/12、41/29、99/70，每个都只差一点；第二关用 Apostol 的折纸证明，把等腰直角三角形越折越小；第三关接受怀疑者追问，可选“同学”“审稿人”“Lean”三档；终章发现第一关的近似分数正是折纸机器倒着走出的轨迹，也就是 Pell 方程 p² − 2q² = ±1 的解。

**素数对弈**：第一关只按定义判断 1、91、57（“格罗滕迪克素数”）、97、2；第二关用欧几里得的办法驳倒他的清单，其中埋了两个坑（N = 16 和 30031 = 59 × 509），最后一步步搭出一般的证明，每选对一步都会说明为什么选它；第三关同样分三档追问；终章一直运行这一招，得到欧几里得-马林数列，通向一个至今未解的问题。

两局都在 Lean 档通关后解锁“证明全貌”：按逻辑顺序重走一遍证明，标出每一步的依据，以及少了这一步会出什么问题。

## Publish with GitHub Pages

1. Create a repository and upload `index.html`, `README.md` and the `screenshots` folder.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then the branch `main` and the folder `/ (root)`, and save.
4. After a minute or two the game is live at `https://USERNAME.github.io/REPOSITORY/`.

## Editing the content

Everything is in `index.html`. All text lives in the `CONTENT` section near the top of the script, with Chinese and English side by side:

- `UI`: text shared by both duels (buttons, the strictness levels, the proof review).
- `SQ`: the √2 duel.
- `PR`: the primes duel.

The two language blocks have the same shape, so questions, explanations and translations can be changed without touching the game logic. The heading font, Noto Serif SC, is loaded from Google Fonts; without a network connection the page falls back to system fonts.

## Sources

- Tom M. Apostol, “Irrationality of the square root of two: a geometric proof”, *The American Mathematical Monthly* 107 (2000).
- The Euclid–Mullin sequence is [A000945 in the OEIS](https://oeis.org/A000945); its open status and the prime 41 follow the [Wikipedia article](https://en.wikipedia.org/wiki/Euclid%E2%80%93Mullin_sequence).
- I. Schur (1912) and M. Ram Murty (1988) on Euclidean proofs of Dirichlet's theorem; see Keith Conrad, [“Euclidean proofs of Dirichlet's theorem”](https://kconrad.math.uconn.edu/blurbs/gradnumthy/dirichleteuclid.pdf).
