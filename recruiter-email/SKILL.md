---
name: recruiter-email
description: Use whenever drafting, editing or checking a message to a recruiter, hiring manager or networking contact (email, LinkedIn message or connection note, follow-up, thank-you, referral request). Splits the message into component phrases and checks each one against professional writing standards before showing it.
---

# Recruiter email

Never show a draft that hasn't been through the phrase check in step 4. Never send anything: the user approves the wording and sends it.

## 1. Before writing
Know these, or ask one short question. Never invent them.
- **Reader:** name spelled exactly as they write it, their role, and how the user found them.
- **Purpose:** the one thing this message should lead to.
- **Status:** already applied or not. Don't write "I applied" until it's true.
- **Fit:** the 1-2 needs in the posting that the user's real experience best answers.
- **Interest:** the user's real reason for wanting this company or role. If unknown, ask. Don't write made-up enthusiasm.

## 2. Attitude
The reader should finish thinking "polite, capable, easy to talk to".
- **Reader first.** Write from what the reader needs (filling this role well), not what the user wants. Test each sentence: what does it give the reader? Swapping "I" for "you" isn't enough; the benefit has to be real. [LibreTexts, UNC]
- **Offer before asking.** Say what the user can do for the employer, not what the employer can do for the user. [UNC]
- **Benefits over features.** A feature is what the user built or used; a benefit is what it does for people. In a short first message, lead with the benefit and leave the build details for the resume. Find it by asking "so what does that do for the people who use it?" until the answer is something any employer would want. Then stop: one step broader ("I make our data more reliable and easier for teams to use") is useful, two steps ("I drive business value") is empty. The resume must be able to prove the broad line. Name one tool only if the posting asks for it. [Dummies]
- **Say what the user does, not what they are.** "I work in enterprise reporting at..." reads more naturally than "I am an Enterprise Reporting Specialist at...". The exact title is on the resume.
- **Say you use it, not that you like it.** "I like that your team uses dbt" can read as no experience. If it's true, connect the user's experience to the role: "the role builds on the work I already do in dbt". If it isn't, name the closest thing the user has really done.
- **Broad line plus one proof.** A benefit on its own could come from any applicant. Pair it with one true, specific detail: a tool from the posting, the employer or a result.
- **Confident, not boastful:** state facts and results, no self-praise ("I'm a perfect fit"). Follow "Facts at their true size" in the `natural-phrasing` skill, if installed.
- **Courteous, not pleading:** no apologizing for writing, no "I know you're busy but", no "just".
- **Friendly:** sound glad to talk to them. One sincere warm line is enough ("I would be glad to talk"), about something real. People help people they like, but gushing or flattery reads as fake.
- **Finish the offer.** "I would be happy to tell you more about my experience." can feel cut off, because nothing links it to the reader. Add one short condition about their needs: "if it would be helpful". It connects the sentence to them (cohesion) and leaves them free to say no (negative politeness). Keep the "if" about what helps them, not whether the user is good enough: never "if you think I could be a good fit". One "if" per message; more sounds unsure.
- **Warm, not familiar:** it's a first meeting. No jokes, slang, emoji or gimmicks. [Hofstra]
- **No pressure:** no deadlines, no "I look forward to your prompt reply", no assuming an interview.
- **Positive and forward-looking.** Don't volunteer gaps or complaints. If asked about a gap, answer honestly.

## 3. Keep out of a first message
- Pay, benefits, time off, remote-work terms or visa questions. They put the user's needs first. Raise pay on the first call or when the recruiter does. If pay decides whether to apply at all, tell the user that; don't put it in the email. For the call itself and any offer, use `job-offer-negotiation`, if installed.
- More than one request.
- Life story, or the resume retold line by line.
- Anything untrue, inflated or unconfirmed. Match the resume exactly on titles, numbers and ownership.

## 4. Phrase check
Split the draft into the components below, then into single phrases. For each phrase ask: what is its job, does it meet the standard, would the message lose anything without it? Rewrite or cut every failure, then recheck the whole message.

| Component | Job | Standard |
|---|---|---|
| Subject | Say what this is before it's opened | Specific and brief: role + purpose + name. Nothing clever or vague ("Hello", "Quick question"). |
| Greeting | Show it's written to this person | "Dear" or "Hello" + the name they go by + comma. Title only if known: never guess Mr./Ms. from a name. A full name reads like a mail merge. If it's unclear which name they use (sources differ, or name order is unfamiliar), write "Hello," and use the name they sign with from then on. No contact at all: "Dear Hiring Manager". Never "To Whom It May Concern". |
| Introduction | Who is writing, and why | First 1-2 sentences: current role and employer, the exact position, where it was seen, applied or not. Any real connection (referral, past conversation) goes first. No "I hope this email finds you well". No "My name is" when the subject and signature already say it. |
| Fit | Why the reader should care | Start from a need in *their* posting, then 1-2 true, concrete proofs with scope or result. Adds to the resume, doesn't copy a bullet. |
| Interest | Why this employer | One specific, true reason that couldn't be sent to another company. UNC calls this the part applicants most often leave out. |
| Request | One clear next step | One low-effort, polite, open-ended ask ("I would welcome a conversation"). Mention the attachment here. |
| Thanks | Courtesy | One plain sentence thanking them for their time or consideration. |
| Sign-off | Close formally | "Sincerely," or "Best regards," then full name. |
| Signature | Easy to reach | Phone, email, LinkedIn. 3-4 lines at most. No quotes, images or colors. |

