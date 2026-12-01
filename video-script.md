# Groundwork — demo video, full recording script

**Target: 3 minutes.** Each shot has what to do on screen and the exact words to say.
Read the words in your own voice — change anything that doesn't sound like you.

---

## Before you press record

- [ ] App open and fully loaded (local is smoother: `.venv\Scripts\python -m streamlit run app.py`)
- [ ] **Sidebar open, your name typed in** — the Practice tab needs it, don't fumble this live
- [ ] **Score two or three answers already**, so the Progress tab has a real chart
- [ ] **An answer copied to clipboard** to paste later — typing live is dead air
- [ ] Other tabs closed, bookmarks bar hidden
- [ ] This script on your phone
- [ ] One practice run, then one real take

---

## Shot 1 — The problem · 0:00–0:25

**SHOW:** The landing page, top of page. Completely still — do not scroll.

**SAY:**

> If you ask a chatbot for interview questions for a job you're applying to, you'll get
> six good-sounding questions back. Some of them come from the job posting you pasted.
> Others come from what the model assumes a job with that title involves.
>
> Nothing on the screen tells you which is which. You find out in the interview.
>
> This is Groundwork. Every question it gives you has to show its source.

*Stillness here is deliberate — they're reading your headline while you talk.*

---

## Shot 2 — Paste and generate · 0:25–0:55

**SHOW:**
1. Click **Start with your posting**
2. Click **Use a sample posting**
3. Scroll down the posting ~2 seconds so they see it's a real job ad, scroll back up
4. Click **Generate questions**
5. Hold still during the spinner — don't apologise for the wait

**SAY:**

> I'm pasting a real Data Analyst posting — responsibilities, qualifications, the usual.
>
> The app first works out what it's looking at. That's a deterministic rule, not a model
> call — word count plus a list of phrases that only show up in real postings. It tells
> you which mode it picked, so the behaviour is predictable.
>
> It's found a full posting, so it's using grounded mode.

*Point your cursor at the mode strip as you say that last line.*

---

## Shot 3 — Citations and verification · 0:55–1:45

### This is the most important 50 seconds of the video. Move at half speed.

**SHOW:**
1. Scroll slowly through two or three question cards
2. **Stop on one.** Rest your cursor on the green quoted line and leave it 3–4 seconds
3. Scroll up to the summary strip above the questions
4. Cursor on the strip
5. If there's a red card, scroll to it and hold. If not, say the line anyway over a green one

**SAY:**

> Here are the questions. And here's the part that matters — each one carries the exact
> line from the posting it was drawn from.
>
> But a quote is worth nothing if nobody checks it. So before these are shown to me, the
> app takes each quoted phrase and searches for it in the posting I actually pasted.
>
> Green means found. This question is genuinely grounded in that line.
>
> This strip at the top is the honest summary — how many citations verified, out of how
> many were offered.
>
> And if a quote can't be found, the question is marked in red — not deleted. That was
> deliberate. Hiding failures would make the tool look better and make it less useful.
> You should be able to see when the model made something up.

---

## Shot 4 — Coverage · 1:45–2:25

**SHOW:**
1. Scroll past the questions to the **coverage section**
2. Pause on the "4/8 requirements covered" figure before speaking
3. Run your cursor slowly down the list — two green rows, then two grey ones
4. Click **Write questions for the N that were missed**
5. Scroll to show the new questions arriving with their own green checks

**SAY:**

> Verification answers "is this quote real?". The next question is "what did it miss?"
>
> The app breaks the posting into its individual requirements and shows which ones
> actually got a question. Green with a number means covered, and by which question.
> Grey means nothing asked about it.
>
> Four of eight here. Investigating data quality — nothing asked about that. If I
> prepared with just those six questions, I'd walk in ready to talk about dashboards and
> SQL, and get caught out on the rest.
>
> So I can generate questions aimed only at the gaps — and those get checked by exactly
> the same verifier.

*Name a real grey row out loud. Concrete beats abstract.*

---

## Shot 5 — Practice and progress · 2:25–2:55

**SHOW:**
1. Click the **Practice** tab
2. Pick a question from the dropdown
3. **Paste** your prepared answer — don't type
4. Click **Score this answer**
5. Cursor over one dimension's reason text as you mention reasons
6. Click **Progress**, show the chart

**SAY:**

> The second half is practice. I pick a question, type roughly what I'd say out loud,
> and it comes back scored on four dimensions — specificity, structure, evidence, and
> whether I answered the question asked — each with a reason, not just a number.
>
> Attempts are saved, so answering the same question again next week puts both side by
> side. What you're looking at is the change, not a single score.

---

## Shot 6 — Close · 2:55–3:10

**SHOW:** Back to the coverage view or the landing page. Stop moving entirely.

**SAY:**

> The point of Groundwork isn't that it generates questions — anything can do that. It's
> that it tells you where every question came from, proves it, and shows you what it
> missed.
>
> I also measured it: across twelve job postings, 96% of its questions carried a citation
> that verified against the source, compared with 85% from the same model without the
> grounding constraints.
>
> Thanks for watching.

---

## Three habits that make it look professional

**Move slower than feels right.** You know where everything is; the viewer doesn't.
About half your instinctive speed.

**Pause two seconds before each section.** Silence while the screen settles reads as
confidence, and gives you clean cut points.

**Never narrate a mistake.** No "sorry, let me find that." Stop, pause three seconds,
start the sentence again. You'll cut it, and the silence makes the cut easy to find.

---

## After recording

1. Upload to YouTube, visibility **Unlisted**
2. Turn on auto-captions, then **edit them** — it will mangle "Groundwork" and "citation"
3. Copy the video ID: the part of the URL after `watch?v=`
4. Send it over and it gets wired into the page
