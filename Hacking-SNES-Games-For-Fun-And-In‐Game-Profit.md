![Oprah says you get a SNES. Hacking SNES Games For Fun And In-Game Profit](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/SNESPRA2.png)

<center><sup>Oprah says, you get a SNES.</sup></center>

---

# Introduction

In this post, I'm going to show you how to hack SNES games for fun and in-game profit (rupees, nuyen, gold, etc). I am using a laptop running Arch Linux to demonstrate, but you can apply the same concepts to hacking any single player game on any platform.

I had no experience with game hacking and was able to figure out how to do this in roughly 20 minutes. I was able to do this after taking courses through an open source learning platform, designed to teach you mastery over low-level computing. See: [Why I want to be a reverse-engineer and maybe you do too](#why-i-want-to-be-a-reverse-engineer-and-maybe-you-do-too)

I figured out this hack, at the behest of the 7 year old son of one of my best friend's. He asked me to show him what hacking was, and I figured I would show him something that he could relate to.

---

## Index

1) **Introduction**
    - a) [**Prerequisites**](#prerequisites)
    - b) [**Gearing up - A 13 year old's dream in 1993**](#gearing-up)
        - [**You need a SNES**](#you-need-a-snes)
        - [**You need the best games for SNES**](#you-need-the-best-games-for-snes)
        - [**You need scanmem**](#scanmem)
2) [**Theory**](#theory)
    - a) [**Thinking about thoughts**](#thinking-about-thoughts)
        - [**Memories and random access memory**](#memories-and-random-access-memory)
        - [**Where the analogy ends**](#where-the-analogy-ends)
    - b) [**Hacking games with differential analysis**](#differential-analysis-as-it-applies-to-hacking-games)
        - [**Isolating values that we want to change**](#isolating-values-that-we-want-to-change)
        - [**From a probabilistic viewpoint**](#from-a-probabilistic-viewpoint)
        - [**No more math**](#no-more-math)
    - c) [**Hacking the SNES stack for fun and profit**](#hacking-the-snes-stack-for-fun-and-profit)
3) [**Process**](#process)
    - a) [**Locating a SNES game in-memory**](#locating-a-snes-game-in-memory)
    - b) [**Writing an arbitrary value to an address in-memory**](#writing-an-arbitrary-value-to-an-address-in-memory)
    - c) [**Saving an address**](#saving-an-address)
    - d) [**Sharing hacks**](#sharing-hacks)
4) [**Execution**](#execution)
    - a) [**How to Hack Games in 4 Steps**](#how-to-hack-games-in-four-steps)
    - b) [**Example Hacks**](#example-hacks)
        - [**Unlimited Rupees in Zelda**](#unlimited-rupees-in-zelda)
        - [**Unlimited bombs and arrows in Zelda**](#unlimited-bombs-and-arrows-in-zelda)
        - [**Super fast leveling in Chrono Trigger**](#super-fast-leveling-in-chrono-trigger)
        - [**Dealing with mana and life point bars**](#dealing-with-mana-and-life-point-bars)
5) [**Why I want to be a reverse-engineer and maybe you do too**](#why-i-want-to-be-a-reverse-engineer-and-you-do-too)
    - [**Tricky values**](#tricky-values)
    - [**Zelda has multiple values for rupees**](#zelda-has-multiple-values-for-rupees)
    - [**Karma**](#karma)
    - [**Enter reverse-engineering**](#enter-reverse-engineering)
    - [**Should I commit to learning things that are difficult to learn?**](#should-i-commit-to-learning-things-that-are-difficult-to-learn)
    - [**Where do you learn?**](#where-do-you-learn)


---

## Prerequisites

The example commands in this post will be Arch Linux specific in some cases, but you can likely just swap in the `apt` package manage for `pacman`. Arch is the best Linux distribution in my opinion, and I highly suggest you go through the process of installing it. You end up with a gem of an operating system and a much greater understanding of Linux. 

If you are using Windows or OSX, I suggest that this is a wonderful time to switch to Linux!

Jokes aside, you can install Snes9x on Windows & Mac, and the roms will work on any platform. You can use a tool like Cheat Engine to apply the same principles on Windows. You can apply what you'll learn from this post to using Cheat Engine, because the theory behind finding values in memory and changing them remains the same.


---


## Gearing up


1) [To hack SNES games you need a SNES](#to-hack-snes-games-you-will-need-a-snes)
2) [Now you need all of the best SNES games](#now-you-need-all-of-the-best-snes-games)
3) [My favorite video games in 1997](#links-to-some-of-the-most-popular-snes-roms-on-myrient)


---


### You need a SNES

Unfortunately, the cost of SNES consoles and games is foolishly high.

Let's use an open source alternative instead: [Snes9x](https://www.snes9x.com/)

Install Snes9x on Arch:

```bash
sudo pacman -S snes9x-gtk
```

Note that you have to manually assign your controller keys for Snes9x. I use the arrow keys, 'a', 's', 'd', 'f', 'w', and 'e'. 

---


### You need the best games for SNES

If only there was a safe repository of high quality classic SNES games for free...

[Myrient](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/) was created to preserve ad-free and malware-free retro games. Myrient is maintained by a group of dedicated technology archivists who want to preserve retro games as part of our digital heritage.

> Myrient is a portmanteau of the words "myriad" and "entertainment", referring to the countless amount of video game content that is difficult to access or no longer available legitimately.

**Note:** You do not need to unzip roms from Myrient, just open them with Snes9x.

---

**Now show your support for the Myriad project by downloading all the SNES game you ever wanted!**

---

#### My favorite video games circa 1997
- [Shadownrun](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Shadowrun%20%28USA%29.zip)
- [Zelda - A Link to the Past](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Legend%20of%20Zelda%2C%20The%20-%20A%20Link%20to%20the%20Past%20%28USA%29.zip)
- [NBA Jam](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/NBA%20Jam%20%28USA%29%20%28Rev%201%29.zip)
- [Harvest Moon](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Harvest%20Moon%20%28USA%29.zip)
- [Super Star Wars](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Star%20Wars%20%28USA%29%20%28Rev%201%29.zip)
- [Super Star Wars - The Empire Strikes Back](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Star%20Wars%20-%20The%20Empire%20Strikes%20Back%20%28USA%29%20%28Rev%201%29.zip)
- [Super Star Wars - Return of the Jedi](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Star%20Wars%20-%20Return%20of%20the%20Jedi%20%28USA%29%20%28Rev%201%29.zip)
- [Chrono Trigger](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Chrono%20Trigger%20%28USA%29.zip)
- [Secret of Mana](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Secret%20of%20Mana%20%28USA%29.zip)
- [Trials of Mana](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Trials%20of%20Mana%20%28World%29%20%28Collection%20of%20Mana%29.zip)
- [Battletoads](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Battletoads%20in%20Battlemaniacs%20%28USA%29.zip)
- [Super Street Fighter II](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Street%20Fighter%20II%20%28USA%29%20%28Rev%201%29.zip)
- [Super Metroid](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Metroid%20%28USA%2C%20Europe%29%20%28En%2CJa%29%20%28Virtual%20Console%2C%20Classic%20Mini%2C%20Switch%20Online%29.zip)
- [Super Mario World](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Mario%20World%20%28USA%29.zip)
- [Super Mario World 2 - Yoshi's Island](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Mario%20World%202%20-%20Yoshi%27s%20Island%20%28USA%29%20%28Rev%201%29.zip)
- [Super Mario Kart](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Mario%20Kart%20%28USA%29.zip)
- [Super Mario RPG](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Super%20Mario%20World%20%28USA%29.zip)
- [SimCity](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/SimCity%20%28USA%29.zip)
- [Contra III - The Alien Wars](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Contra%20III%20-%20The%20Alien%20Wars%20%28USA%29.zip)
- [Mortal Kombat](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Mortal%20Kombat%20%28USA%29%20%28Rev%201%29.zip)
- [Mortal Kombat II](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Mortal%20Kombat%20II%20%28USA%29%20%28Rev%201%29.zip)
- [Mortal Kombat III](https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/Mortal%20Kombat%203%20%28USA%29.zip)

![I can't help myself! I want them all...](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/canthelpmyself.png)

---


## scanmem


Scanmem is a tool for scanning and editing values in memory. It's an Open Source tool available in the main repository of most Linux distributions.

To install scanmem on Arch Linux:

```bash
sudo pacman -S scanmem
```

To learn how to use scanmem keep reading, or check out the manual:

```bash
man scanmem
```

Github repo: [scanmem](https://github.com/scanmem/scanmem)


---

# Theory

---

## Thinking about thoughts

### Memories and random access memory

When humans perform a physical process, we are by necessity thinking. We may employ memory, the experience of performing that process previously. But when humans perform an action it requires active thought, and cannot be accomplished by recollection alone. I.e. The memory of stepping on a brake pedal won't prevent you from rear ending someone stopped in front of you.

Computers operate in the same manner. Data that has been written to a computer's storage drive cannot be used to perform a dynamic action. You cannot execute a program from data written to storage, in the same manner in which we cannot drive a car with memory alone. We need to physically operate the vehicle, which requires our minds to employ active thought. 

The way memory is passive for humans applies in a similar manner to data written on a computers storage drive. Data that has been written to a drive can only be read or overwritten by a computer, remaining static otherwise. Before computers execute a program, they must read the program's data from storage into memory, and only then can it run the program.

---

### Where the analogy ends

Something I feel that is tricky for people new to low-level computing concepts, is that computers and humans use the same words for opposite meanings within the context of memory and thought. 

Data that has been written to a computers storage drive equates to memory as it pertains to humans. Conversely, thoughts as they pertain to humans are called memory for computers. Computers store their thoughts within random access memory (memory). When computers read program data from their storage drives into memory, computers are converting those memories into a collection of actionable thoughts - a process.

On a technical level, a process is a unit of work that is being executed or managed by an operating system. A process consists of the program's code and data, as well as any additional resources for the program to run successfully. Each process has its own space in the computer's memory, execution state, and system resources, which are allocated to processes by the operating system. Processes allow the computer to multitask, running multiple programs concurrently, managing the execution of each program.

If we can identify where the space in memory allocated to a process we are interested in, we can search that space for values that are of interest to us. If we discover a value of interest, we can use it's address in to change the value to something arbitrary. 

In general I am oversimplifying, but my intent is to provide enough of a grasp on this topic for someone green to understand how this hack works. I am still an amateur in the field of reverse engineering. If you are interested, and want to learn how reverse-engineering from more knowledgeable folk than myself, check out the last section in the blog: [Where do you learn?](#where-do-you-learn). 

---

**TLDR: If we can locate the space assigned to a program in a computers memory, we can start hunting for values that are of interest to us in that space. If we locate a value, we can change it to whatever we want.**

---

## Hacking games with differential analysis

Differential analysis is a technique used in computer programming to compare the differences between memory snapshots taken at different points in time. This technique is commonly employed in debugging and forensic analysis to locate specific values stored in memory that are associated with a particular PID.

---

### Isolating values that we want to change

The difficulty of isolating the value in memory is proportional to the length of your known values binary equivalent. Basically, the more complex of a number you supply, the easier it is to use differential analysis to find your value in the game's memory space. For example, finding the value 532,128 would be significantly easier than 1.

A computer can convey the integer value 1 in a single bit, whereas the number 532,128 requires 20 bits to represent.

Finding the integers [5, 3, 2, 1, 2, 8] in order in a program's memory space is definitely possible, but the odds of finding a single integer, 1, within the program's memory is exponentially greater. 

---

### From a probabilistic viewpoint
- The chance of 1 being the value of a random integer (0-9) is 1 / 10.
- The chance of 542128 appearing in order in a series of 6 random integers is 1 / 10<sup>6</sup> or 1 / 1,000,000.

My point isn't that you need to manually calculate probabilities to perform differential analysis, because you don't. Considering probability is just a framework for understanding how a values complexity applies to differential analysis. 


 My intention is to illustrate the fact that a more complex number is an easier needle to find in a haystack. 

---

### Hacking the SNES stack for fun and profit

When hacking SNES games, the space in memory you are scanning contains additional program data for Snes9x to function. Snes9x is running natively on your 64-bit CPU, but it's emulating a game that's built for a 16-bit CPU. That means that the maximum size of any address you will be looking for is going to be 8 or 16 bits in size, but no more than 16 bits. 

I only did some cursory research into SNES hardware. 20 minutes isn't much time to do thorough research, hack Shadowrun, and continue playing after a massively upgrading Armitage with bioware. 

If you are curious, SNES programming is extremely well documented: [Wikipedia](https://en.wikibooks.org/wiki/Super_NES_Programming). You might want to check out the [SNES hardware registers.](https://en.wikibooks.org/wiki/Super_NES_Programming/SNES_Hardware_Registers#:~:text=Scroll%20offset%20registers%20are%20all%2016%20bits%20wide.&text=Registers%20211b%20through%202120%20are%2016%20bits%20wide.)

Looking into this I found some interesting technical links, but [also an article about a guy who made a SNES game in 2020...](https://www.gamedeveloper.com/design/making-a-snes-game-in-2020)

TLDR: I'm going to go ahead and say that when hacking SNES games we are only looking for 8 or 16 bit address spaces.

---
#### An example of how larger values are easier to find
![Shadowrun for SNES hacked](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/hackgam.png) 

---

# Process

---

## Locating a SNES game in-memory

Rewriting the value at an address in a computers memory is a trivial task if you know the address. First, you need to identify the process in memory:


### Run Snes9x:

```bash
snes9x-gtk
```

### Locate Snes9x in-memory:

To locate a running process on Linux we can use `ps`. We can pipe the results of `ps` to `grep` and immediately figure out the Snes9x process identification number (PID).

```bash
ps aux | grep snes
```

### Interpreting the output:

```bash
red     	5703 25.8  0.5 1319752 205956 pts/1  SLl+ 17:06   0:00 snes9x-gtk
red     	5730  0.0  0.0   9088  2432 pts/0	S+   17:06   0:00 grep --color=auto snes
```

- The first line of output is Snes9x process information.
- The first numeric value on the first line is the PID for Snes9x.
- The second line of output is the process information for `grep`.

**With the PID for snes9x-gtk in-hand, 5703, we are ready to start hunting for values we want to change.**


---

## Writing an arbitrary value to an address in Memory
In the following example from hacking Shadowrun, I have identified the address containing the value associated with Armitage's hit points. I use scanmem's write command to set a value for the hit points, rather than using the set command, which would change the value for all 3 matches:

```bash
............ok
info: we currently have 3 matches.
3> list
[ 0] 5f3de259d4c2,  1 +   	97b4c2,  misc, 65, [I8 ]
[ 1] 5f3de3c12c92,  2 +  	13fec92,  heap, 65, [I8 ]
[ 2] 5f3de3c13088,  2 +  	13ff088,  heap, 65, [I8 ]
3> write i8 5f3de259d4c2 80
```

Provided I don't exit Snes9x, I can now reuse this write command at an arbitrary point in the future to top up Armitage's hit points.

The syntax is `write` > followed by the variable's type and length in bytes > then the address in memory > followed by the base-10 value to place in the buffer.

Note you can cause a buffer overrun by inputting a value larger than the address space you are writing to can contain. Causing a buffer overrun will result in scanmem writing null bytes to the address, setting the value to 0 for the purpose of the game.

### Before writing to the address

![Write hit points](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/hackshadowrunwritebuff.png)

### After writing to the address

![Write hit points 2](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/hackshadowrunwritebuff2.png)

---


## Saving an address
If you have successfully altered a desired value, you can record the address so that you can alter it again. Otherwise you will have to repeat the entire process if you want to edit multiple values at the same time. Alternatively you could run multiple instances of scanmem in different terminals.

#### Example of running multiple instances of scanmem in Zelda. Hacked rupees, mp, bombs and arrows:
![Zelda A Link to the Past hacked up and down](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/zeldaallhacks.png)
---

## Regarding the longevity of saved addresses
- The addresses you discovered will only be valid while Snes9x is left running.
- If you close & reopen Snes9x, the process will be allotted a new space in the computer's memory.
- The stored addresses will point to a location in the memory that does not pertain to the current instance of the program.

---


## Sharing hacks

If you have successfully identified a method that can accurately obtain a hard to locate address, please share it with me by opening an issue on this repository. I am planning on adding a SNES hacks recipe to the associated folder in the repo. I will add your hacks as well if you share them!

Just mark down the steps you took using `scanmem` and I will handle the rest.


---

# Execution

**Time to hack games and chew bubble gum...**


---


## How to hack games in 4 steps
1) We identify a value we want to edit.
2) We identify the location of our program in the computer's memory.
3) We use differential analysis to locate the value's address in memory.
4) We overwrite the value stored at that address with a new value.


---




## Example hacks

1) [Unlimited Rupees in Zelda](#unlimited-rupees-in-zelda)
2) [Unlimited Bombs & Arrows in Zelda](#unlimited-bombs-and-arrows-in-zelda)
3) [Super Fast Leveling in Chrono Trigger](#super-fast-levelling-in-chrono-trigger)
4) [Hacking non-numeric HP/MP Bars](#dealing-with-mana-and-life-point-bars)

---

### Unlimited Rupees in Zelda

In this example, I'm going to provide a literal value as the parameter that scanmem will use to search for matches.

For example, Link starts with 006 rupees, so I will provide scanmem with 006 as my parameter. At a binary level, this value tells scanmem to look for patterns of bits matching 0000000110.

**Note:** If you only provide the integer 6, you are telling scanmem to match patterns of bits matching 110. As discussed [previously](#hacking-games-with-differential-analysis), this will return a significantly greater number of matches than 006.

#### Gimme the Loot:
1) Run Snes9x and load a game.
2) Identify an in-game value that you want to change.
3) Identify the current PID of Snes9x:
	- `ps aux | grep snes`
4) Run scanmem as root:
	- `sudo scanmem`
5) Attach scanmem to Snes9x (example PID: 1764):
	- `pid 1764`
6) Search for matches containing the value you identified (example: 006):
	- `006`
7) You find 126,847 matches.
8) Return to the game and cause the value to change manually.
9) Return to the terminal running scanmem and input the updated value (example: 007):
	- `007`
10) You are left with 36 matches:
11) Return to the game and manually cause the value to change.
12) Return to the terminal running scanmem and input the updated value (example: 012):
	- `012`
13) You are left with two matches
14) Writing to the first buffer causes the rupees to count up on the screen sequentially, but does not have a permanent effect on the total number of rupees in the players inventory.
	- `write i16 568b984e6444 999`
15) Writing to the second buffer changes the number of rupees in Links inventory to the desired number permanently.
	- `write i16 568b984e6444 999`
- Congratulations, you have 999 rupees.

#### Identify the value you want to change:
![Unlimited Rupees in A Link to the Past 1](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/zelrupee1.png)
#### Search for the identified value with scanmem, then manually update the value in game:
![Unlimited Rupees in A Link to the Past 2](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/zelrupee2.png)
#### After narrowing down your matches, test the effect of writing new values to the addresses you have isolated:
![Unlimited Rupees in A Link to the Past 4](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/rupee4.png)
**999 Rupees, but a bomb ain't one!**

---


## Unlimited Bombs and Arrows in Zelda

Because life is more fun with explosives and projectiles.

In this example we will use a slightly different strategy for locating our address.

We know that in Zelda the maximum number of bombs or arrows a player can have at any given time is 99.


We will tell `scanmem` to look for a specific value. For further searches, we will tell `scanmem` to look for values that have depleted by a specific amount since our previous snapshot.

### Getting down to hacking:
1) While playing the Legend of Zelda - A Link to the Past (Zelda):
	- `snes9x-gtk`
2) You look up Snes9x's PID.
	- `ps aux | grep snes`
3) You run scanmem as root.
	- `sudo scanmem`
4) You input Snes9x's PID into scanmem.
	- `pid 1337`
5) You know that the maximum bombs a player can have at one time is 99.
6) You currently have 11 bombs.
7) You instruct scanmem the memory allocated to Zelda for values that match 11.
	- `11`
