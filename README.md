# Instruction It! 15-minute talk

December 2026

The one message to leave in the room: **AI is easy to try and hard to trust, so we put our rules, our checks and our experience around it.** Every part of the talk proves one piece of that sentence.

## The 15 minutes at a glance

Use 10 of the 17 slides and hide the rest (right-click a slide, then *Hide Slide*). They stay ready for questions.

| Time | Part | On screen | They should think |
| --- | --- | --- | --- |
| 0:00 | Opening | Slide 1 | This is about our work |
| 1:00 | The problem | Slide 3 | Yes, that is our day |
| 2:30 | Live: start a real job | The app | It is real |
| 4:00 | Tasks that link | Slide 7 | It saves the waiting too |
| 5:00 | The big idea: rules in the program | Slide 9 | This is not just a chat |
| 7:30 | The team’s memory | Slides 10 and 11 | We keep what we learn |
| 9:30 | The proof | Slide 12 | They tested it |
| 11:30 | Control and limits | Slides 13 and 16 | They are honest |
| 12:45 | Live: open the finished file | The app, then Word | It worked while we talked |
| 13:45 | The request | Slide 17 | I know what to say yes to |
| 14:15 | Questions | Slide 17 stays up |  |

**If you are late:** drop slide 7 first, then slide 11. Never drop the proof or the finished file.

## What to say, part by part

The quotes are written to be spoken. Learn the first and last sentence of each part, and say the middle in your own words.

### Opening (0:00, slide 1)

“Everyone here has tried AI. It gives you something good on Monday, and something different on Tuesday. So the question is not whether AI can write an exam. It can. The question is whether we can trust it to write *our* exam, *our* way, every time. That is what I built, and in 15 minutes you will see it do real work.”

Pause for two seconds after “every time”.

### The problem (1:00, slide 3)

“A course looks like one product. Behind it are eleven kinds of work: script, questions, covers, subtitles, translation, upload, checking. Each has its own format and its own small habits. Today those habits live in people’s heads. When a client corrects one of us, one of us learns.”

Then add your own number: “One course takes us about \_\_\_ hours of this.” Measure it before the talk.

### Live: start a real job (2:30, the app)

Type one real task and give it to Claude: resources for **one unit** of a finished script, *Only on this PC*.

“I write it the way I would tell a colleague. It chose the right feature by itself. If a file is missing, it asks for that one file. It is working now, on this PC. We will come back to it.”

### Tasks that link (4:00, slide 7)

“Tasks connect like building blocks. The script feeds the questions, and the questions go to Google Docs. I press Start once. And I can tell it: stop here until I have looked.”

### The big idea (5:00, slide 9)

This is the most important part. Slow down.

“If you ask an AI for 60 questions at once, the last ones tend to be weaker. You can tell it to go slowly, and it may forget. So we did not ask it. We made it impossible. The program accepts ten questions at most. It checks them, saves the good ones, and sends the faulty one back. The next ten cannot start before that.”

“Every exam question must quote the sentence in the script that proves its answer. The program then looks for that sentence. If it is not there, the question is refused.”

**The line to remember:** “An instruction can be forgotten. A rule in the program cannot.”

### The team’s memory (7:30, slides 10 and 11)

“When I fix a rule and press Save for everyone, each PC on our network has it in about a minute. If two people edit the same rule, nobody’s work is overwritten. Every version is kept, so we can always go back.”

Slide 11: “It also learns a client’s taste. I give it questions the client liked. It keeps the shape: how it opens, how long it is, how the options are written. It leaves the topic behind. Look at the first question and the last one: first aid, then chemical safety. Same style.”

### The proof (9:30, slide 12)

“I did not want to trust my own feeling, so we tested it.” Give only these three numbers, slowly:

1. “A second AI answered every question from the script without seeing our answer key. **229 out of 229 matched.**”
2. “We uploaded the exam to a test course twice and compared every question with the Word file. **132 out of 132 were correct.**”
3. “We hid five faults in a practice course and let the app take it as a learner. **It found all five.** One was a wrong answer key that failed a learner who got everything right.”

### Control and limits (11:30, slides 13 and 16)

“It works on copies of your files. Uploaded courses stay drafts. Nothing is published unless the job says so.”

“And it can be wrong. In our test, about two questions in three were ready as they were on one course, and about two in five on another. So a person still reads the exam. It removes the repeated work. It does not remove the responsibility.”

Do not apologise for this part. It is why they will believe the rest.

### Live: the finished file (12:45, the app)

“Remember the job we started? It worked while we were talking.” Open the Word file. Show one exam question, then the place in the script that answers it, and let them read in silence. The Word file does not print the proof sentence, so keep the script open beside it and find the place before you speak.

### The request (13:45, slide 17)

“I am asking for one thing: a two-week trial. Two people, one real course. We measure the hours and the corrections, and then you decide with numbers. AI is easy to try and hard to trust. This is how we make it ours.”

Stop there. Do not add “that’s it”.

## Six ideas that show you understand it

People are impressed by *why*, more than by features. Drop two or three of these where they fit.

1. **Use AI only where you need judgement.** Claude writes the question. A small program builds the Word file, places the right answers and times the subtitles, because a program does those the same way every time.
2. **The writer should not mark its own work.** We checked the answers with a second AI that never saw the key. An AI that sees the answer tends to agree with it.
3. **Test the test.** We secretly removed the right answer from 40 questions to see whether the checker would notice. It noticed 39 times, so its “all correct” means something.
4. **What the AI reads costs money.** An ordinary Claude Code session loaded about 33,000 tokens before any work. A job in the app loads about 7,300, because it gets only the instructions it needs.
5. **The speech stays on the PC.** Turning a video into text happens on our own machine and uses no tokens. For subtitles, the words come from the script and only the timing comes from the voice, so spelling mistakes from listening do not get in.
6. **Instructions have history, like software.** We store them in Git, the system programmers use for code. That is how we know who changed what, and how we bring an old version back.

