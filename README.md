<!-- omit in toc -->
## Learn a bunch of programming languages

Welcome to my zoo of programming languages that I wanted to learn at one point or another.

I've gathered these lists into one place mostly in case I want to return to any of them in the future, but some of them (C currently) I'm actively pursuing or planning to pursue.

See also [language-specific exercises in my coding challenges list](https://codeberg.org/fpsvogel/coding-challenges#for-a-specific-language).

<!-- omit in toc -->
## Table of contents

- [C](#c)
  - [Books, etc.](#books-etc)
  - [Reference, tools](#reference-tools)
  - [Scripting](#scripting)
  - [Game programming](#game-programming)
  - [Codebases to read through](#codebases-to-read-through)
  - [Misc.](#misc)
  - [Other lists](#other-lists)
- [Assembly](#assembly)
- [Forth](#forth)
- [Scheme](#scheme)
- [Prolog](#prolog)
- [BQN (APL-like)](#bqn-apl-like)
- [Rust](#rust)
- [Zig](#zig)
- [Haskell](#haskell)
  - [Community](#community)
  - [Reference, tools](#reference-tools-1)
  - [Courses, etc.](#courses-etc)
  - [Exercises](#exercises)
  - [Projects](#projects)
  - [Articles](#articles)
  - [Dependent types, type theory](#dependent-types-type-theory)
  - [More resources](#more-resources)
- [Elixir](#elixir)
  - [Community](#community-1)
  - [Courses, etc.](#courses-etc-1)
  - [Exercises](#exercises-1)
  - [Projects](#projects-1)
  - [More resources](#more-resources-1)
- [Functional programming in non-functional languages](#functional-programming-in-non-functional-languages)
  - [TypeScript](#typescript)
  - [Ruby](#ruby)
- [Roc](#roc)
- [Clojure](#clojure)
  - [Tools](#tools)
  - [Other lists](#other-lists-1)
  - [Books](#books)
  - [Talks](#talks)
  - [Exercises](#exercises-2)

## C

**Why:** it's a gateway into how computers work, as well as the history of programming. And the language is so bare-bones that it forces me to learn how data structures and algorithms actually work.

### Books, etc.

- [x] [C Programming: A Modern Approach](https://archive.org/details/c-programming-a-modern-approach-2nd-ed-c-89-c-99-king-by)
- [ ] [Learn C in Y Minutes](https://learnxinyminutes.com/c/)
- [ ] [Beej's Guide to C Programming](https://beej.us/guide/bgc/)
- [ ] [Tutorial on pointers and arrays in C](https://github.com/jflaherty/ptrtut13/blob/master/md/pointers.md)
- [ ] [How I program C](https://www.youtube.com/watch?v=443UNeGrFoM)
- [ ] [Modern C](https://gustedt.gitlabpages.inria.fr/modern-c/)
- [ ] [Understanding and Using C Pointers](http://www.r-5.org/files/books/computers/compilers/writing/Richard_Reese-Understanding_and_Using_C_Pointers-EN.pdf)
- [ ] [C Interfaces and Implementations](http://www.r-5.org/files/books/computers/languages/c/mod/David_R_Hanson-C_Interfaces_and_Implementations-EN.pdf)
- [ ] [Fluent C](https://www.oreilly.com/library/view/fluent-c/9781492097273/)
- [ ] [Effective C](https://nostarch.com/effective-c-2nd-edition)
- [ ] [Makefile Tutorial By Example](https://makefiletutorial.com/)

### Reference, tools

- [C Reference](https://en.cppreference.com/c)
- [Cppcheck](https://cppcheck.sourceforge.io/)
<!-- [CodeChecker](https://github.com/Ericsson/codechecker) has others but I was unsuccessful installing it (or them individually) on MacOS -->

### Scripting

- [C as scripting language](https://lazarusoverlook.com/posts/c-as-scripting-language)
- [Intro to C scripting](https://www.instantcompiler.com/introscriptingc.htm)
- [Reddit thread](https://www.reddit.com/r/C_Programming/comments/1x2k1y0/compiling_c_is_so_fast_that_i_use_it_as_a)

### Game programming

- [ ] [Handmade Hero videos](https://handmadehero.org/) plus [Handmade Penguin](https://davidgow.net/handmadepenguin/) to follow along in Linux
- [ ] [Handmade Quake videos](https://www.dropbox.com/scl/fo/l6nqvbl5v0snbd7vo2c7x/AHnBbVV6SUDYIJPSH_jGfaQ?rlkey=osvqri75z18xcds8tsi31enfg&e=1&dl=0) and [source code](https://github.com/Kobzol/handmade-quake)
- [ ] [Kohi Game Engine videos](https://www.youtube.com/playlist?list=PLv8Ddw9K0JPg1BEO-RS-0MYs423cvLVtj)
- [ ] Make a game, taking inspiration from [high_impact](https://phoboslab.org/log/2024/08/high_impact), [raylib](https://www.raylib.com/), [Box2D 3.x](https://github.com/erincatto/box2c) (or see [box2d-raylib](https://github.com/erincatto/box2d-raylib))
- [ ] [Handmade Network](https://handmade.network)

### Codebases to read through

- [Lavandula web framework](https://github.com/ashtonjamesd/lavandula)
- [Box2D](https://github.com/erincatto/box2d)
- [SQLite](https://github.com/sqlite/sqlite)
- [NetBSD](https://github.com/NetBSD/src) ([tour](https://www.feyrer.de/NetBSD/tour-de-source.html))
- [Redis](https://github.com/antirez/redis)
- [PostgreSQL](https://github.com/postgres/postgres)

### Misc.

- "Better standard libraries" in [my C star list](https://github.com/stars/fpsvogel/lists/c) on GitHub

### Other lists

- [oz123/awesome-c](https://github.com/oz123/awesome-c)
- [uhub/awesome-c](https://github.com/uhub/awesome-c)
- [brandonhimpfen/awesome-c](https://github.com/brandonhimpfen/awesome-c)

## Assembly

**Why:** it's a natural sequel to C.

- [ ] [MIPS on Exercism](https://exercism.org/tracks/mips)
- [ ] [MARS](https://dpetersanderson.github.io/)
- [ ] [x86-64 on Exercism](https://exercism.org/tracks/x86-64-assembly)

## Forth

**Why:** Forth is maybe the most straightforward language to implement myself.

- [ ] [Starting FORTH](https://www.forth.com/starting-forth/) or [Easy Forth](https://skilldrick.github.io/easyforth/)
- [ ] [Thinking Forth](https://thinking-forth.sourceforge.net/)
- [ ] [Implementing a Forth](https://ratfactor.com/forth/implementing)
- [ ] Minimal FORTH interpreters: [1](https://news.ycombinator.com/item?id=44193519), [2](https://www.reddit.com/r/Forth/comments/229sl5/comment/cgt6i5p/)
- [ ] [Fitting a Forth in 512 bytes](https://compilercrim.es/bootstrap/miniforth/)
- [ ] [Design Decisions in the Forth Kernel](https://www.bradrodriguez.com/papers/moving1.htm)
- [ ] [Threaded Interpretive Languages: Their Design and Implementation](https://archive.org/details/R.G.LoeligerThreadedInterpretiveLanguagesTheirDesignAndImplementationByteBooks1981)
- [ ] [Factor](https://factorcode.org/) if I want to explore a "high-level FORTH"

## Scheme

**Why:** it's a way to learn "the Lisp way" without tackling Clojure, which I find daunting.

- [ ] [A Scheme Primer](https://spritely.institute/static/papers/scheme-primer.html)
- [ ] [The Little Schemer](https://mitpress.mit.edu/9780262560993/the-little-schemer/) and [sequels](https://www.goodreads.com/shelf/show/the-little-schemer-series)
- [ ] [Structure and Interpretation of Computer Programs](https://sarabander.github.io/sicp/)

## Prolog

**Why:** it's an entirely different paradigm than mainstream languages, so it could teach me new ways of thinking.

- [ ] [SWI-Prolog](https://www.swi-prolog.org/)
- [ ] [The Simplicity of Prolog](https://bitsandtheorems.com/the-simplicity-of-prolog/)
- [ ] Other logic languages: [Mercury](https://mercurylang.org/), [Curry](https://www.curry-lang.org/)

## BQN (APL-like)

**Why:** it's supposedly the most beginner-friendly of the concatenative array-based languages, which are another potentially mind-expanding paradigm.

- [ ] [BQN](https://github.com/mlochbaum/BQN)
- [ ] [Learn BQN](https://learnbqn.com/)

## Rust

**Why:** Rust is increasingly popular, so worth being familiar with.

**Doubt:** *Is* it worth being familiar with, if I already know C for what little performance-sensitive programming I do?

- [ ] [The Rust Book](https://doc.rust-lang.org/book/)
- [ ] [Study maneatingape's performance-optimized Advent of Code solutions](https://www.reddit.com/r/adventofcode/comments/1yj69r1/20152026_548_in_less_than_a_second)
- [ ] search "best rust books" on Reddit
<!--
https://github.com/Kobzol/rust-course-fei
https://www.rustfinity.com
-->

## Zig

**Why:** a modernized C is a good idea, and the no-LLMs contribution policy inspires confidence.

**Doubt:** the syntax is so verbose compared to C.

- [x] [Ziglings](https://codeberg.org/ziglings/exercises#ziglings)
- [ ] [Zen of Zig](https://zenofzig.com/)
- [ ] [zig.guide](https://zig.guide)
- [x] [Learning Zig](https://www.openmymind.net/learning_zig/)
- [ ] [Introduction to Zig: a project-based book](https://pedropark99.github.io/zig-book)
- [ ] [Zig Cookbook](https://github.com/zigcc/zig-cookbook)
- [ ] 💲[Systems Programming with Zig](https://www.manning.com/books/systems-programming-with-zig)
- [ ] [Working with Strings in Zig](https://pmbanugo.me/blog/zig-working-with-strings)
- [ ] [Karl Seguin's blog](https://www.openmymind.net/)
- [ ] Look into other "better C" languages besides Zig: [Odin](https://odin-lang.org/), [Beef](https://www.beeflang.org/), [V](https://vlang.io/), [Jai](https://github.com/Jai-Community/Jai-Community-Library/wiki), [C3](https://c3-lang.org/), [MiniLang](https://github.com/NICUP14/MiniLang), and [others](https://github.com/robertmuth/awesome-low-level-programming-languages) (minus the C++ replacements like Rust, which are too complex for my purposes)

## Haskell

**Why:** it's often recommended for learning FP in its purest form.

**Doubt:** I've dabbled in Haskell before and it's fun but there seem to more rabbit holes the further one goes with it, e.g. an antiquated standard library and Haskell-specific wizardry in performance optimization.

### Community

- [Functional Programming Discord server](https://discord.com/invite/K6XHBSh)
- [Haskell - Community page](https://www.haskell.org/community/)

### Reference, tools

- [Hoogle](https://hoogle.haskell.org/). Since its search uses a query param, you can add a search keyword to your browser to let you quickly search from the address bar, for example `hs partition` would take you to [https://hoogle.haskell.org/?hoogle=partition](https://hoogle.haskell.org/?hoogle=partition)
- [Haskell IDE](https://github.com/ekmett/hide)

### Courses, etc.

- [x] [Try Haskell](https://tryhaskell.org)
- [ ] [Haskell MOOC](https://haskell.mooc.fi/) and exercise solutions ([1](https://github.com/tinfoil-knight/haskell-mooc), [2](https://github.com/mikkom/haskell-mooc/tree/master/exercises), [3](https://github.com/dandax123/haskell-mooc-solutions), [4](https://github.com/bobbrahms/haskell-mooc/tree/master/exercises), [5](https://github.com/Qualia91/haskell-mooc/tree/master/exercises), [6](https://github.com/davide-butera/haskell-mooc/tree/master/exercises), [7](https://github.com/lucastarche/haskell-mooc/tree/master/exercises), [8](https://github.com/shyba/haskell-mooc/tree/master/exercises))
- [ ] [Well-Typed - Introduction to Haskell](https://teaching.well-typed.com/intro/)
- [ ] [Wikibooks - Haskell](https://en.wikibooks.org/wiki/Haskell)
- [ ] [System F - Functional Programming Course](https://github.com/system-f/fp-course#progression) and [exercise solutions](https://github.com/tonymorris/fp-course/tree/master/src/Course)
- [ ] [What I Wish I Knew When Learning Haskell](https://smunix.github.io/dev.stephendiehl.com/hask/tutorial.pdf) ([Markdown source](https://github.com/sdiehl/wiwinwlh/blob/master/tutorial.md))
- [ ] [Haskell for Imperative Programmers](https://www.youtube.com/playlist?list=PLe7Ei6viL6jGp1Rfu0dil1JH1SHk9bgDV) (videos)
- [ ] [Implement With Types, Not Your Brain!](https://reasonablypolymorphic.com/blog/typeholes/)
- [ ] [Haskell: the Craft of Functional Programming](https://github.com/simonjohnthompson/haskellcraft)
- [ ] 💲[Soar with Haskell](https://www.amazon.com/Soar-Haskell-beginners-functional-programming/dp/1805128450)
- [ ] [thoughtbot - Maybe Haskell: Programming without Null](https://github.com/thoughtbot/maybe_haskell)
- [ ] [The Haskell Phrasebook](https://typeclasses.com/phrasebook)
- [ ] [Typeclassopedia](https://wiki.haskell.org/Typeclassopedia)
- [ ] [Haskell for Imperative Programmers](https://www.youtube.com/playlist?list=PLe7Ei6viL6jGp1Rfu0dil1JH1SHk9bgDV)
- [ ] [Natural Programming](https://drive.google.com/drive/folders/1kiFr_OGXP6olNQjmShaPeCXiKhnA08Rp)
- [ ] 💲[Learn Haskell by Example](https://www.manning.com/books/learn-haskell-by-example)
- [ ] 💲[Functional Design and Architecture](https://www.manning.com/books/functional-design-and-architecture)
- [ ] 💲[Programming in Haskell](https://people.cs.nott.ac.uk/pszgmh/pgp.html) + [video lectures](https://www.youtube.com/playlist?list=PLF1Z-APd9zK7usPMx3LGMZEHrECUGodd3)
- [ ] 💲[Production Haskell](https://leanpub.com/production-haskell)
- [ ] 💲[Thinking with Types](https://leanpub.com/thinking-with-types)
- [ ] 💲[The Art of Functional Programming](https://leanpub.com/theartoffunctionalprogramming)
- [ ] 💲[Pragmatic Type-Level Design](https://leanpub.com/pragmatic-type-level-design)
- [ ] 💲[Algebra-Driven Design](https://leanpub.com/algebra-driven-design)
- [ ] 💲[Effective Haskell](https://pragprog.com/titles/rshaskell/effective-haskell/)
- [ ] 💲[Haskell (almost) Standard Libraries](https://leanpub.com/haskell-stdlibs)
- [ ] 💲[Haskell in Depth](https://www.manning.com/books/haskell-in-depth)
- [ ] Explore language extensions
  - [ ] [GHC User's Guide - Language extensions](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts.html) (current)
  - [ ] [A Guide to GHC's Extensions (2018)](https://limperg.de/ghc-extensions/)
  - [ ] [An Opinionated Guide to Haskell in 2018](https://lexi-lambda.github.io/blog/2018/02/10/an-opinionated-guide-to-haskell-in-2018/#any-flavor-you-like)
  - [x] For records: [my findings](https://github.com/fpsvogel/haskell-mooc/blob/141495e219cb8c48564de7da49ddb55d45830daa/exercises/Set5a.hs#L6-L14) plus [a note on a false compiler warning](https://github.com/fpsvogel/haskell-mooc/blob/141495e219cb8c48564de7da49ddb55d45830daa/exercises/Set5a.hs#L99-L107)
- [ ] Explore performance optimization
  - [ ] [StackOverflow answer on intermediate compiler output](https://stackoverflow.com/a/59338472)
  - [ ] [Doc on debugging the compiler](https://downloads.haskell.org/ghc/latest/docs/users_guide/debugging.html#dumping-out-compiler-intermediate-structures)
  - [ ] [Doc on code optimization](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html)
  - [ ] [Haskell Wiki - Performance/GHC](https://wiki.haskell.org/Performance/GHC)
  - [ ] [FP Complete - Performance section in the Applied Haskell Syllabus](https://tech.fpcomplete.com/haskell/syllabus/#performance)
  - [ ] "Core" and "Asm" views in [Haskell Playground](https://play.haskell.org/saved/w9UU3xLx), plus more options in [godbolt](https://godbolt.org/)

### Exercises

- [ ] [Exercism - Haskell](https://exercism.org/tracks/haskell)
- [ ] [hw-koans](https://github.com/haskell-works/hw-koans)
- [ ] [Advent of Code](https://adventofcode.com) and Haskell solutions: [1](https://github.com/RossPaterson/advent-of-code), [2](https://github.com/glguy/advent), [3](https://github.com/Javran/advent-of-code/tree/master/src/Javran/AdventOfCode), [4](https://github.com/yarrick/advent), [5](https://github.com/Prillan/adventofcode-solutions), [6](https://github.com/Sheinxy/Advent-Of-Code), [7](https://github.com/slotThe/advent)
  - Haskell templates for Advent of Code: [1](https://github.com/mstksg/advent-of-code-dev), [2](https://github.com/Martinsos/aoc-2023-haskell-template), [3](https://github.com/samcoy3/advent-of-code-template), [4](https://github.com/lsmor/template-advent-of-code), [5](https://github.com/pabloariasal/advent-of-code-2021-haskell), [6](https://github.com/ambroslins/AdventOfCode), [7](https://github.com/bereal/AdventOfCodeHaskell)
- [ ] [HackerRank - Functional Programming track](https://www.hackerrank.com/domains/fp)
- [ ] [nested-map-reduce-traversal challenge](https://github.com/josevalim/nested-map-reduce-traversal) ([discussion](https://discourse.haskell.org/t/beautiful-functional-programming/7411), [Haskell solutions](https://github.com/josevalim/nested-map-reduce-traversal/tree/master/haskell), more Haskell solutions: [1](https://gist.github.com/TristanCacqueray/fc8fb5cbba7a0391341e73b80a90b2e8), [2](https://gist.github.com/goldfirere/ed1450872afd324ed656e2807b8dfcc0), [3](https://github.com/danielc777888/toy-problems/blob/main/nested-map-reduce-traversal/Recursion.hs), [4](https://gist.github.com/lazamar/305e8808f8975258f6acea4d20fd3405))
- [ ] [snake-fury](https://github.com/lsmor/snake-fury)

### Projects

- [ ] Make a text-based game.
  - Guides:
    - [ ] <http://jackkelly.name/blog/archives/2022/05/28/text-mode_games_as_first_haskell_projects/index.html>
    - [ ] <https://medium.com/codex/developing-a-video-game-in-haskell-e8259050e4dc>
    - [ ] <https://whatthefunctional.wordpress.com/2018/03/07/making-a-text-adventure-in-haskell-part-1/#comments>
    - [ ] <https://www.youtube.com/watch?app=desktop&v=WLYN7sUDm7Y>
    - [ ] <https://haskell-via-sokoban.nomeata.de/>
  - Examples:
    - "Haskell Program to Play the Blackjack Card Game" in [Haskell Tutorial and Cookbook](https://markwatson.com/opencontent/haskell-cookbook.pdf)
    - <https://codereview.stackexchange.com/questions/159069/haskell-text-adventure-game>
    - <https://github.com/emanuelfakh/Game_Haskell>
    - <https://github.com/rklyne/haskell-text-adventure>
    - <https://github.com/jensdanb/Pong2>
    - <https://github.com/jasonstolaruk/CurryMUD>
    - <https://github.com/Qqwy/haskell-snek>
  - See also the Haskell Wiki pages [Game Development](https://wiki.haskell.org/Game_Development) and [Applications and libraries/Games](https://wiki.haskell.org/Applications_and_libraries/Games)

### Articles

- [ ] [Haskell mini-patterns handbook](https://kowainik.github.io/posts/haskell-mini-patterns)
- [ ] [Competitive programming in Haskell](https://byorgey.github.io/blog/). See also [CPHaskell](https://github.com/anurudhp/CPHaskell).
- [ ] [The Power of Tiny DSLs](http://jackkelly.name/blog/archives/2020/04/03/the_power_of_tiny_dsls)
- [ ] [The IO Monad for People who Simply Don't Care](http://blog.sigfpe.com/2007/11/io-monad-for-people-who-simply-dont.html)
- [ ] [All About Strictness](https://tech.fpcomplete.com/blog/2017/09/all-about-strictness/)
- [ ] [Make invalid states unrepresentable](http://h2.jaguarpaw.co.uk/posts/make-invalid-laziness-unrepresentable/) and [related discussion](https://www.reddit.com/r/haskell/comments/zz87px/comment/j2ic1lk/)

### Dependent types, type theory

I probably won't get into this, but I'm saving these just in case.

- [ ] [Liquid Haskell](https://www.tweag.io/blog/2022-01-19-why-liquid-haskell/)
- [ ] [Idris docs](https://idris2.readthedocs.io/en/latest/tutorial/index.html)
- [ ] 💲[Type-Driven Development with Idris](https://www.manning.com/books/type-driven-development-with-idris)
- [ ] [Agda Wiki](https://wiki.portal.chalmers.se/agda/pmwiki.php)
- [ ] [agda2hs](https://agda.github.io/agda2hs/)
- [ ] [Learn You an Agda](http://learnyouanagda.liamoc.net/pages/introduction.html)
- [ ] 💲[Verified Functional Programming in Agda](https://dl.acm.org/doi/book/10.1145/2841316)
- [ ] [Programming Language Foundations in Agda](https://plfa.github.io/)
- [ ] 💲[Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/tapl/)

### More resources

- [awesome-learning-haskell](https://github.com/tweag/awesome-learning-haskell)
- ["Resources" section in The Haskell Guide](https://haskell-docs.netlify.app/resources/resources/)
- [Haskell Books](https://www.extrema.is/articles/haskell-books)
- [Haskell - Documentation (books, courses, etc.)](https://www.haskell.org/documentation/) -->

## Elixir

**Why:** it's a different take on FP: less pure and with unique advantages offered by the BEAM platform. (But these advantages are not yet completely realized, i.e. it's a work in progress, according to the talk [The Soul of Erlang & Elixir](https://www.youtube.com/watch?v=JvBT4XBdoUE).)

**Doubt:** Elixir is geared toward practicality, but my odds of ever using it in the real world are low.

### Community

- [Elixir Status](https://elixirstatus.com/)

### Courses, etc.

- [ ] [Elixir School](https://elixirschool.com/en)
- [ ] [DockYard Academy curriculum](https://github.com/DockYard-Academy/curriculum)
- [ ] 💲[Elixir for Programmers](https://codestool.coding-gnome.com/courses/elixir-for-programmers-2)
- [ ] 💲[From Ruby to Elixir](https://pragprog.com/titles/sbelixir/from-ruby-to-elixir)
- [ ] 💲[Phoenix on Rails](https://phoenixonrails.com/) ($10 discount code [here](https://elixirforum.com/t/phoenix-for-rails-developers/54624/18))
- [ ] 💲[Elixir in Action](https://www.manning.com/books/elixir-in-action)

### Exercises

- [ ] [Elixir Koans](https://github.com/elixirkoans/elixir-koans)
- [ ] [Exercism - Elixir](https://exercism.org/tracks/elixir)

### Projects

- [ ] Build a [SpaceTraders](https://spacetraders.io/) Phoenix app

### More resources

- ["Learning" page on the Elixir site](https://elixir-lang.org/learning.html)

## Functional programming in non-functional languages

**Why:** my goal in learning FP is not to switch to a different stack, but to become a better programmer in the languages that I use now.

**Doubt:** the result of using functional patterns in non-functional languages may not be better progamming but overengineered and obfuscated code.

### TypeScript

- FP libraries: [Purify](https://gigobyte.github.io/purify/), [Effect](https://effect.website/), [fp-ts](https://gcanti.github.io/fp-ts/)
- [TypeScript for Functional Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html)
- [How to Write TypeScript Like a Haskeller](https://serokell.io/blog/typescript-for-haskellers)
- See also [TypeScript resources in my "Learn Ruby" list](https://github.com/fpsvogel/learn-ruby/tree/58a6b4692c42bad14e8e9cead5935f9522a19ddf#typescript)

### Ruby

- "Functional lite": prefer immutability and avoid side effects
  - [Avoid Mutation — Functional Style in Ruby](https://www.rubypigeon.com/posts/avoid-mutation-functional-style-in-ruby/)
  - [Boundaries](https://www.destroyallsoftware.com/talks/boundaries)
  - Sandi Metz ([source](https://dev.to/sandimetz/comment/255m)): *"I only have a small bit of experience with functional languages, so I don't get to have much of an opinion. I can say, however, that immutability and no side-effects are great ideas, and that I've borrowed them for my OO. My initial goal for every new object I write is that it not change, and that it not have side effects. This obviously can't suit every object, but I've been pleasantly surprised about how much can be done under these constraints, and how much the constraints simplify code."*
  - Avdi Grimm ([source](https://web.archive.org/web/20201009182546/https://github.com/yct21/observatory/issues/93)): *"Functional programming ideas about preferring immutability and isolating interactions with the outside world can help us avoid the worst pitfalls of procedural and object-oriented coding. But trying to program in a 'fully FP' style in Ruby can be like paddling a kayak with a canoe paddle. Upstream. […] Your best bet for effective development is to learn to 'code with the grain' [of the language you're using]. And when you get right down to it, Ruby's grain is object-oriented."*
- Hanami/dry-rb ecosystem
  - [This blog series by Tim Riley](https://www.icelab.com.au/notes/conversational-rom-rb-part-2-types-associations-and-update-commands) is a good introduction. The linked article is the last one; scroll to the bottom to see a list of all the posts in the series.
  - Learn the [Hanami](https://hanamirb.org/) framework with [Hanami Mastery](https://hanamimastery.com) and example apps found in GitHub repo searches ([1](https://github.com/search?q=hanami+example+pushed%3A%3E2022-01-01&type=repositories), [2](https://github.com/search?q=hanami+app+pushed%3A%3E2022-01-01&type=repositories), [3](https://github.com/search?q=hanami+application+pushed%3A%3E2022-01-01&type=repositories), [4](https://github.com/search?q=hanami+software+pushed%3A%3E2022-01-01&type=repositories)).
  - Explore [dry-rb](https://dry-rb.org/) gems.

## Roc

**Why:** a *friendly* functional programming language? Yes, please!

**Doubt:** there's a lot of LLM usage in the Roc's development and its community.

- [Roc Zulip Chat](https://roc.zulipchat.com/)
- [Official site](https://www.roc-lang.org)
- [Exercism - Roc](https://exercism.org/tracks/roc)

## Clojure

**Why:** it seems to be the most capable Lisp, and (as with Zig) I like the no-LLMs contribution.

**Doubt:** is it worth learning a JVM language that's not Java?

### Tools

- [Calva](https://calva.io/) for VS Code
- [FlowStorm](https://www.flow-storm.org/) debugger

### Other lists

These cover most things. Since the books they list are not all up to date, I list books below.

- [An opinionated list of excellent Clojure learning materials](https://gist.github.com/ssrihari/0bf159afb781eef7cc552a1a0b17786f)
- [Clojure beginner resources](https://gist.github.com/yogthos/be323be0361c589570a6da4ccc85f58f)

### Books

- [ ] [Clojure for the Brave and True](https://www.braveclojure.com/clojure-for-the-brave-and-true/) plus [notes on what a 2nd edition would look like today](https://www.reddit.com/r/Clojure/comments/1rxknpj/comment/ob7sgd6/)
- [ ] [Don Clojure de La Mancha](https://andros.dev/book/don-clojure-de-la-mancha/1/prologo/) (Spanish)
- [ ] [Programming Clojure, 4th edition](https://pragprog.com/titles/shcloj4/programming-clojure-fourth-edition/)
- [ ] [Clojure](https://clojure-book.gitlab.io/book.html)
- [ ] [Getting Clojure](https://pragprog.com/titles/roclojure/getting-clojure/)
- [ ] [Elements of Clojure](https://elementsofclojure.com/)
- [ ] [Clojure, The Essential Reference](https://www.manning.com/books/clojure-the-essential-reference)

### Talks

- [ ] [REPL-driven development (RDD) with Clojure](https://www.youtube.com/watch?v=HZ0hFLXbByw)

### Exercises

- [ ] [4clojure](https://4clojure.oxal.org/)
- [ ] [Clojure Brain Teasers](https://pragprog.com/titles/mmclobrain/clojure-brain-teasers/)

<!--

## Java

**Why:** Java is everywhere.

**Doubt:** where to begin…

### IDE

- [VS Code Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
- [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download) if VS Code turns out to be annoyingly limited

### Basics

- [Modern Java](https://javabook.mccue.dev/)
- [Core Java for the Impatient](https://horstmann.com/javaimpatient/)
- [Effective Java](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/)

### Functional programming

- [Functional Programming in Java](https://pragprog.com/titles/vsjava2e/functional-programming-in-java-second-edition/)
- [Modern Java in Action](https://www.manning.com/books/modern-java-in-action)
- [Data-Oriented Programming in Java](https://www.manning.com/books/data-oriented-programming-in-java)

### Spring

- [Spring Quickstart Guide](https://spring.io/quickstart)
- [Spring Start Here](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) and maybe [other books](https://javarevisited.blogspot.com/2013/03/5-good-books-to-learn-spring-framework-mvc-java-programmer.html)
- [Spring Guides](https://spring.io/guides)
- [Spring Documentation](https://docs.spring.io/spring-framework/reference/)

### Concurrency

- [Java Concurrency in Practice](https://jcip.net/)
- Virtual threads: [docs](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html), [tutorial](https://rockthejvm.com/articles/the-ultimate-guide-to-java-virtual-threads)

### Java changes by version

- [Java 10-24 Cheat Sheet](https://www.happycoders.eu/wp-content/uploads/2025/03/java-versions-cheat-sheet-happycoders.eu-v24.0.pdf)
- [Oracle - Java Language Changes by Release](https://docs.oracle.com/en/java/javase/24/language/java-language-changes-release.html#GUID-6459681C-6881-45D8-B0DB-395D1BD6DB9B)
- [Wikipedia - Java version history](https://en.wikipedia.org/wiki/Java_version_history)
- [The Java Version Almanac](https://javaalmanac.io/)

### Full-stack frameworks

Analogous to C#'s Blazor.

- [Flavour](https://frequal.com/Flavour/book.html)
- [Vaadin](https://github.com/vaadin)
- [OpenXava](https://github.com/openxava/openxava)
- [JUI](https://github.com/mwzero/jui)

### Advent of Code utilities

- [github.com/dave-burke/advent-of-code-java-starter](https://github.com/dave-burke/advent-of-code-java-starter)
- [github.com/Together-Java/AdventOfCode](https://github.com/Together-Java/AdventOfCode)
- [github.com/thermoweb/aoc-java-template](https://github.com/thermoweb/aoc-java-template)
- [github.com/Viinyard/adventofcode-template](https://github.com/Viinyard/adventofcode-template)

## C#

**Why:** it's like Java but less crusty.

**Doubt:** Microslop.

### Other lists

Maybe look through these other lists. In the first two, skip the first two sections to see the actual recs.

- [C# and .NET](https://kerrick.blog/articles/2025/25-books-csharp-dotnet-front-matter/)
- [ASP.NET Core and Blazor](https://kerrick.blog/articles/2025/24-books-asp-net-blazor-front-matter/)
- https://github.com/andrew/ultimate-awesome#c-lists-1

### IDE

- [C# Dev Kit VS Code extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)
- [Rider](https://www.jetbrains.com/rider/download) if VS Code turns out to be annoyingly limited

### Books, etc.

- [C# Player's Guide](https://csharpplayersguide.com/) (6th edition coming Nov. 2025)
- [Pro C#](https://www.amazon.com/Pro-NET-Foundational-Principles-Programming/dp/1484278682) Ch. 1–18
- [C# in a Nutshell](https://www.albahari.com/nutshell) for reference
- [A discussion of what constitute C# fundamentals](https://www.reddit.com/r/csharp/comments/1kcwlha/am_i_missing_the_fundamentals)

### ASP.NET Core

- [Official ASP.NET Core MVC tutorial](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc?tabs=visual-studio-code)
- [Build web apps with ASP.NET Core for beginners](https://learn.microsoft.com/en-us/training/paths/aspnet-core-web-app/)
- [ASP.NET Core in Action](https://www.manning.com/books/asp-net-core-in-action-third-edition)

### Concurrency

- [Concurrency in C# Cookbook](https://stephencleary.com/book)
- [Deep .NET: Writing async/await from scratch in C#](https://youtu.be/R-z2Hv-7nxk?si=b7MALNRGnUWa32w9)

### Misc.

- [Dependency Injection Principles, Practices, and Patterns](https://www.manning.com/books/dependency-injection-principles-practices-patterns)
- [ASP.NET Core Reimagined with htmx](https://aspnet-htmx.com)

### Projects

- [Advent of Ruby](https://github.com/fpsvogel/advent_of_ruby) (CLI app) but in C#
  - ANSI colors/styles library:
    - https://github.com/meep-tech/ansi-cs
    - https://github.com/riezebosch/crayon
    - https://github.com/WilliamRagstad/ANSIConsole
  - CLI app framework:
    - System.CommandLine:
      - https://learn.microsoft.com/en-us/dotnet/standard/commandline/
      - https://www.ottorinobruni.com/building-powerful-console-app-in-csharp-with-dotnet-and-system-commandline/
    - https://github.com/dotmake-build/command-line
    - https://github.com/Tyrrrz/CliFx
    - https://github.com/Cysharp/ConsoleAppFramework
- [WikiStumble](https://github.com/fpsvogel/wiki-stumble) in ASP.NET
- Nearly infinite real-time multiplayer peg solitaire, inspired by similar One Million Checkboxes, [Game of Life](https://andersmurphy.com/2025/04/07/clojure-realtime-collaborative-web-apps-without-clojurescript.html), [m3o Multiplayer Minesweeper](https://m3o.xyz/)
- [ASP.NET Core "Good First Issue"](https://github.com/dotnet/aspnetcore/issues?q=sort%3Aupdated-desc%20is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22)

-->