8) You find 133,012 values in the games segment of memory that match 11.
9) You place a bomb. You now have 10 bombs.
10) You instruct scanmem to search for matches reduced by 1 since the last snapshot.
	- `- 1`
11) Scanmem returns 165 matches.
12) You place a bomb. You now have 09  bombs.
13) You repeat the process and receive 1 match.
	- `- 1`
14) Now you have 99 bombs.
	- `set 99`
15) The same process works for arrows!

#### Steps 8 through 14:
![Hacking bombs in Zelda](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/hackbombs.png)

---

## Super Fast Leveling in Chrono Trigger
I would immediately ask: "Why can’t you level immediately?"

In Chrono Trigger, raising a character's experience has no effect on their level. This has to do with the programmatic choices that were made when Chrono Trigger was developed. Chrono Trigger has an additional stat that dictates the amount of experience required to reach the next level. That variable is the target for the hack.

I'll revisit the logic behind the why later, in [why I want to be a reverse-engineer](#why-i-want-to-be-a-reverse-engineer-and-maybe-you-do-too), but let's hack.

### To Level Super Fast in Chrono Trigger:
1) Run Snes9x and load the rom:
	- `snes9x-gtk`
2) Find Snes9x PID:
	- `ps aux | grep snes`
3) Run scanmem as root:
	- `sudo scanmem`
