For teachers. Personal project. Not affiliated with or endorsed by any school.

# Teacher guide

This guide walks you through running an exam review with the Exam Study Coach. You can use all
of it, or just one piece. The study bot works fine on its own.

## 1. The idea in one paragraph

Most students study by rereading, which feels productive but does little. They also tend to
study what they already know. This system makes them look at evidence first: their own graded
tests, one question at a time. A lucky guess counts as a gap, not a point banked. A confident
wrong answer is the most valuable thing to fix. The AI coach then helps them turn that evidence
into a plan built on how people actually learn, and a coach card that keeps the study bot
focused on their gaps.

## 2. What you need before you start

- Your course's **topic list** for the exam, numbered. Students write these numbers on the sheet.
- A short list of **"why" codes** (reasons students lose points). A starting set is in
  [topic-list-and-codes.md](templates/topic-list-and-codes.md).
- Students' **graded tests** for the units on the exam. They can look at them in class even if
  the tests stay with you.
- An AI tool your school allows for students: a classroom platform like Flint, or another tool.
- About two class periods: one for the diagnostic sheet, part of one to start the coach.

## 3. Step by step

### Step 1: Make your diagnostic sheet

Adapt the [blank sheet](templates/diagnostic-sheet.md). One page per unit test, a row per
question, and a summary page. Keep it on paper. Writing it out slows students down enough to
be honest.

### Step 2: Run the diagnostic in class

Students go through each graded test and fill in a row for **every** question, not only the
misses. For each row they record:

| Mark | Meaning |
|---|---|
| ✓ | Knew it, got it right |
| G✓ | Guessed, got it right (a gap, even though it scored) |
| G✗ | Guessed, got it wrong |
| ✗ | Was sure, got it wrong (a misconception: fix these first) |
| — | Left blank or never reached (often a time problem) |

For each row that isn't ✓ they circle up to two "why" codes and write a few words on what went
wrong. Then they fill in the summary page.

Tips:
- Say plainly that the activity is graded (if it is) on honest, complete work, never on scores
  or on what students admit. Honest sheets make better plans.
- "Careless" is not a code. Students choose which kind of careless it was.

### Step 3: Set up the study coach

Fill in [prompts/study-coach.md](prompts/study-coach.md): your topic list, your why codes, your
exam dates, what students may use on the exam, and the study resources you actually have. Then
set it up [in Flint](setup/flint.md) or [another tool](setup/any-ai-chat.md).

### Step 4: Students talk with the coach

Students upload photos of their sheet (or type the summary page) and answer the coach's
questions, one at a time. It takes about 30 minutes. They leave with three things:

1. **A diagnosis in their own words.** The coach checks it against the sheet but never writes it.
2. **A day-by-day study plan** in a small table.
3. **A coach card** of under 120 words.

### Step 5: Set up a study bot for each unit

Fill in [prompts/study-bot.md](prompts/study-bot.md) once per unit. The bot gives explanations
and practice, checks work, and reads a pasted coach card to start on the student's weak spots.

### Step 6: Students study, then check in

Students follow their plan and start at least a couple of study bot sessions with their coach
card. Near the exam they write a short check-in themselves: what they did, what they skipped,
and what still feels weak.

## 4. What the coach's study plans are built on

The coach builds plans from a few well-supported findings. They're written into the prompt so
you don't have to explain them in class.

- **Practice, don't reread.** Practice testing and spaced practice have the strongest evidence
  of the common study methods (Dunlosky et al., 2013).
- **Spread it out.** Each weak topic shows up on two or three different days. For a test about a
  week away, the best gap between reviews is a day or two (Cepeda et al., 2008).
- **Mix it up** once the basics are back. Mixed practice trains students to choose the right
  method, and it beat blocked practice in a large classroom trial (Rohrer et al., 2020).
- **Fix errors with the reasoning.** Confident errors corrected with an explanation are
  corrected well (Metcalfe, 2017).
- **Make a specific plan.** Plans that say when, where and what help people follow through
  (Gollwitzer & Sheeran, 2006).
- **Protect sleep all week**, not only the night before (Okano et al., 2019).

## 5. How the coach card connects the pieces

The coach card is the bridge from the coach to the study bot. It says the student's weakest
topics, how they lose points (with an example), what they want the bot to do, and one thing that
doesn't help them. The student pastes it as the **first message** in any study bot. The bot
then starts with their weak spots and watches for their usual mistakes. A sample card is in the
[worked example](example/worked-example.md).

## 6. Keep your tests out of the bot

This matters more than any line in a prompt.

- **Never upload tests, answer keys, question banks or test versions into a student-facing
  bot**, even "for calibration only." On some platforms, students have found ways to see or
  download files attached to a bot. Assume anything you attach can be seen.
- **Describe topics, not questions.** The bot needs your topic list and your course's rules for
  showing work. It doesn't need your test.
- **Decide what you tell students about the exam.** If you share the format with students
  anyway, you can put that in the prompt. If you don't, leave those spots blank and the bot will
  say it doesn't know.
- Students will try to get the bot to reveal "what's on the test." The prompts tell it to say it
  doesn't have the test and offer practice instead. A prompt can be talked around, though, so
  never give the bot anything you'd mind students seeing.

## 7. Grading is yours

The AI never grades. If you count this activity toward a grade:

- Grade what students hand in: the completed diagnostic sheet, the diagnosis, plan and coach card
  from the coach, and their own check-in.
- Grade on honest, complete effort, never on test scores or on what a student admits.
- You decide every grade yourself. The coach never gives a score, a grade or a "you'd get full
  credit" message, and the study bot's practice feedback never counts toward anything.
- If you want the AI to help you read many submissions, it may only write a plain report for
  you (what's there, what's missing, what it's unsure of). Do this only in a tool your school
  approves for student data, with names removed. The report never suggests a mark. You check it
  against the student's work and decide every mark.

## 8. Before you use it with students

- Try the coach and a study bot yourself as a student. Try asking for test questions, asking it
  to write your diagnosis, and pasting a coach card.
- Check that every resource the coach names really exists and that students can find it.
- Check that the bot's chemistry is right on a few problems. AI makes mistakes. Tell students
  to ask you when something looks off.
- Check your school's AI policy and the age rules of the tool you chose.