## Questions they will ask

Answer in two sentences, then stop.

**Why not just use ChatGPT or Claude in a chat?**\
“For one set of questions, a good chat with our instructions is just as good. We tested that, and it was a tie on how many were ready to use. The difference is everything around it: the checks, the same rules for everyone, the upload, and the memory.”

**Did you program this yourself?**\
“I decided what it does, set the rules and tested it, and I built it with Claude Code. The first version to the current one took five days.” Say this openly: it is the strongest example of what AI can do for the company.

**Is our data safe?**\
“Files stay on your PC, but Claude has to read the text, so that text goes to Anthropic. On a Pro plan, each person should switch off model training in the privacy settings. A Team plan does not train on our content by default.” ([Anthropic on data use](https://code.claude.com/docs/en/data-usage))

**What does it cost?**\
“Each person needs a Claude plan. Pro is about 20 dollars a month, and a standard Team seat is 25, or 20 if paid yearly.” Check the [price page](https://claude.com/pricing) the day before. Heavy days can reach a plan’s limit; jobs then stop and continue later.

**What if it makes a mistake?**\
“The checks catch mistakes of form, such as a missing option or a repeated question. Meaning needs a person, and legal or medical content needs a specialist.”

**Will it replace people?**\
“It takes the copying, formatting and uploading. The reading, the deciding and the client stay with us.”

**How fast is it?**\
“A six-unit course took under 17 minutes to write: 60 exam questions, 6 exercises and 48 pop-ups. Our reading time comes on top.”

**What happens if you leave?**\
“The instructions are plain text that anyone here can read and change. The program and its guide are stored in a private repository, and a second person should get access to it.”

**What if the course website changes?**\
“Claude reads the page as a person does, so it often finds its way. If not, we correct the instructions once and everyone has the fix.”

**What is its biggest weakness?**\
“Its questions run long, and in our test the right answer was the shortest option in half of them.”

**When you do not know:** “I have not measured that. I will check and tell you by tomorrow.” Nobody loses respect for that sentence, and guessing is how people do.

## Words to know

Use a term only if you can explain it in one sentence.

| Term | Say it like this |
| --- | --- |
| Claude Code | The version of Claude that can work with files and programs, not only chat |
| Token | A small piece of text. AI use is counted in tokens |
| Feature | One kind of work, with its own instructions and files |
| Git | A store that keeps every version and who changed it |
| Hub | Our private store on GitHub where the shared instructions live |
| End-to-end encryption | Only the phone and the PC can read what passes between them (Android app) |
| Blind test | The judge does not know who wrote what |

## Claims to avoid

- **“It writes better questions than Claude in a chat.”** It was a tie. What you can say: 94% of its questions ask the learner to apply or judge, against 62% in the chat file. The chat file was easier to read. The judges were two Claude models, on one course.
- **“It trains the AI.”** It saves written rules and lessons. The AI itself does not change.
- **“Everything stays on our PCs.”** The text goes to Anthropic, and finished files are shared with the team as samples unless you switch that off.
- **“It saves us 80%.”** Give a saving only after you have measured it.
- **“It was tested with real learners.”** It was not. The learner check ran on a practice course.
- **“It has a second reviewer.”** That part is built but not released. Call it “coming in the next version”.

## Preparation plan

### Three days before

- [ ] Ask who will be there, and whether questions are inside the 15 minutes
- [ ] Write down how many hours one recent course took, step by step
- [ ] Choose a finished script with nothing confidential in it, and pick one short unit
- [ ] Hide slides 2, 4, 5, 6, 8, 14 and 15
- [ ] Read the talk aloud twice, without a clock

### Two days before

- [ ] Run the live job exactly as you will on the day, and time it. It must finish in under 8 minutes; if not, use a shorter unit
- [ ] Record that run as a video, as a backup
- [ ] Rehearse twice with a clock. If you pass 14 minutes, cut words. Do not speak faster
- [ ] Ask a colleague for the three hardest questions they can think of

### The day before

- [ ] Rehearse once, standing, with the real projector or screen share
- [ ] Check the Claude prices and your plan’s remaining usage. Run no big jobs that evening
- [ ] Put the backup video and a finished Word file on the desktop
- [ ] Learn the opening and the last two sentences by heart

### One hour before

- [ ] Plug in the PC, test the internet, silence notifications
- [ ] Close private tabs. Keep the app’s *Settings* closed on the shared screen
- [ ] In the demo job, switch off *Teach the team from this job*
- [ ] Open the app, the slides and the script, in that order
- [ ] Clear old tasks that show client names

## If something fails

| What happens | What you do |
| --- | --- |
| The job is not finished at 12:45 | Show the live progress, then open the finished file from the desktop: “This is the same job from yesterday” |
| No internet, or the plan limit is reached | Play the backup video and say that it is a recording |
| The result has a mistake | Point to it yourself: “This is why a person reads the exam” |
| Someone interrupts with a long question | “Good question. I have a slide for that at the end” |
| Your mind goes blank | Look at the slide, read its title aloud and go on |

Do not show a live upload to the course website or a live deletion. Both depend on a website you do not control.