4) Point scanmem towards Chrono Trigger's PID (example PID: 1337):
	- `pid 1337`
5) In Chrono Trigger, navigate to the desired characters stats page.
6) Locate the value NEXT at the bottom right corner of the character sheet.
7) Input the value associated with NEXT into scanmem (example NEXT: 1337):
	- `1337`
8) In Chrono Trigger, locate the nearest bad guy, and provide a swift end.
9) Return to the selected characters stats page to retrieve the value for NEXT, which changed by the number of experience points you received for defeating your foe (example NEXT: 1234)
10) Input the new value for NEXT into scanmem:
	- `1234`
	- Scanmem will check which matches from the previous snapshot match the new value.
	- The variable is an integer that is larger than 8 bits (easy).
2) Set that value to 1 and then kill any monster.
	- Setting the value to 1 makes the next monster you kill provide trigger the game's condition for your character to level up.
3) Wax & repeat until the surface coat is shiny without blemishes.

This tells the game that the next time Chrono receives experience to trigger a level up.

#### Searching for values matching 2691:
![Chrono Trigger Level Hack 1](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/ct2.png)
#### Narrowing it down and finding the correct address:
![Chrono Trigger Level Hack 2](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/ct4.png)


---


## Dealing with Mana and Life Point Bars

SNES is full of games that have bars representing a player's health or magic points pool (hp/mp bars). These would seem obvious targets for the player to hack. I noted that Game Genie didn't contain a hack for Zelda's magic bar, however I was able to change it at my discretion.

