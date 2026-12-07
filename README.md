For teachers. Personal project. Not affiliated with or endorsed by any school.

# Exam Study Coach

A setup guide and copy-and-paste prompts that help a chemistry teacher run an AI-assisted exam
review. Students look back at their own graded work, find **where and why** they lose points,
and leave with a study plan and a short "coach card" that points an AI study bot at their weak
spots.

It works inside a classroom AI platform such as Flint, or in any AI chat tool your school allows.

## The three pieces

| Piece | What it is | Who uses it |
|---|---|---|
| 1. Diagnostic sheet | A paper sheet. Students go through their graded tests one question at a time and record how each went and why. | Students, in class |
| 2. Study coach | An AI conversation. It reads the sheet, asks the student questions, and helps them write their own diagnosis, a day-by-day study plan, and a coach card. | Students, set up by you |
| 3. Study bot | An AI practice partner for one unit. Students paste their coach card as the first message, so practice starts on their weak spots. | Students, set up by you |

You set up all three. This repo is written for you, the teacher.

## The AI never grades

The coach and the study bot help students study. They never give a grade, score or mark that
counts. If you grade the activity, you decide every grade yourself, from what the student hands
in. See the grading section of the [teacher guide](TEACHER-GUIDE.md#7-grading-is-yours).

## Start here

1. Read the [teacher guide](TEACHER-GUIDE.md) (about 15 minutes).
2. Fill in the [diagnostic sheet template](templates/diagnostic-sheet.md) for your course.
3. Fill in the two prompts: [study coach](prompts/study-coach.md) and
   [study bot](prompts/study-bot.md). Every place you need to change says **[FILL IN]**.
4. Set them up: [in Flint](setup/flint.md) or [in any AI chat](setup/any-ai-chat.md).
5. Try it yourself as a student before class. The [worked example](example/worked-example.md)
   shows a full run with an invented student.

## Files

| File | What it is |
|---|---|
| `TEACHER-GUIDE.md` | How the whole system works and how to run it, step by step |
| `templates/diagnostic-sheet.md` | Blank diagnostic sheet to adapt and print |
| `templates/topic-list-and-codes.md` | How to write your topic list and "why" codes |
| `prompts/study-coach.md` | The study coach prompt, with [FILL IN] spots |
| `prompts/study-bot.md` | A unit study bot prompt that accepts a coach card |
| `setup/flint.md` | Setting it up in Flint |
| `setup/any-ai-chat.md` | Setting it up without Flint |
| `example/worked-example.md` | A full invented example: sheet summary, diagnosis, plan, coach card |
| `review/student-red-team.md` | Results of a review done from a student's point of view |
| `tools/`, `.githooks/` | The privacy scrub check run before every commit (see [teacher-privacy-scrub](https://github.com/redoxkiln/teacher-privacy-scrub)) |

## Privacy

- Have students leave names off anything they upload. A first name on the coach card is plenty,
  and they can use a nickname.
- Never upload or paste your tests, answer keys, or question banks into a student-facing bot.
  Students can sometimes see files attached to a bot. See
  [keep your tests out of the bot](TEACHER-GUIDE.md#6-keep-your-tests-out-of-the-bot).
- Check your school's rules on AI tools and the age limits of the tool you pick.

## License

Software (code and apps) is under the PolyForm Noncommercial License 1.0.0. Written materials (guides, worksheets, prompts, docs) are under CC BY-NC-SA 4.0. See LICENSE, LICENSE-CC-BY-NC-SA-4.0.txt and NOTICE at the top of the repository. Teachers, schools (public or private), districts, nonprofits and students may use, share and adapt all of it for free, with credit to Andrew Irvine. No selling and no paywalls. If you have a use that doesn't fit, open an issue and ask. This covers only Andrew Irvine's own work: bundled third-party libraries keep their own licenses (see NOTICE). Versions published before December 6, 2026 were under Apache 2.0, and copies obtained then keep those terms. All examples are invented.
