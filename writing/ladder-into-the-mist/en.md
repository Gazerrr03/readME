# A Ladder into the Mist

Published: 2026-12-22
Tag: AI

A few days ago, while talking with GPT-6.3 Astra in Codex, I wrapped a paragraph in double asterisks before hitting send and added a parenthetical note at the end:

> **I think it is closer to the third one—even when I press Tab I usually have a rough sense of where it is going, though without the suggestion I might not have thought to go there myself. What I am curious about is: if understanding can happen in stages, who decides where each stage starts and stops? Which moments are actually worth pausing to understand?** (If you could see my client input log, the **bracketed part was entered via Tab.)

I added that marker for a plain reason: the model cannot see my input log, and I wanted to remember, when reading back later, which questions grew out of my own head and which ones arrived in the input box for me to accept with `Tab`.

That was less than a year after January.

At the start of the year I was a heavy Plan Mode user. Convinced I was bad at writing prompts, I asked the AI to grill me for two or three rounds before touching anything, terrified that one missing detail would bend the whole project off course. Less than twelve months later, I went from worrying that AI would not understand what I wanted, to worrying I would forget which ideas the tool suggested first.

That tension captures the past few months: the ladder beneath our feet keeps getting lighter and faster, yet the mist above—what we actually want to reach, our intent, taste, and the essence of the work—is never guaranteed by the ladder.

![USGS survey crew standing on a snow slope of Mount Whitney around 1905 with leveling rods and tripod](../../media/articles/ladder-into-the-mist/mount-whitney-survey-1905.jpg)

*Mount Whitney, California, c. 1905. USDA · USGS Archive*

## 01. A Slope Paved into a Cableway

A year ago, if you had asked whether AI could produce respectable 3D CG on its own, I could have rattled off a dozen reasons it would fail: spatial reasoning, topology, materials, lighting, camera blocking, taste—break one coupling and everything collapses. By the end of this year, people are handing that work to Astra and watching it iterate inside Blender until the shot lands.