It adds a level of difficulty if you do not have a fixed value to begin your search, but it doesn't add that many additional steps if you can locate some auxiliary information.

For example, in Zelda, Link's magic bar is a fixed value between 0 and 128. The mana cost of various magical actions taken by Link is [well documented online](https://wiki.zeldalegends.net/index.php?title=1/2_Magic). You can tell scanmem to match buffers containing values between 0 and 128.

You can then use a spell that you know the mana cost of. You can search for buffers that contain values between 0 and 128, of the mana cost to search for numbers that have depleted by that amount, and quickly find what you are looking for.

In Zelda, each heart represents 8 hit points. You can figure out the current value by multiplying your current full hearts by 8. If you have half of a heart, it's worth 4 hit points. For detailed information on damage values in Zelda, go [here.](https://gamefaqs.gamespot.com/snes/588436-the-legend-of-zelda-a-link-to-the-past/faqs/39556)

I also discovered you can override the game's max of 24 hearts, by setting values for Link's HP that are higher than normal. I have over 30 hearts in my save game.

### Zelda MP Bar:

1) Run Snes9x and load the rom:
    - `snes9x-gtk`
2) Find Snes9x PID:
    - `ps aux | grep snes`
3) Run scanmem as root:
    - `sudo scanmem`
4) Point scanmem towards Chrono Trigger's PID (example PID: 42586):
    - `pid 42586`
