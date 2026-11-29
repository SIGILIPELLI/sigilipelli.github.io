# Human content review checklist (per course)

Purpose: give a named person a repeatable way to read a course and record a genuine review.
Only record a review in `registry/reviews.json` (fields: `course_slug`, `reviewer`, `date`, `notes`) after
the reviewer has actually done every step below. Never record a review that did not happen.

## Start with these 10 courses (most visited / strongest topics; adjust to your analytics)
1. python  2. javascript  3. sql  4. excel  5. aws  6. ai-ml  7. kubernetes  8. docker  9. java  10. tally-gst

Plan for about 4-6 hours per course. Do one course at a time and fix what you find before moving on.

## A. Read (one lesson per level, plus the capstone)
- [ ] Read Level 1 lessons 1 and 5, Level 2 lesson 5, Level 3 lesson 5, Level 4 lesson 5 in full.
- [ ] Read the Level 4 capstone from start to finish.
- [ ] Every lesson has a clear objective in the first paragraph and teaches something a beginner could not get from a one-line definition.

## B. Accuracy
- [ ] Run every code example you read (or follow every step). Note anything that fails or is outdated.
- [ ] Check 5 factual claims per sampled lesson against official documentation.
- [ ] Versions, commands, prices, limits and screenshots match the current product.
- [ ] No invented tools, flags, APIs, laws or statistics. Cite sources for any figures.

## C. Original value (what Google's "low value content" test looks at)
- [ ] Each sampled lesson contains something specific: a worked example, a realistic scenario, a common mistake, or your own experience.
- [ ] Wording is not generic filler or repeated near-verbatim across lessons or courses.
- [ ] Exercises are meaningful and have a verifiable outcome (an expected output or a way to check).
- [ ] The capstone produces a working, realistic result.

## D. Learner experience
- [ ] Links work, images load, pages render on a phone.
- [ ] Order makes sense: no lesson relies on something taught later.
- [ ] Quizzes: correct answers are actually correct; explanations are given.

## E. Fix, then record
- [ ] Fix or rewrite every issue found in A-D. Record what you changed in the notes.
- [ ] Add a short "Reviewed by <name>, <date>" line to the course home page.
- [ ] Add the entry to `registry/reviews.json` and let the registry job publish it.

## F. What reviewers must not do
- [ ] Do not mark a course reviewed from a skim, from automated checks, or from an AI assessment.
- [ ] Do not claim subject-matter expertise you do not have; name the area you did review.

## Site-wide, once
- [ ] In AdSense > Privacy & messaging, enable and publish a Google-certified consent message (EEA/UK/CH).
- [ ] Add 2-3 sentences of the author's real background to About.
- [ ] Wait 2-4 weeks after the above and after traffic starts to grow, then request the AdSense review.