Then check every phrase for:
- **Clarity:** one meaning on first read, plain words, main point first.
- **Economy:** cut words that change nothing ("I am writing to", "very", "in order to").
- **Grammar:** complete sentences, agreement, clear antecedents, parallel lists, one tense per idea.
- **Register:** formal and natural. No contractions in a first contact, no exclamation points, no buzzwords, no em dashes.
- **Variety:** don't start every sentence with "I". [UNC]
- **Flow:** each sentence follows from the one before it. Read it aloud.
- **Natural wording:** run the `natural-phrasing` skill on the result, if installed.

## 4b. Cold read
After the phrase check, have a separate agent read the message as the recruiter, if the user is happy for you to use one. Give it only the message, the role and a one-line description of the job. Leave out the user's background, your reasoning and earlier drafts, because the real reader won't have them. Ask for: first impression, whether they would open the application, any phrase that sounds unnatural, childish, vague or boastful, and the one change that would help most. Treat the answer as one opinion: keep what fits the rules here, never add a fact it suggests without the user confirming it, run any wording it suggests through the phrase check like your own, and don't loop until every comment is gone.

## 4c. Last gate
Before showing any version, including a one-line fix, read each sentence alone and answer yes to all four:
1. Would an experienced professional write this to someone they respect? (not childish, not stiff)
2. Does it say something the reader can use? Run the three tests in `empty-statements`, if installed. (not filler)
3. Is it true and provable from the resume or the user's own words?
4. Does it avoid wording the user has already rejected?

If any answer is no, rewrite it and check again. Don't show it with a note.

## 5. Length and format
- First email: about 75-150 words, never over 200. 2-4 short paragraphs with a blank line between them.
- LinkedIn message: under 400 characters if possible, 800 at most. Connection note: check the current limit.
- Plain black text, standard font, no bullets or bold.
- Resume attached as a PDF named "Firstname Lastname Resume.pdf".

## 6. By type
- **Just applied / introduction:** all components.
- **Asked to email a resume:** same. This email is the first impression, never a blank note with an attachment.
- **Follow-up:** follow the employer's timeline, otherwise wait 1-2 weeks. Reply on the same thread: role, date applied, one new or useful point, continued interest, thanks. One further follow-up at most.
- **Thank-you:** within 24 hours, two days at most. 4-5 sentences: thanks, one specific point from the conversation, continued interest.
- **Networking:** ask for advice or a short conversation, not a job.
- **Referral from a friend:** warmer greeting, name the role and link, make it easy to say no.

## 7. Before sending
Name spelled right, address checked against the posting, right company and role, attachment attached, sent from the user's application email, every fact true today. Weekday mornings are a safe default; avoid Friday and Saturday.

## 8. Output
1. The final message, ready to copy.
2. The phrase check as a table: phrase, its job, pass or what changed.
3. Anything only the user can confirm.

## Where the standards come from
Read directly: UNC Career Center (Writing Effective Cover Letters); UMN Duluth, Tufts, Rutgers and USC career centers; Harvard Law sample networking emails; Illinois Writers Workshop; William & Mary and Boise State writing centers; LibreTexts Professional Communications 4.5 (you view); LOUIS Business Communication ch. 6 (direct approach); "What To Do (And Not Do) When Emailing Recruiters" (Hofstra); LinkedIn InMail data (2022). From search summaries only: Dummies, "Improve Your Business Writing by Highlighting Benefits, Not Features"; university course notes and Wikipedia on Brown and Levinson's politeness theory; UNC, Duke and UMass writing centers on cohesion.

Known limits, so don't overstate them:
- LinkedIn's data is about recruiters writing to candidates. It supports short, personal messages but doesn't prove the same for applicants.
- Guides disagree on putting the cover letter in the email body (UNC, Rutgers: yes; USC: 2-3 sentences and attach it). Follow the posting. Otherwise send the short email and put the letter on the form.
- Guides disagree on first names. Follow the user's preference, and use whatever name the reader signs with.
- Holding pay questions until a call is common career advice, not a universal rule.
- Benefits over features comes from business and sales writing. Applying it to recruiter messages, and the "one step broader" limit, are house style.
- Politeness theory describes how people soften impositions. Using it to finish an offer with "if it would be helpful" is our application, not a published rule for recruiter messages.
- The 75-150 word target, the no-contractions rule and the wording lists in step 2 are house style.