5) Hack your rupees so you have 999 rupees. Go to a shop where you can get a blue potion to fully refill your mana meter.
6) Tell scanmem to match values associated with 0. Note: There will be a lot of matches. I got: `157299429 matches`
    - `0`
7) Drink the blue potion to fully refill your mana meter in game.
8) Return to `scanmem` and search for matches that have increased by 128. I got: `144 matches`.
    - `128` or `+ 128`
9) Use a magic spell you know the value of. I have not received the in game item in that halves mana costs. I select to use the magic lantern, which costs 4 mana to use at full. Refer to mana costs [here.](https://wiki.zeldalegends.net/index.php?title=1/2_Magic)
10) Return to `scanmem` and search for values that have reduced by 4 since the last snapshot. I got: `1 match`
    - `- 4`
11) Now you have unlimited mana forever!
    - `set 128` or `write i8 {ADDRESS} 128`

#### Zelda's mana bar hacked with the above steps:
![Hacking the magic meter in Zelda - A Link to the Past](https://raw.githubusercontent.com/0x00wolf/red-team-cookbook/main/imgs/zeldamana.png)

### Zelda HP hearts

1) Run Snes9x and load the rom:
    - `snes9x-gtk`
2) Find Snes9x PID:
    - `ps aux | grep snes`