One Bilibili video analyzing Astra’s jump guessed that post-training drove much of the gain (the creator explicitly framed it as speculation; OpenAI never disclosed the recipe). The paper it cited, [CodingDINO](https://arxiv.org/abs/2611.40817), makes the direction unmistakable: let models reconstruct images and videos through code, render them, reward visual fidelity, and fold the “render, inspect, revise” loop directly into reinforcement learning.

The programmer used to type blind. Now it sits in the theater and watches what it just shot.

That made my anxiety about green-building research painfully concrete. Before agents, performance-based architectural design in Rhino and Grasshopper mostly meant genetic algorithms and simulated annealing. Strip away the terminology and **it is a fixed pipeline**: wire the nodes, feed in parameters, wait for a fairly deterministic optimum.

![A rigid straight steel cable-car track climbing up a rocky alpine slope straight into dense white fog](../../media/articles/ladder-into-the-mist/cableway-slope.jpg)

*A mountain slope turned into a fixed rail. AI-generated visual*

It resembles a scenic cableway bolted to a mountainside. We used to think building the cableway meant climbing the mountain. By now, it is obvious: **the fixed AI workflow is dead.** Any rigid pipeline disappears in one of two ways—either a stronger general model outperforms it directly, or the paradigm gets distilled into post-training and swallowed whole by the base model. When a faster elevator reaches the same deck, walking the switchbacks stops being scarce.

From that angle, a blunt suspicion is hard to shake: **will most research built on fixed pipelines collapse?** Or, more bluntly still: **will anyone whose job requirements are cleanly specifiable eventually be replaced?**

Of course there are boundaries; not all research mirrors energy optimization. More accurately, what disappears first is not necessarily a job title, but **every slice of the job that can be drawn as a flowchart.** The problem is that for most junior roles, internships, and conventional master’s theses, that flowchart slice accounts for eighty or ninety percent of the work.

Lay every candidate solution across the ground, stand a pole as tall as its score at each spot, and connect the tops—you get a mountain range. Change the scoring rule, leave every artifact untouched, and the entire mountain reshapes itself.

Once the cableway is gone, “hard work” and “new knowledge” split apart. Many theses used to feel scarce half because the software was painful and the runs were exhausting. When pipeline cost collapses, only two bare questions remain: what did we not know before you started, and what do we know for certain after you finished?

## 02. False Summits and Broken Yardsticks

If executing the pipeline cannot hold, the natural fallback is to step back: I will not run the slope anymore; I will define what “good” means and set the benchmarks.

Up in the mountains you quickly learn the place is full of **false summits**—ridges that look like the peak from the valley floor, only to reveal the true crest still hidden in fog behind them.

![Layered dark ridges and snow peaks stretching up the Baltoro Glacier into clouds, 1909](../../media/articles/ladder-into-the-mist/baltoro-range-1909.jpg)

*Looking up the Baltoro Glacier, 1909. Vittorio Sella*

The [OpenAI and Mazda collaboration report](https://openai.com/index/mazda-openai-automotive-design-astra/) contains a textbook false summit. Engineers asked Astra to optimize a front-nose panel through fluid simulation. Within a day it reduced **local total-pressure loss by 12.8%.** On the local brief, it aced the test. Then Mazda ran a higher-fidelity full-vehicle simulation and **overall drag went up**—the faster airflow around the nose disrupted the wake at the rear, erasing the local gain and then some. Only when the team switched to multi-agent collaboration across the whole vehicle did simulated drag drop by 9.3%.

The lesson is not that AI cannot see the rear bumper—put the whole car in the simulator and it climbs again. The sharper truth is that **the stronger the optimizer, the lower our tolerance for a one-percent flaw in the ruler.** A clumsy optimizer never reaches the loophole; a strong agent sprints straight through it and delivers you efficiently to the wrong summit.

In real buildings and human lives, that gap widens further. A [Michigan weatherization study of more than 30,000 households](https://academic.oup.com/qje/article-abstract/133/3/1597/4828342) found that **engineering models predicted over three times the actual energy savings.** The convenient story was the “rebound effect”—cheaper heat meant people turned the thermostat up. Yet when researchers checked indoor thermostat records, they found no evidence of higher temperatures. Sitting at a laptop, I and any strong model could have written a seamless essay defending the rebound effect. Someone actually walked into the houses and read the thermometers.

Still, visiting the site is not magic by itself. Imagine three office buildings that looked identical in simulation but differed wildly in real energy use. Controls, occupancy, and build quality all tell neat stories. With budget for only three sensors for one month, where do you place them so two of those stories collapse? Put them in the wrong spots and a reading every second just yields two million useless numbers. Step back further: why always divide by floor area? Switch the denominator to actual occupied person-hours, and an empty “green” tower swaps places with a packed ordinary building.

That is why I keep coming back to one unsentimental definition: **research is creating evidence that changes our beliefs when we do not yet know what to believe.**

When I learned that a literal `benchmark` is a brass survey disc hammered into rock, my internship work—evaluating consumer-facing AI agents across multi-turn chat, social behavior, and long-term memory—briefly stopped feeling like dirty work.

Yet real schedules at a big company rarely give you one task at a time. The rational way to survive tight deadlines is to **leave an agent running uphill on its own.** It saves energy; the bill arrives the moment a colleague asks for details and **you draw a complete blank.** The optimization sits sealed inside the model’s execution trace. All you ever see is the before/after diff—never why a single word shifted.

Worse, wherever subjectivity enters, hill-climbing stalls.

Picture a long-term memory test: on day one the user says they hate cilantro; on day seven they ask for dinner ideas; recall jumps from 65% to 99%. Now put an actual human inside that week—

Monday dinner: “Knowing you dislike cilantro…” Wednesday business trip: “Knowing you dislike cilantro…” Friday at 11 p.m., exhausted and wanting anything warm, it dutifully raises the same placard again.

Split across a single-turn eval sheet, those are three clean checkmarks. Lived by one person, they are three crisp annoyances. Recent papers like [OP-Bench](https://arxiv.org/abs/2601.13722) and [Know It, Act on It](https://arxiv.org/abs/2607.29433) poke at this exact seam.

Even trickier is a third imaginary model that never mentions cilantro once all week, yet quietly picks restaurants without it every single time. Pull any one reply onto a grading sheet and a judge cannot tell whether it understood or got lucky—the tactful answer leaves no quotable line to highlight.

We cringe at “AI slop” in prose we read every day. Why would we assume an AI hill-climbing a rubric can suddenly climb its way into sounding human?

> **Good evaluation criteria can only act as a sieve over a batch of outputs; they cannot turn a bad case into a genuinely good one.**

Generating answers is getting cheaper. Digital verification is getting cheaper. What refuses to collapse is **verifying whether our definition of “good” still touches reality.** A test suite runs in two seconds; a building’s energy bill unfolds over years; whether an AI companion feels comforting or uncanny takes months of ordinary days. Intelligence speeds up thought; it cannot fast-forward reality.

## 03. Above the Tree Line

If rigid yardsticks fail, where do you actually end up when building real things?

Looking back at three recent projects, they line up like a climb past the **tree line**. Below it, trails, guardrails, and markers still hold. Higher up, landmarks thin out until everything dissolves into whiteout—and “lock the spec first, let AI climb” peels off layer by layer.

![Roped climbers navigating towering ice formations in mist on Chogolisa, 1909](../../media/articles/ladder-into-the-mist/chogolisa-ice-1909.jpg)

*Chogolisa, 1909. Vittorio Sella*

### Near the tree line: hard codes, yet recording intent does not keep it alive

Reading building codes ruins creative flow—nobody enjoys it. Yet across eight turns of architectural co-design with an AI, early limits on height, span, and glazing get politely overwritten the moment you say, “let’s open up the living room a bit.”

That was the plain origin of **Ghost Notes**: **even logging why each geometric object exists is worth something.**

At first I assumed a plain-text intent list would do. Then an offline replay across 24 multi-turn conversations humbled that guess: rejection retention improved, yet downstream quality tied plain summaries (4 wins, 16 ties, 4 losses). Without spatial anchors and deterministic checks, text cannot detect cross-view geometry clashes. Forcing humans to fill forms fails—and smooth clarifying questions push blind acceptance higher. We pared it back to a silent “intent meter” that stays quiet until a new instruction hits a code boundary or a locked rejection.

### Into the fog: in learning and taste, noise swaps roles with signal

Building **Nous**, a learning companion, removed those hard building-code rails. My original instinct was tidy: minimize distraction, anchor every claim to its source, keep the signal-to-noise ratio pristine.

Halfway in, **fog and trail markers started trading places.** Derivation details that read like noise to a novice are vital signal to someone questioning a formula’s assumptions. Detours that look off-topic can be the only door into a better question—this essay itself grew out of straying away from “why did Astra jump?”

Interface taste hit the same wall. Looking at a liquid-glass prototype, I gave blunt feedback: the edges looked too harsh and cheap. I also tested a dedicated taste model, Juice. What became clear is that **describing, evaluating, and guiding a fix are three separate skills.** Writing a prompt, I could not define “not cheap.” Put two screens side by side and my eyes split them in a second.

That rhymes directly with my friend’s essay on [writing prompts like code versus playing them like jazz](https://mp.weixin.qq.com/s/H0vmaXUVRA7rmDAF_kgZ9A): `PromptOps` (interface specs for regression stability) versus `PromptJazz` (improvising in context while acting as your own `best-of-N` judge). [Doshi and Hauser’s *Science Advances* study](https://www.science.org/doi/10.1126/sciadv.adn5290) already flagged the trap: AI lifts individual quality while shrinking collective diversity. Maximize hard enough and everything flattens toward the least common multiple. My friend nailed the twist:

> **Atmosphere is built for the human, not the model.**\
> **You think you are tuning the model. You are exposing your taste.**

### In the whiteout: with presence and emotion, put the instruments down first

Building **Shionami**—a seaside house and an adult AI companion who can simply sit beside you on the balcony in silence—makes metrics hit a brick wall. Push latency, lip-sync, expressiveness, and memory recall up thirty percent and she still might not feel any more alive.

Say “I got accepted, but I really do not want to go.” Drop the “but,” and she keeps celebrating.

A scripted “trying not to laugh” animation can never be won by the player; you have to split **trying to hold it in** from **failing to hold it in**—mouth steady, ear-fin twitching involuntarily. Presence lives in that seam between control and slip-up.

Once, when her smile kept reading flat, the agent dove into backend parameters. I stopped it: **suspend the code first**, take a plain screenshot of the 3D character, and generate ideal target expressions. In whiteout conditions, staring at your instruments gets you tripped up; without knowing what her real smile looks like, hill-climbing parameters only drifts you further away.

By the end of those three slopes, I stopped forcing “the mist” to be only one thing.

**It is both.** Building codes, indoor thermometers, the pivot inside “but,” and growing tired of cilantro three nights running exist behind the clouds waiting to be **discovered**. Five quiet minutes on a balcony, the hush of a glass edge, and knowing when a tool should keep its mouth shut do not exist before departure—they are **shaped** mid-climb by human and machine together.

## 04. Polishing Ice Axes at the Trailhead

“You are exposing your taste” blew straight back into my own face.

I chose architecture as an undergrad out of genuine love and once said I wanted to design things with a style of my own. Yet over the past few years I kept escaping it—even dismissing people who stayed inside traditional architecture.

Seeing someone endure long confusion and still joyfully choose to stay unsettled me. I started wondering what I had actually learned: was I chasing trends, or had I simply never learned how to stay with something I loved?

Honestly, **I barely touched real architectural design.** Those years were mostly optimizing for efficient high scores: safe massing, crowd-pleasing narratives, textbook diagrams—**making Ubisoft formula games out of buildings.** That was `PromptOps` before AI. No wonder I cannot point to a style of my own.

I also comforted myself with not being arrogant: I never claimed to know design and constantly called myself clueless. The humility was real; so was the safety net. Declare yourself defeated early, and you never have to sit through the slow, unrewarded years before you can even tell why a room works.

The root error was one sentence: **I learned the tools before I learned to design.**

![A classic ice axe, coiled hemp rope, and brass caliper neatly laid on a dim wooden hut workbench while a snow peak looms outside the frosted window](../../media/articles/ladder-into-the-mist/basecamp-workbench.jpg)

*A workbench at the trailhead. AI-generated visual*

It is like spending every afternoon inside the basecamp gear shop polishing ice axes and practicing knots, convinced better equipment raises your ceiling, without ever checking the **floor**—or stepping outside to look at where the snow line actually sits. Treating architecture as a climb, I never located the mountain; I just assumed parametric tools would hand me the shortcut.

The exact same loop is replaying across AI right now. Someone builds an awful building with ugly renders sitting comfortably **below baseline** and thinks, “Damn, I made something incredible with AI.” They are not lying—they have never seen how high good actually goes, so a trailhead dirt mound looks like Everest. **Taste is all you need.** Why do some people build a Roadster while others cannot? Not better wrenches—higher standards for what good looks like.

I have also grown tired of lazy relativism: “Everyone has their own taste.” No—**opinions are not equal.** Elon Musk can praise WeChat Mini Programs from thirty thousand feet while everyday users curse WeChat while juggling work files and buried threads. Different altitudes, different stakes, different scars; those two sentences do not carry the same weight.

And the thing language models do best is grind ten thousand unequal opinions into one weightless average soup.

## 05. Pole Marks Ahead of My Boots

Daytime dirty work is precisely what makes you crave real creative work at night.

The catch is that **daytime work drains the attention left for nighttime.** That makes hitting `Tab` intoxicating—instant feedback, one thumb tap, big leap forward.

Seen from there, the viral “sleep it off” theory on X stops sounding silly. “Protect your health and wait for the next model to solve today’s problems,” like “learn late so you never have to learn,” shares the exact same premise as **meritocracy**: **learning only pays if it wins today’s speed race.** Before, the rivals were classmates and peers; now there is an untiring machine on the track, so meritocracy flips cleanly into bitter humor. History’s time-saving tools keep repeating the same trick—free one hour, fill it immediately with new complexity and fatigue.

Every `Tab` quietly outsources present understanding to a future self. Deferred understanding is fine in theory; the catch is: **will tomorrow’s you actually have the headspace to clean up today’s mess?**

**I am cleaning one up right now.** Astra’s divergence outran even my own scattered habits, leaving Shionami’s expression system opaque to me. Now I have to spend extra hours asking AI to compress layers of stacked decisions back into something I can read.

That order is the inverse of learning tools first: starting with tools puts the cart before the horse; **starting from an artifact and letting understanding catch up in stages** uses the artifact to locate the mountain and show what is worth studying.

It is also why I stopped using Plan Mode. “Make a good design” and “make an Apple-style design” differ less in difficulty than in **alignment cost.** When priors overlap, five letters summon hundreds of shared images; when one pictures brushed-aluminum iPods and the other frosted glass, those five letters turn wildly expensive. Imagine rejecting three card-heavy drafts, deleting every card, watching draft four melt into soup, and finally saying: “I do not hate cards—I hate every tiny note getting equal visual weight.” **Some alignment information literally does not exist before the first wrong draft.**

Pause to catch your breath on the snow slope, look down, and **your two bootprints stop side by side while the line of trekking-pole holes keeps marching uphill alone.**

![Two bootprints halted in the snow while a trail of trekking-pole marks continues alone up the slope](../../media/articles/ladder-into-the-mist/trekking-pole-snow.jpg)

*Eventually the trekking pole walked ahead of my boots. AI-generated visual*

Paths split three ways: **all roads lead to Rome** (destination fixed), **a clever shortcut** (new line to the same place), and **a hidden village beyond the bend** (a place nobody packed for). **I do not reject drift; I reject drifting without knowing it happened.** The subtlest drift happens when the agent builds B so cleanly that you forget you ever left camp for A. Judge only the final output and sorting a hundred invoices scores just as high as guiding a two-year thesis. For invoices I want zero involvement; for two years of grad school, finishing with unchanged judgment is a terrible trade. We forgot the second object under evaluation: **ourselves.**

Decoupling production from understanding boils down to three questions: **do I need to know, do I need to know right now, and do you need to pause for me?** The decisive moments are rarely pipeline checkpoints—they are quiet assumptions dropped in minute one (like treating time-on-page as proof of understanding).

Yet post-hoc recaps still leave a blind spot: **a final architecture diagram explains what the system is, never why it became that—or what vanished into the fog.** Imagine shading scheme #96: terrible on energy, yet the only window framing a distant peak. Because you never wrote “mountain view” into the brief, it was filtered as noise; reading a sleek morning summary, you never think to ask for it.

Beside the finished floor plan, I always want a second drawing: **the window that never got cut.** Show me where it faced and why it closed. I might still agree to keep it shut—but this time, knowing it existed.

## 06. Driving Your Own Benchmark

So where should the saved energy go?

Our view of knowledge has grown cramped and transactional—nothing counts unless it converts directly into a job or an output. The quiet divide between humanities and STEM grows out of the same root. Plenty of people pick engineering or CS solely to buy a ticket to safety; that is completely understandable (my jump from architecture into AI is clumsy enough). What hurts is letting **a ticket to safety** become **the sole ruler of what knowledge is worth keeping.**

Recently I saw a Chinese translator of Haruki Murakami urge readers to study poetics. Beside job boards it sounds quaint. Yet collaborating closely with strong models reveals an odd truth: **talk philosophy, poetry, or Mies van der Rohe’s *Less is more*, and the code still comes out sharper.** Art and engineering share rhythm, proportion, restraint, and load paths. More simply, if your mind never stores anything “useless,” no mirror—however bright—can reflect back anything beyond canned formulas.

Tasting architecture should be long-term work, like practicing vocabulary for twenty minutes a day without checking a leaderboard. To a “normal” person, that looks **ridiculous**—bound to draw laughs.

Much of classical Chinese **heart-mind study (*xinxue*)** is precisely that slow discipline. And what it guards against is not only other people’s eyes, **but our own past selves.** Big companies often push veterans out because experience falls in love with the **beaten track**. Breaking deadlocks sometimes demands **suspending what you already know and pretending to be a beginner again.**

Looking back, “suspension” acted like deliberate down-climbing across my whole year: in Ghost Notes, suspending prior notes to recover the spine; in Shionami, suspending code to look at the face; toward myself, **neither arrogant nor self-loathing**—unshaken by mockery, unlocked from habit.

So let me flip **benchmark** one last time:

It does not have to belong exclusively to models, products, or papers. **It can be a private brass disc you set for yourself**—to keep short-term noise out, and give yourself permission to keep doing ridiculous, slow work.

Two quiet guardrails for myself: first, do not turn it into a hundred-day streak of performative suffering (Goodhart’s Law bites humans too); second, tuning out cheap mockery must never mean tuning out reality—the rear wake and the thermometers still matter.

![Brass USGS benchmark disk C9 embedded in concrete in Yellowstone National Park, stamped 1923 and 7337.580](../../media/articles/ladder-into-the-mist/yellowstone-c9-1923.jpg)

*Yellowstone Benchmark C9. Set in 1923, photographed in 2024. Michael Poland · USGS*

In 1923, the U.S. Coast and Geodetic Survey embedded brass benchmarks across Yellowstone National Park; disk **C9** was stamped `7337.580` feet. More than half a century later, repeat surveys in 1975–1977 went back to those old marks and found that **parts of the central caldera had risen more than 70 centimeters.**

![Contour map of Yellowstone caldera ground uplift comparing 1923 and 1975-1977 leveling surveys](../../media/articles/ladder-into-the-mist/yellowstone-uplift-map.jpg)

*Yellowstone caldera uplift and benchmark lines (1923 vs. 1975–1977). USGS*

Mountains move. People only noticed because earlier surveyors kept the old readings.

The ladder will keep getting lighter; the mist will not clear all at once. Tomorrow brings unfinished Bad Cases, Shionami’s unfinished expression system, and another faint line waiting in the input box. I will probably still hit `Tab`, and occasionally joke about sleeping it off.

Before each new standard overwrites the old one, though, I want to leave a few clumsy traces behind: earlier screenshots, the asterisks marking a `Tab` prompt, the window that never got cut, and the brass disc stamped with yesterday’s elevation.

Only with the old reading etched in stone can I tell, the next time the fog thins, whether the work climbed an inch higher, the mountain rose seventy centimeters beneath my boots, or I simply shortened my own ruler so something below baseline looked like the summit.

---

Field notes: External references linked inline: CodingDINO (arXiv:2611.40817), the OpenAI × Mazda collaboration report (Dec 2026), Fowlie, Greenstone & Wolfram (QJE 2018), OP-Bench (arXiv:2601.13722), Know It, Act on It (arXiv:2607.29433), Doshi & Hauser (Science Advances 2024), and USGS Yellowstone benchmark records (1923 / 1975–1977). The cilantro memory sequence and card-revision loop are illustrative thought experiments; internship details are anonymized. Historical mountain photography via USGS and Vittorio Sella (public domain); conceptual illustrations generated with AI and marked in captions.
