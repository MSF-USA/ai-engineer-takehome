# AI Engineer take-home: a question tool for field reports

Thank you for taking the time to do this. It is deliberately small.

- **Intended time: 30 to 60 minutes. Please stop at 2 hours at the very most.**
- **We are not asking for a working solution.** We are asking for your thinking, written
  down, with a little code. It is the starting point for a conversation in the interview.

## The problem

Imagine a colleague sends you this:

> Our field teams write hundreds of reports a year. Staff at headquarters keep asking the
> same kind of thing: "How many beds does that hospital have now?", "Was there a stock-out
> in June?" Today they search folders by hand. Could we have a tool where someone types a
> question and gets:
>
> 1. an answer taken from the reports,
> 2. the report it came from, so they can check it, and
> 3. a plain "I don't know" when the reports do not contain the answer

They have provided 40 sample reports in a folder. 

How would you build it?

## What you have

| Path | What it is |
| --- | --- |
| `data/reports/` | 40 sample reports, one file each. They are fictional: the places are real, the facilities, events and figures are invented |
| `data/questions.md` | 20 example questions staff might ask, provided by the initial requester. Some cannot be answered from the reports |
| `DESIGN.md` | The short form you fill in and send back |
| `FREE_MODELS.md` | Optional free AI models, if you want to use them in your answer. You are responsible for understanding the solution. |

Three examples of what a good tool would return:

| Question | Answer | Source |
| --- | --- | --- |
| How many trauma patients did Rue Colibri Emergency Centre treat in February 2026? | 412 | FR-009 |
| How many children were reached by the measles vaccination campaign near Hilltop Primary Health Centre in April 2026? | 11,460 | FR-018 |
| What is the monthly operating budget of the Camp Est Clinic? | I don't know | none |

## What to send back

Two things.

**1. `DESIGN.md`, filled in.** About one page. It has five headings; write a few lines or
bullet points under each. A simple diagram is welcome but not needed.

**2. A small piece of code.** Pick some small part of your design where you think implementation matters, and write it as real code.

- Roughly 20 to 100 lines is plenty.
- **It does not need to run from start to finish**, connect to an AI model, or handle
  every case. It may call functions you have described but not written.
- Python, JavaScript or TypeScript preferred. Another language is fine.
- Put it in a `code/` folder.

Send both back as a zip file or a link to a repository.

## You are ready to submit when

- [ ] Each of the five headings in `DESIGN.md` has something under it.
- [ ] There is at least one code file in `code/`.

That is all. If those two are true, you are done, even if you can think of more to do.
Write the "more" under the last heading instead of building it.

## How we use it

Your submission is not graded and we do not rank candidates by it. In the interview we
will ask you to walk us through your design and why you shaped it that way. We may,
depending, also iterate on ideas or concepts to account for practical issues or 
changes that could reasonably come up.

## Tools and cost

You do not need to run anything, install anything or have an account anywhere.

AI assistants are allowed but not required. A free one, such as the free version of
ChatGPT, is enough. Tell us what you used; it does not count for or against you. However
the words and code get written, make sure you understand them well enough to discuss.

## Good to know

- There is no single right design. We are interested in your reasons.
- If anything here is unclear, please reach out and we will clarify.