3) Run scanmem as root, passing Snes9x's PID as an argument:
    - `sudo scanmem -p 1532`
4) Multiple the number of HP hearts you have by 8 (half hearts = 4 HP).
5) Return to scanmem and search for that value. I have 3 full hearts of HP, with 5 hearts in total.
    - `24`
6) Return to Zelda and take some damage. My HP hearts are reduced by 1/2 heart. I am left with 2 1/2 hearts. 
7) Return to `scanmem`. I get: `2 matches`
    - `20` or `- 4`
8) I set the value at both addresses to the max my HP hearts can currently hold, 40. 
    - `set 40`
9) I return to game, see below.

#### With 3 HP hearts, I scan for addresses containing the integer base-10 24 (0x18 in hex, or 11000 in binary).
![Hacking Zelda - A Link to the Past HP hearts 1](https://github.com/0x00wolf/red-team-cookbook/blob/main/imgs/hearts1.png)
#### I take half an HP heart's worth of damage, I search for addresses containing the base-10 value 20 (0x14, or 10100). 
![Hacking Zelda - A Link to the Past HP hearts 2](https://github.com/0x00wolf/red-team-cookbook/blob/main/imgs/hearts2.png)
#### I slap in the value for my max HP (5 hearts x 8 hp = 40).
![Hacking Zelda - A Link to the Past HP hearts 3](https://github.com/0x00wolf/red-team-cookbook/blob/main/imgs/hearts3.png) 

---


# Why I want to be a reverse-engineer and maybe you do too

---
## Tricky values

In most cases, the technique of searching for a specific value and changing it will have the desired effect, but sometimes the effects may be surprising even if we have changed the desired value in-game.

For this method of game hacking, we care about how variables are stored in memory. We want to find them and edit them. But what happens when the value is being used in a function that we don't know about to do something we can't see?

Sometimes you will run into values that are suspiciously difficult to locate in memory regardless of your expertise at applying differential analysis.

This goes beyond low numbers that are difficult to locate without knowing the length of the buffer they are stored in.

---

## Zelda has multiple addresses for rupees

Zelda has at least two addresses that pertain to the number of rupees displayed on screen.

Placing a new value in one address causes the number of rupees to count up or down on the display, but after the visual effect is finished you are left with the same number of rupees that you started with. The other value contains the total number of rupees in the player's inventory.

Both numbers change what is displayed on screen, but only one contains logic that can be manipulated to change the number of rupees in the player's inventory permanently.

---

## Karma

I have personally struggled with editing Shadowrun's Karma value.

My understanding is that karma is relative to a hidden value, experience. I have read that standard enemies typically give between 1-2 experience, and bosses significantly more. It takes 8 experience points to generate 1 karma.

My theory is that Karma is the result of subtracting modulus 8 from the value for experience, and then dividing the result by 8. I have tried to isolate this variable, but without walking through the program with a more sophisticated tool, I haven't been able to crack that puzzle.

That is not to say that I haven't narrowed it down to a single match, because I have multiple times, through different methods. It just seems to have no effect in game.

It's possible that the times I have discovered a single match, it's a random variable with the same value that has undergone the same value changes. Perhaps somewhere a pixel is changing shades imperceptibly with my edits. Regardless, my karma remains the same.

---

## Enter reverse-engineering

To truly understand these nuances requires a deep dive into the software's underlying mechanics and structure. Walking through a program in memory and being able to reconstruct its operation is what reverse engineers and low-level computing experts do.

Being able to reverse engineer malware or exploit critical vulnerabilities are some of the most elite skills a hacker can pursue. If script kiddies use other people's tools, and hackers make their own, the reverse engineer is the next step in the evolution.

I'm still a rookie, but I won't be forever. Persistence in life, like a rootkit, is everything.

---

## Should I commit to learning things that are difficult to learn?
If you connect passionately with the following points, the answer is likely yes:
1) The world is full of fascinating problems waiting to be solved.
2) No problem should ever have to be solved twice.
3) Boredom and drudgery are evil
4) Freedom is good.
5) Attitude is no substitute for competence.

According to Eric S. Raymonds, one of the originators of the open source software movement, these are the fundamental elements of the hacker attitude. When I first read Eric S. Raymonds article, [How to Become a Hacker](), it set me on the path that I wake up excited for every day.

---

## Where do you learn?

If you are interested in learning how to walk through stack frames, reverse engineer malware, and discover zero-day exploits, I highly recommend that you look into [Open Security Training](https://p.ost2.fyi).

Knowledge I earned through completing OST courses, allowed me to figure out this hack in significantly less time than it took me to write the blog post! I have completed Architecture 1001 and Debug 1012. I am taking OS Internals course next.




