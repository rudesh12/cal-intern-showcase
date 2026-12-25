# Cal Intern

**An AI assistant that finds tech internships and first jobs for students in India. You ask in plain words, and an LLM answers with real, open jobs and says why they fit you.**

I built it for my own job search, and it runs online for me alone. The code is private, so this page shows the results.

<img src="pictures/cal-intern.webp" width="100%" alt="Left, the assistant: I ask which internships fit me best, and it answers with real jobs, each with a score and the reason why it fits. Right, the job list on a phone, best match first.">

## Results

| Counted on the live system, 25 December 2026 | |
|:---|---:|
| Open jobs collected | **30,546** |
| Companies | **1,882** |
| Tech jobs the assistant can search | **19,630** |
| Unclear postings the LLM has read since 24 December | **1,328** |
| Of these, answered and backed by a quote from the posting | **952** |
| Of these, left as "not sure" instead of guessed | **376** |

## What the LLM does

- **It shows today's jobs, not old memory.** It looks jobs up before it answers, and every job card comes from the database. A job that does not exist can't get one.
- **No quote, no answer.** Some postings don't say clearly what the job is or who can apply. The LLM reads those and must quote the line behind its answer. The quote is checked. Without one, the job stays "not sure".
- **It can only read.** A posting that says "ignore your rules" can't make it apply, send or change anything.
- **It never gets your resume.** The resume is read in the browser and stays there. Your name and email are not sent either.

**Behind it:** tool calling, context engineering, answers checked against their source, two LLMs compared on 100 unclear postings, and 28 automated tests, for example with made-up jobs, made-up quotes and broken answers.

## What else it does

- Finds open jobs and removes the ones that have closed.
- Leaves out jobs you cannot apply to, and says why.
- Puts the best matches first.
- Sends new matches by email.

<img src="pictures/jobs.webp" width="100%" alt="The job list, best match first, each job with a score.">

*Real pictures of the live system, taken early on 25 December 2026, when the list was shorter. They show jobs of the last two weeks. Company names belong to their owners, and none of them is connected to this project.*

## Built with

Go, Python, TypeScript, Next.js, PostgreSQL, Docker, Gemini API

## Want to try it?

The site is private, but you can reach out to me on [LinkedIn](https://www.linkedin.com/in/rudesh-kumar-40712b280/) and I will show it to you.

© 2026 Rudesh Kumar. All rights reserved.
