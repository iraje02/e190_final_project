# Process log

CheckFirst: a phone-friendly web page that helps older adults check whether a message is a scam, and practice spotting scams.

## 2026-11-04 — Paper sketch and first mockup

*(Added late, on Dec 8, from my sketches.)*

**Stage:** Ideate, Define, Prototype, Test

**What I did.** Before CheckFirst I had other ideas: what happens to leftover food at the Hoch, how busy Mudd study spots, the machine shop and the makerspace are, cooking help for elders, and an app that helps elders manage their hospital bills and documents. I narrowed it down to scam help for older adults. My first point-of-view statement, from my proposal, was: "Older adults who live on their own need to check whether a text or email is safe and get their tech questions answered, because asking family every time feels like a burden, and help isn't always there when they need it." On Oct 29 I drew a paper sketch of three screens. The home page had three choices: check a text or email, ask a tech question, and practice for scams. The check page had a paste box, "how to copy/paste", "add screenshot" and "who sent it?". The result page had "Strong warning signs", reasons, and "Call bank: +1 xxx". On Nov 4 I turned the sketch into a mockup and showed it at the prototype presentation to all my classmates.

**What I learned.** I chose scam help because I wanted to build something my grandparents would use, but that a larger audience of other elders could also use, and that's accessible for everyone. Cooking help already has a lot of competing apps, and it would have to account for many dietary issues (diabetes, cholesterol, etc.). Medical bills and documents raised privacy issues. At the prototype presentation, my classmates made a good point about "Help with my phone" and other tech help: instructions could be misleading because phone models and brands are all different.

**What changed because of it.** From the sketch to the mockup:
- I dropped "who sent it?" because it's simpler to just paste.
- I dropped "add screenshot" because it was part of a feature meant to help with any tech issue. I ditched that so I could properly focus on the scam check and practice.
- The result became a plain verdict ("This looks like a scam / Please don't tap the link") with numbered reasons and a note that it's a computer's best guess.
- The advice changed from calling a phone number to checking the company's own app or website, because scammers fake numbers, and looking up the official contact yourself is a safer habit to teach.
- The tech question became step-by-step "Help with my phone" for iPhone or Android.
- I added a "Your recent checks" list.

After my classmates' feedback, I dropped "Help with my phone" and kept it as a stretch goal. My point-of-view statement was rewritten on Nov 29 (see that entry).

**Evidence.** No commits; this entry is my paper sketch and mockup.

![Paper sketch of the home, check and result screens](process/2026-10-29-paper-sketch.png)
![First mockup](process/2026-11-04-mockup.png)

**Next.** The clickable mockup in my Nov 15 entry.

## 2026-11-14 — Building something for my grandparents

**Stage:** Empathize, Define, Ideate

**What I did.** I started with ideas for an app or website for 5C students, but I wanted whatever I make in this class to be used by me, my mom, or my grandparents. I talked with my grandparents and my mom, who live back home, a 16-hour flight away. From that I came up with CheckFirst: a web page where anyone can copy and paste a text message or email and find out whether it's a scam, using the Google Safe Browsing API, plus a practice mode where people learn how to spot scams. Today I wrote CONTRACT.md, similar to Lab 7, with the rules for everything the website is supposed to do.

**What I learned.** Older people, my grandparents included, can be very tech savvy and still be unable to tell whether a message is a scam. They commonly get text messages, phone calls, and emails telling them to do something or open a website, and it creates a lot of fear in their minds. My grandfather is better at spotting scams, but my grandma, not so much.

**What changed because of it.** I dropped the 5C student ideas and decided to build something for my grandparents instead: a scam checker with a practice mode.

**Working with AI.** I made my CLAUDE.md file with the project's stack and rules. I was having some issues with the reflect skill, so I changed a couple of files to make it work.

**Evidence.** 28554f2 (CLAUDE.md, reflect skill), #1 (CONTRACT.md and .gitignore), #2 (reflect skill fix)

**Next.** Talk to people in the elderly community to really empathize with them and understand their problems. I want to find out whether other older people have the same issues, and what kinds of fears they have. One is safety: there are already a lot of apps that do what my web page is meant to do, but many of them make you give up access to your phone, call logs, message logs, and emails, which you really shouldn't do. I want to know how much older people think about that. I also want to figure out what would help them most and why: when they run into a possible scam, can they reach someone to ask, or not, and why would they need this web page? Then slowly move into prototyping: building the website, its design and layout, and the API parts.

## 2026-11-15 — Design feedback from Professor Dodds

**Stage:** Prototype, Test

**What I did.** I made a clickable mockup prototype of the website in a Claude.ai chat and showed it to Professor Dodds. He really liked the idea. I also cleaned up my CLAUDE.md.

**What I learned.** Professor Dodds pointed out that the recent checks take up a lot of space on the home page, and suggested making the check and practice sections larger and clearer. He also suggested that instead of the button, I use a slider that allows for larger text. He asked how practice mode is going to work, and whether it would work by feeding an LLM a dataset of example messages and emails and how to tell them apart.

**What changed because of it.** I'm going to make the design changes he suggested, and look into datasets I can use to train an LLM for practice mode.

**Working with AI.** I cleaned up CLAUDE.md: I fixed the wording, added "Follow CONTRACT.md for what the app does," and changed "Never edit anything in CONTRACT.md" to "Don't change CONTRACT.md unless I ask. Propose changes in a PR."

**Evidence.** d8e3b0e (CLAUDE.md update)

![Clickable prototype home screen I showed Professor Dodds](process/clickable_prototype.png)

**Next.** Make the design changes, look into datasets for practice mode, and pivot to writing the code and building the website into an actual URL for design reviews.

## 2026-11-15 — From prototype to a live website

**Stage:** Prototype, Test, building

**What I did.** Tonight I went from prototype to a live website. First I deployed a hello-world FastAPI app to Railway (#5). My Railway trial had expired, so I had to choose between paying for Hobby or switching to something like Vercel. I stayed on Railway at $5 a month because it's the course stack and staff can help me debug it. Railway also couldn't load my branches until I gave its GitHub app access to the repo. Then I built the real scam check with the LLM (#6). Once it worked, I didn't like the UI: it felt bare and boring, didn't feel like a real website, and only worked as a phone layout. So I made a second design reference that works on laptop and phone, with a nav bar, a hero with a phone showing a scam text, how-it-works steps, and common scam types (#8). After deploying it, I checked the website on my phone and the nav buttons only showed up on the laptop version, so I added them for phones too (#9).

**What I learned.** The first time I tested the check live, it failed with "credit balance too low." From the Railway logs I figured out the code was calling Anthropic directly with my own account, but our Glassroom key speaks the OpenAI API. Railway's deployment logs were really useful for figuring out why things weren't working; the API key issues were only something I could figure out by looking at the logs. The good news is the error message showed exactly as designed every time it failed, instead of breaking the page. I also learned how effective my AI workflow is: building the prototype first on Claude.ai, then giving Claude Code reference HTML files to build from.

**What changed because of it.** I switched to the OpenAI SDK pointed at Glassroom with claude-haiku-4-5 (#7), then fixed one more error where the variable name in Railway didn't match. I revised my second design by cutting some things that made the website look too "AI generated," and added buttons to the nav bar for easy navigation. After testing on my phone, I made the nav buttons show on the phone layout too.

**Working with AI.** I prototyped the design on Claude.ai, saved it as a reference HTML file in docs/, and had Claude Code build the real page from it, first for the phone-only version and then for the laptop-and-phone version.

**Evidence.** #5 (hello-world deploy), #6 (scam check), #7 (switch to Glassroom), #8 (redesign from design-reference-v2.html), #9 (nav buttons on phones)

![First live version, before the redesign](process/initial_website_deployment.png)

**Next.** Add the database and the last-check line, add Safe Browsing, and then test and ask others for feedback on how the website is looking.

## 2026-11-15 — Finishing the core of the app

**Stage:** building, Test

**What I did.** Tonight I finished the core of the app. I added Google Safe Browsing to the check (#11): it pulls the links out of a message, checks them against Google's list, and gives the result to the model. If a link is flagged, the result is always "Likely scam." Then I built practice mode (#12) with 12 example messages, 8 scams and 4 real ones. The answer stays on the server so it can't be seen in the browser. Then I added the database (#13): a device code saved on the phone, a table for checks with no message text saved (just the level, a short topic, and token counts), and a table for practice attempts. The home page now shows the last check, and practice shows an all-time score.

**What I learned.** Testing showed why I need both Safe Browsing and the LLM: my fake package link wasn't on Google's list, but the LLM still caught it from the wording. After merging the database, the Railway deploy crashed with "No module named psycopg." It worked on my laptop because locally the app uses SQLite, so it never needed a Postgres driver. Newer SQLAlchemy expects psycopg 3, not the older psycopg2 driver I had installed.

**What changed because of it.** I swapped the Postgres driver in requirements.txt from psycopg2-binary to psycopg 3 (#14), and the practice data and checks now survive a redeploy. I also changed how I think about practice mode since talking to Professor Dodds: instead of training an LLM on a dataset, the plan is to give the model a few of my examples as a pattern and have it write new messages aimed at the signs each person misses.

**Working with AI.** I added two lessons to CLAUDE.md under "Mistakes to avoid": the LLM goes through Glassroom with the OpenAI SDK, never the Anthropic SDK directly, and because the app uses SQLite locally, any database package change has to be checked with a Postgres URL before merging.

**Evidence.** #11 (Safe Browsing), #12 (practice mode), #13 (database), #14 (psycopg 3 driver fix), 1a8557c (CLAUDE.md mistakes to avoid)

**Next.** Test the live site with older adults (the paste test and practice mode), have the LLM write practice messages, and start the cost-benefit analysis using the token counts.

## 2026-11-17 — Design review with Carlos and Fia

**Stage:** Test

**What I did.** On November 16th we had a design review in class. I presented my working website to two of my peer reviewers, Carlos and Fia, one at a time. During the review we also tested the check live with a real email one of my classmates had sent me.

**What I learned.** In my first review, Carlos said the training is really good and the main function works. He said practice mode is really well done but needs more examples. The one thing he'd change is how hyperlinks are handled: in a scam it's easy to hide sketchy links, so they might sneak by. A link in an email can show one name while the link actually attached goes somewhere else. When you copy the email, you may only get the name that's shown, not the real link you'd go to if you clicked it. Forwarding the email would keep the real hyperlink. The live test showed a related problem. When I pasted just the hyperlink from my classmate's email, the check called it a scam. When I pasted the whole email, which is honestly very hard to do, it said it wasn't a scam, because it came from an HMC email address and was also sent to other students. In my second review, Fia's first question was how people will know how to get to the app or website in the first place. She asked about a browser extension, or an easy way to get the whole email into the check, the same thing I'd noticed. She said the announcement and text size changes are a good addition because they add clarity. The thing she'd change is the top tabs. When she switched from Check message to Practice, the tab's color didn't change to confirm where she was, and that confused her. I asked whether the home page was too cluttered, and the answer was not really, which is a good sign.

**What changed because of it.** This demo made me realize I want to add email forwarding, so the whole email reaches the check with its real links intact instead of only what shows when you copy it. I also want to fix how a link pasted on its own gets judged without the rest of the message. Because of Fia's feedback, I'll make the top tab change color so you can see which one you're on. Because of Carlos's feedback, I'll add more practice examples, using an integrated AI to write them.

**Evidence.** Carlos's and Fia's design review worksheets.

![Carlos's design review worksheet](process/2026-11-16-design-review-carlos.jpg)
![Fia's design review worksheet](process/2026-11-16-design-review-fia.jpg)

**Next.** First, make the changes from the design review. Second, build the email forwarding method. Third, interview other people, specifically older adults.

## 2026-11-20 — Feedback from my mom

**Stage:** Test

**What I did.** I sent my mom the link to my website and asked her for feedback. She's about 53, so she's outside the age group the website is meant for. She tried both practice mode and the message check with messages she'd actually gotten.

**What I learned.** First, she didn't realize there were multiple practice questions. Her first reaction was "Oh, everything is a scam. Is there anything that's not a scam?" I told her practice mode has 12 questions, 8 scams and 4 real ones. Then she clarified that she meant the message check. Most of the links she tried, ones she knew were not scams, came back as "This looks like a scam, please do not tap any links." She said, "Ideally this should have been an okay link, because I have used this." She tested another link she knew was a real website, and it again said scam. The main reasons it gave were that it was a shortened URL that hides where it actually goes, and that the link contained what looks like a bank name, which scammers often use. Her real messages did come from her bank. She said, "I think in general it's difficult to say if it's a scam or not." Her suggestion was that the website should check whether the link goes to a legit website. Then she showed me a payout message from one of her banks. She really liked the "what to do" message at the end, which said to contact Kotak Life directly using the phone number on your policy or their official website. She said that part was good. Her main feedback was that on top of the API we're using, the website itself should check the link, instead of making the person check whether it's legitimate. If the link goes to a 404 page that doesn't exist, the website should tell them directly that it isn't a real link.

**What changed because of it.** After hearing this feedback, I think the website is currently too cautious. It flags real links just because they're shortened and full of random letters, and some real links are temporary, made for one-time use. The plan is for the website to check the link itself so the user doesn't have to. For example, an agent could click the link and look at the website it opens. If it's a real website that looks legit, the message is fine. If it's a dead end, leads to some sketchy business, or tries to get permissions, it's a scam. I'm not changing practice mode for now, because my eventual goal is to have many more questions instead of the 12 I made myself.

**Evidence.** No new commits; this entry is my mom's feedback.

**Next.** Build a way for the website to check the link itself, maybe by adding another AI model or training my own agent to do it. This tests whether having the website check where a link goes cuts down the false "scam" results for real messages, without the older adult ever having to click the link.

## 2026-11-26 — Thanksgiving test with two older adults and two caregivers

**Stage:** Test, Empathize

**What I did.** On Thanksgiving I tested the website with two older adults (a grandmother and grandfather) and two caregivers. I translated the whole website into Spanish with Google's translate feature, which helped the grandparents. First they went through all of the practice mode. Then they tried "Check this message" on their own phones while the caregivers watched over their shoulders. I also asked them whether they use email, and whether scam messages are a problem they run into.

**What they did and said.**
- **Practice mode:** at first they weren't sure whether every example was a scam. Then they realized not all of them were. They said practice was very helpful. Some examples showed them signs to watch for that they hadn't thought about before, like who an email is from, whether the contact is saved, and whether someone is asking for money even when the contact is saved.
- **Check this message:** at first they said they had no idea how to copy and paste something in. I pointed them to the instructions further down the page, and the caregivers helped read them out. After that, the grandparents switched to their messages, tapped a message they'd received, copied it, came back to the website, and pasted it in.
- **Feedback from the caregivers and the grandparents:** make the copy-and-paste instructions a little more detailed, but not so much that older users get overwhelmed.
- **Email:** they said they have never used email and have never had a scam email.
- **Do they run into this?** They asked why I was building the site. I told them I live further from my grandparents than I'd like, so I'm not there when they need help. They said they're lucky to live with one of their sons, who can help them. They said that 99% of the time they're on the cautious side: they ignore any message about money. If they're suspicious, they ask their son. They said they really sympathize with my grandparents.

**What I learned.**
- I assumed a lot of older adults use email, because my grandfather uses email a lot and sees a lot of scams through it. These grandparents have never used it. Email may matter less than I thought.
- Copy and paste is a real barrier. They got through it with the instructions and a caregiver nearby, but not on their own at first.
- Hearing that they rely on a son who lives with them, and that they sympathize with my grandparents, made me empathize with the problem more. It showed me how big an issue it is for people who don't have someone at hand.

**What changed because of it.** No code has changed yet. It shifted my focus: email support is now a stretch goal. I'm focusing on the "be careful" cautiousness my mom emphasized, and on working on practice mode in more detail.

**Evidence.** No commits; this was an in-person test.

**Next.**
1. Make the copy-and-paste instructions a little more detailed without overwhelming people. This tests whether older adults can paste a message without a caregiver's help.
2. Work on the "be careful" cautiousness and on practice mode in more detail.

## 2026-11-28 — Making the current tab green, and an old CSS file

**Stage:** building, Test

**What I did.** I acted on Fia's design review feedback about the top tabs (#19). My first try only filled the current tab green, but "Check a message" was still dark all the time. I decided the Check tab should only be dark green when I'm on the check page where I paste stuff, Practice only when I'm in practice mode, and the home tab only on the home page. I renamed "How it works" to "Home," so the tabs now read Home, Check a message, Practice. I also kept Check green on the result screen, since that's part of checking.

**What I learned.** After I merged #19 and Railway updated, the website showed the new "Home" tab, but the current tab was still a very faint, thin light green halo instead of the dark filled tab. Railway had the new CSS, but my browser was still using the old style.css file it had saved. The server never told browsers to check for a newer copy, so the browser reused its saved one. Older adults wouldn't know to hard refresh, so any style change I make could look broken to them.

**What changed because of it.** I changed main.py so the server tells browsers to check for a newer page, style.css and app.js every time (#20). If nothing changed, the server just says "not changed," so it's still fast.

**Working with AI.** I stopped Claude Code partway through deleting the branch to point out that the live site still showed the halo. Instead of changing the CSS again, it checked what the live site was actually serving and found the CSS was already right.

**Evidence.** #19 (fe26490, f2c8c3a, a937633: active tab green, Home tab, Check green on results), #20 (e79fabe: browsers check for newer files)

**Next.** Once #20 is live, check the tabs on my phone. After I confirm that works, I'll go back to improving practice mode, using AI models to write examples of scams so there aren't any repeats. I'll also work on practice mode in more detail, and make the copy-and-paste instructions a little more detailed without overwhelming people.

## 2026-11-29 — A scam tester, and the first "before" run

**Stage:** Test, Prototype (building a test tool), Define

**What I did.** After my mom's feedback, I wanted a way to know whether a change to CheckFirst makes it better or worse, instead of finding problems by chance when someone tries it. So I built a test set and a Claude Code subagent called scam-tester that runs it.

For the test set I used the SMS Phishing Dataset by Mishra and Soni (Mendeley, 2022), which has 5,971 text messages labeled ham, spam or smishing. When I looked at it, I found that none of the 4,844 real (ham) messages has a link. They're mostly casual texts between friends, so on their own they can't test my mom's problem: real messages with shortened links. Most of the scams are old UK prize messages, with no package or toll scams. But there's a group of Indian scams (Paytm KYC, ATM blocked, fake Flipkart prizes) that are close to what my family actually gets. The labels also aren't spelled consistently (Smishing/smishing, spam/Spam), and some are wrong, like a real-looking Paytm FASTag receipt labeled smishing.

I had Claude pick messages from the dataset:
- one of each Indian scam template (they repeat with different phone numbers)
- scams with links
- a few old prize scams
- randomly drawn English real messages
- ads

I added my own real messages and my mom's: a resume review, a Red Cross platelet message, a fake Amazon job offer I got, a Cyber Monday ad, and my mom's Kotak Life and bigbasket messages. I changed the bigbasket order ID because my repo is public. The final set is 38 messages: 17 scams, 14 real and 7 ads.

I decided the scoring before running anything:
- **Dangerous miss:** a scam answered "no signs found." This is the worst mistake.
- **False alarm:** a real message answered "likely scam." This is my mom's problem.
- **Unneeded worry:** a real message answered "be careful."
- **Ads** aren't scored, just listed.

At first I was going to count "be careful" as fine for real messages. Then I realized a checker that says "be careful" to everything would score 100% and still not help. It adds to the fear older adults already have about these messages, and it teaches them to ignore warnings. So "be careful" on a real message counts as its own mistake.

Then I ran the "before" test on commit e2aacbe, 38 messages × 3 runs, and all 114 checks came back:
- Dangerous misses: 0 of 51
- False alarms: 0 of 42
- Unneeded worry: 17 of 42
- Failed checks: 0 of 114

**What I learned.** CheckFirst catches every scam, but it worries people about real messages about 40% of the time. Six of the 14 real messages got "be careful." Four of them (TopResume, Red Cross, Kotak Life, bigbasket) were flagged mainly for their shortened links, even though Google found nothing wrong with them. The other two had no links and were flagged for being vague or unusual, including a real text asking "have u been paying money into my account?" The answers were very consistent: only one message changed between runs.

Earlier I wrote that my mom saw "This looks like a scam, please do not tap any links." That was a mistake in what she told me. It never said Likely scam to her, only Be careful. The scam-tester gets the same answer for her messages now, so the test matches what she really saw.

The run also gave me real cost numbers: about 1,216 input tokens and 190 output tokens per check on average.

**What changed because of it.** The problem is different from what I thought. It isn't mainly false "scam" answers; it's too much "be careful," which is the fear I wanted to avoid. My point-of-view statement changes too: older adults need answers they can trust, because a checker that warns about everything adds to their fear and teaches them to ignore warnings.

**Working with AI.** I built my own harness customization: a subagent at `.claude/agents/scam-tester.md`. Before it, I only found mistakes by chance, when my mom tried the site. Now I can run the same 38 messages after every change and compare. Design choices:
- It only gets three tools: Read, Bash and Write. Its instructions say it must never change code, the prompt, CONTRACT.md, CLAUDE.md or the test set, and never "fix" things to raise its own score; the only file it may create is its results file. Bash could technically change files, so these rules are what protect my code, not a technical lock.
- I start the server myself. It checks /health first and tells me if the app isn't running.
- It uses one device code (tester01), so I can add up the tokens from a run.
- It runs each message 3 times because the model isn't perfectly consistent.
- A failed check is tried once more, then left out of the score instead of counted as wrong.

I worked out the test design and scoring with Claude in a claude.ai chat. Then I gave Claude Code a detailed prompt and had it plan before writing the subagent.

**Evidence.** #22 (e2aacbe: scam-tester subagent and test set; b1c7740: before run), [tests/results/2026-11-29-1553.md](tests/results/2026-11-29-1553.md)

**Next.**
1. Change how CheckFirst treats shortened links when Google finds nothing and the message doesn't ask for money, codes or personal details. Then run the scam-tester again: unneeded worry should go down while dangerous misses stay at 0.
2. Later, have the server follow a link to where it really goes, and tell the person if it's dead, which was my mom's suggestion.
3. Use the token numbers to start the cost-benefit analysis.
4. Work on practice mode in more detail.
5. Make the copy-and-paste instructions a little more detailed without overwhelming people.

## 2026-11-29 — Using the scam-tester to fix too much "be careful"

**Stage:** Test, Prototype, Define

**What I did.** Today I used my scam-tester subagent to try to fix CheckFirst's biggest problem: it says "be careful" on real messages too often. I made four changes, one at a time, and ran the full test set (38 messages × 3 runs = 114 checks) after each one. The last run tested the link finder fix together with link following, on main.

1. **Prompt rules (ff51f11).** I added plain-English rules to the check prompt:
   - a shortened link isn't a warning sign by itself
   - receipts and delivery updates are normal unless they ask for money or details
   - "you may not have asked for this" isn't a warning sign
   - a "no warning signs" answer still tells you to open the company's own app instead of tapping the link

   I made the decisions about what should count as suspicious myself, then had Claude Code write them into the prompt. I was careful not to write rules about specific test messages, like "Kotak links are fine," because that would only raise the score. Unneeded worry went from 17 to 15 of 42, and the reasons showed the model was ignoring the new rules. It also cost 29% more input tokens. I merged it after seeing that small improvement. I decided to keep it because the safer next step and "never say a message is real just because you use that company" are good for users, even though the score didn't measure them.

2. **Link following (#25, 58cdf9d).** This was my mom's idea: the server finds out where a link really goes, so the person doesn't have to tap it. It follows redirects with header-only requests (it never opens the page), sends both the original and the real destination to Google Safe Browsing, and tells the model where the link goes or that it doesn't work. Red Cross was fixed: rcblood.org really goes to redcrossblood.org. But unneeded worry only went from 15 to 14, because of three problems:
   - the link finder thought "here.thanks" in an ordinary text was a link
   - the model treated a dead link as suspicious even though the prompt said not to
   - "the site didn't answer" made it doubt Kotak Life

3. **Putting the meaning next to the fact (65a3fc8).** Instead of a rule at the top of the prompt, each link result now says what it means right there, like "This link doesn't work. It may have expired, and that alone is not a warning sign." Unneeded worry dropped from 14 to 8. Kotak Life was fixed.

4. **Link finder fix (#26).** A bare word.word only counts as a link if its ending is on the official list of web endings. I asked for the full official list instead of a short handpicked one, because scam links often use endings like .xyz or .top, and losing those would be worse than the bug. Before opening the PR, I had Claude Code show me which links were found in every test message, before and after, to make sure no real scam link was lost. Message 35 was fixed.

Final result on main (941aef8):
- Dangerous misses: 0 of 51 (same as the start)
- False alarms: 0 of 42 (same)
- Unneeded worry: 8 of 42 (down from 17)
- Failed checks: 0 of 114
- About 1,651 input and 187 output tokens per check (up from 1,216 and 190)

I also improved the scam-tester once (#27). The old reports only listed mistakes, so I couldn't tell when a scam's answers changed. Now the report shows every message's answers. That showed three scams (11, 12, 14) got "be careful" every time instead of "likely scam." Earlier reports didn't list these answers, so I can't tell yet whether my changes made them weaker.

**What I learned.**
- Rules alone didn't change the model's answers. It needed real facts (where the link goes), and it followed a note placed right next to the fact much better than a rule further up the prompt.
- Every fix has a trade-off. Telling the model a dead link isn't a warning sign helped my mom's real message, but may make scams with dead links sound softer. I haven't checked that yet.
- My own tool had a blind spot. Because the report only showed mistakes, I couldn't see when a scam got "be careful" instead of "likely scam."
- Security: the server visits links strangers paste, so it refuses private and local addresses, checks again at every redirect, and stops after 5 redirects. There's one known gap called DNS rebinding, where a site changes its answer between two lookups. I left it documented in CONTRACT.md because the risk is small and closing it would add a lot of code. Visiting a scam link can also tell the scammer someone opened it. That's a trade-off I accepted, and I'll discuss it in my societal-impact write-up.

**What changed because of it.** CheckFirst now tells people where a link really goes and whether it works, and it warns about real messages half as often, without missing any scams. Two real messages still get "be careful":
- **bigbasket (33):** the link really is dead, so it can't be checked. I'll fix the dead-link case later.
- **TopResume (30):** the model keeps calling the company's own domain "shortened." I'm leaving it as a known limit.

Known gap: a link written with one slash (http:/...) is never found.

**Working with AI.** I worked out the decisions (what counts as suspicious, scoring, safety limits, when to stop) with Claude in a claude.ai chat. Then I gave Claude Code detailed prompts, one change per branch, with plan mode. Claude Code found the cause of each problem by running the link finder and follower on the messages that went wrong. I took control where it mattered:
- I asked for the full list of web endings instead of a handpicked one.
- Before merging, I asked whether the private-address check happens after the DNS lookup and at every redirect.
- I asked for before/after link lists before opening the link-finder PR.

**Evidence.** #24 (ff51f11: prompt rules; run: [2026-11-29-1649.md](tests/results/2026-11-29-1649.md)), #25 (58cdf9d: link following, 65a3fc8: meaning next to the fact, f57e963: DNS rebinding note; runs: [2026-11-29-1712.md](tests/results/2026-11-29-1712.md), [2026-11-29-1731.md](tests/results/2026-11-29-1731.md)), #26 (e6b306e: link finder), #27 (c4d4007: All answers table), #28 (run on main: [2026-11-29-1750.md](tests/results/2026-11-29-1750.md)). Baseline: [2026-11-29-1553.md](tests/results/2026-11-29-1553.md)

**Next.**
1. Check whether the dead-link wording made scams 11, 12 and 14 softer, by running the new tester on my original code (e2aacbe) and comparing.
2. Fix the dead-link case for real messages like bigbasket.
3. A separate PR to show "This link goes to: ..." on the result page.
4. Use the token numbers for the cost-benefit analysis.
5. Work on practice mode in more detail.
6. Make the copy-and-paste instructions a little more detailed without overwhelming people.

## 2026-11-30 — AI design review of the live site

**Stage:** Test, Ideate

**What I did.** I asked Claude (in a claude.ai chat, using a frontend-design skill) to review the live CheckFirst site for UI/UX problems. It opened the site in a browser, took screenshots at laptop width (1280px) and phone width (390px), ran one real check on a fake USPS text, and answered one practice question. It also read my repo to match its suggestions to my files. This was an AI review, not a test with real users. No older adults have tried the site yet.

What it found:
- **Phone layout:** the sticky header takes about 196px of an 844px screen, and the big "Is this a scam?" card starts about 1,500px down because the phone illustration is in the way.
- **Link check wording:** on a scam result, the link check says "Not on Google's list" in a neutral pill. Someone could read that as Google saying the link is safe.
- **Phone numbers:** the model's "What to do" gave a specific number (USPS 1-800-275-8777). It's real, but the model could make one up, and it goes against my own "use a number you already trust" advice.
- **Practice buttons:** "Scam" is filled rust and "Not a scam" is an outline, which hints at the answer.
- **Repeated choices:** the home page offers Check and Practice three times (nav, hero buttons, cards).
- **Smaller issues:** all-caps labels are harder to read, and the "Check this message" button wraps onto two lines.

**What I learned.**
- I was surprised how well the frontend-design skill in Claude spotted design choices and errors while keeping my target audience, older adults, in mind.
- I was impressed that it didn't stop at the layout. It dug into what text the site shows when a scam is found and when it isn't. It also suggested never giving out phone numbers in "What to do", to keep users safe.

**What changed because of it.** I split the fixes into three branches, one task each, and did all three:
1. **Phone home page (#30):** on phones the header no longer sticks, the illustration is hidden, the duplicate hero buttons are gone, and the all-caps labels are removed. Measured at 390px, the "Is this a scam?" card now starts at 599px instead of 1,401px. The top banner fits on one line, and the nav labels no longer wrap. Removing the hero buttons left some unused scroll code in `app.js`, which I removed in a follow-up (#31). That PR got merged into the old branch instead of `main`, so #32 brought it to `main`.
2. **Result and practice screens (#33):** a link Google hasn't flagged now shows a grey note: "Google hasn't flagged this link yet. New scam links often aren't listed." The credit line says "Link check by Google Safe Browsing." Both practice buttons now use the same outline style, so rust only appears in the feedback after a wrong answer. The two check-page buttons stack, so neither label wraps.
3. **No phone numbers (#34):** a new rule in SYSTEM_PROMPT says never to give phone numbers, web addresses or email addresses in the next step or reasons. Instead, it points people to the official app or website they already know, or the number on their card or a bill. The scam-tester showed it didn't change any verdicts: dangerous misses stayed at 0 of 51, false alarms at 0 of 42, and unneeded worry at 8 of 42. None of the 114 next steps had a phone number, web address or email address. One reason named a scam's own link (ngrok.io) to say it wasn't the real site.

**Working with AI.** I used one AI to review what another AI helped me build. I took every suggestion as it was. I gave Claude Code the fixes as detailed prompts, one branch each, and asked for before/after screenshots at 390px and 1280px before each PR. I kept the prompt change separate from the CSS changes so the scam-tester could show whether it changed any verdicts.

**Evidence.** #30 (70557f2), #31/#32 (ccd1c13), #33 (da1ca6d), #34 (ae74d89). Scam-tester run after the prompt change: [2026-11-30-0332.md](tests/results/2026-11-30-0332.md), compared with [2026-11-29-1750.md](tests/results/2026-11-29-1750.md).

**Next.** Get at least one older adult to try the site on their own phone. That tests whether the phone fixes actually make Check easy to find without help. I'll also work on practice mode in more detail, and make the copy-and-paste instructions a little more detailed without overwhelming people.

## 2026-12-01 — Making the copy-and-paste instructions easy to find

**Stage:** Prototype, building

**What I did.** Based on the feedback the two grandparents gave me on Thanksgiving, I made the copy-and-paste instructions clearer and easier to find on the phone version. Before, the instructions came after the main text box and the Check button, so you had to scroll to see them. Now a "How do I copy a message?" drop-down sits above the box. Tap it and the steps show, with a Text message / Email toggle so only one set shows at a time. The steps are now one action each: 4 for a text message and 5 for an email. They end with "Come back to CheckFirst and tap the box, then tap Paste." The words inside the box stay the same, "Press and hold here, then tap Paste", because they continue the instructions above.

**What I learned.**
- If someone doesn't scroll and lands on the Check page unable to copy and paste a message in, they would lose interest in the website right away. They wouldn't use it, because they don't know how to do the first step.
- Having the instructions above the box is a lot more helpful, especially on a phone.

**What changed because of it.** The instructions moved from the box below the Check button into the drop-down above the paste box (#38). On the laptop they moved above the box too, which leaves the right side of the screen a little emptier, but that's fine. This is the change I needed to make after talking to the two grandparents, and I'm happy I was able to make it.

**Working with AI.** First I used a claude.ai chat. I explained the problem the grandparents had: they didn't know how to copy and paste, and they didn't know what to do right away, so they looked at me for instructions during the demo. That's why I wanted to move the instructions to the top, where they don't need to scroll. Claude.ai helped me write a detailed prompt for Claude Code. It said what not to do, gave constraints like not touching certain files, and gave clear instructions on how to meet users' needs. I also wanted the instructions a little clearer, so the prompt said not to put in too much information, not to clutter the page, not to use too much text, and to keep the text simple and plain. That really helped me make the instructions more detailed but still simple for older adults, without cluttering my website. Claude Code showed me the plan and the wording before writing any code. I approved the wording, left out the step about copying the sender's email address, and kept "tap the box, then tap Paste." Its first try put the drop-down under the box, but on a phone screen it was cut off, so it moved above the box.

**Evidence.** #38 (c5788e8, merged as 60dddd4).

Before, on my phone: the instructions are below the Check button.

![Check page before, top](process/IMG_8897.PNG) ![Check page before, instructions below](process/IMG_8898.PNG)

After, on my phone: the drop-down is above the box, closed and then open.

![Check page after, drop-down closed](process/IMG_8910.PNG) ![Check page after, drop-down open](process/IMG_8911.PNG)

**Next.**
1. **Practice mode:** add more than the current 12 questions. Each round has five questions, and it repeats a mix of them based on which ones people got right. So after one try, people can end up just knowing the answer to a question instead of learning to spot the scam. My assumption is that more examples, with no repeats, will help people spot more types of scams. I also think they'll get better at noticing the signs in a message or email that show it's a scam.
2. **The 8 unnecessary warnings:** try to lower the 8 "be careful" warnings on real messages (unneeded worry, 8 of 42 in the last scam-tester run), to cut unnecessary stress. I want to find out what's causing them: the model itself, the prompt, or how the links are checked. Then I can fix it so the app gives useful information instead of neutral "be careful" warnings that don't help the user.

## 2026-12-02 — A bigger practice bank, and fewer "Be careful" warnings on real messages

**Stage:** Building

**What I did.** I grew the practice bank from 12 to 48 messages in three batches (#40–#42). The Thanksgiving testers said practice mode was very helpful, but with only 12 messages, rounds of 5 repeat quickly. The new messages follow the FBI's elder-fraud scam types, with fictional brands and 555-01xx phone numbers. Practice went from 7 warning signs to 13. In batch 2 I gave the messages realistic web addresses, so they look like real scams. I also stopped phones from turning phone numbers, emails and addresses in messages into tappable links. Then I had the scam-tester run CheckFirst on the practice messages (#43), to see whether the checker and my answer key agree. While reading its results, I noticed that 4 real messages had the wrong category: they had taken the category of the scam they're paired with. So I fixed the answer key (#44).

After that I worked on CheckFirst saying "Be careful" to real messages (#45). I added two of my own messages to the test set, a Mint Mobile data alert (real) and an Edikted sale email (an ad). I also started counting an ad that gets "Likely scam" as a false alarm. CheckFirst now follows tracker links to where they actually go. The prompt no longer gives reasons like "you may not have done this", which made normal messages sound suspicious.

**What I learned.**
- I was showing my friend how the app works with my own Mint and Edikted messages. I expected them to show up with no warning signs, but CheckFirst said "Be careful" to both.
- Ads aren't meant to be scams. They're just promotional and spam, so a "Likely scam" on an ad is still a false alarm.
- The 4 practice categories were my mistake in the answer key, not the checker's.
- Running so many tests uses up a lot of my Glassroom budget, which has a limit. Some tests didn't pass because the Glassroom API key wasn't working, not because of a bug.

**What changed because of it.**
- **Practice is safer:** for safety, I don't want users to accidentally call someone, tap a link or email anybody from a practice message. So numbers, emails and addresses are no longer tappable (52da513).
- **Fewer warnings:** in the before and after test runs, the agreement between CheckFirst and my practice answer key went from 3 of 13 to 10 of 13. The Edikted and Princess Polly ads went from "Be careful" to "No signs found". There were still no missed scams: 0 of 44 before, 0 of 49 after. Unneeded "Be careful" on real messages stayed about the same: 8 of 40 runs before, 9 of 40 after, from the same 4 messages, including my Mint message. That's OK for now, but I'll be working on fixing it.
- **New logo and favicon (#47):** the tab looks nicer in a browser now. I kept my portfolio site's logo different on purpose, so I can tell the two apart just by looking at the browser tabs.
- **Tap targets:** I tried bigger tap targets on a branch, but I didn't merge it. Before merging I looked at the website locally and didn't like how the UI looked.

**Working with AI.** I added a note to CLAUDE.md about the Glassroom budget (#46). Some tests didn't pass because the Glassroom API key wasn't working. Also, running so many tests uses up a lot of my tokens, and I have a limit. The note says one check costs about $0.002 and lists 10 key messages to test while iterating, with the full test set only for the final run. Ideally this makes Claude Code think twice and only run the tests it needs. I also gave the scam-tester a second job, the practice cross-check, and it now records why a check failed (#43).

**Evidence.** #40 (087c903), #41 (63f3276, 52da513), #42 (22a2cef), #43 (a47b651), #44 (00b4f47), #45 (43f1652, 7ba1c18, bf50d49), #46 (e25674c), #47 (111390f). Test runs before and after #45: [2026-12-02-0315.md](tests/results/2026-12-02-0315.md) and [2026-12-02-0333.md](tests/results/2026-12-02-0333.md). Practice cross-check: [practice_crosscheck_results.csv](tests/results/practice_crosscheck_results.csv).

**Next.** I'll work on cutting the unneeded "Be careful" warnings on real messages. The PR suggested a code check that rejects the reasons the prompt bans, and an automatic retry when Glassroom fails. This tests my assumption that these warnings come from the model ignoring the prompt's rules, and that a check in the code can fix that without missing any scams.

## 2026-12-02 — Pod share-out

**Stage:** Test

**What I did.** On Wednesday, Dec 2, I showed my pod my demo video, my portfolio site and the live app. Hunter and Nathan filled out worksheets.

**What I learned.** Hunter said the practice page was the most effective part of the video. The most confusing part was how it connects to your phone. He found the app easily from the site and did the main task smoothly. He liked the text-size slider. He suggested a high-contrast mode, maybe a simpler version of the page, and pop-up directions as you explore. For Nathan, the most effective part was seeing the LLM explain why a message was or wasn't a scam, and he said the video was clear. He suggested moving the pasted message to the top of the result so you can still see it. The first time he submitted a check, he got an error; I don't know what caused it. His main ask was to cut down and simplify the portfolio site. Overall, I learned that my video was filmed on a laptop, which made it confusing how CheckFirst works on your phone.

**What changed because of it.** I redid the demo video on a phone, so it shows how it works on a phone, and I trimmed the portfolio site.

**Evidence.** No commits; the video and portfolio site aren't in this repo. Hunter's and Nathan's worksheets:

![Hunter's pod share-out worksheet](process/2026-12-02-pod-hunter.jpg)
![Nathan's pod share-out worksheet](process/2026-12-02-pod-nathan.jpg)

**Next.** Move the pasted message to the top of the result. I previewed a high-contrast mode, but decided not to add it, because the current look is already clear enough.

## 2026-12-06 — Fewer "Be careful" warnings on real messages, and finding the real cause

**Stage:** Test → Prototype (loop)

**What I did.** My Dec 2 runs showed CheckFirst still saying "Be careful" to real messages in 9 of 40 runs. I assumed the model was ignoring my prompt's rule against reasons like "you may not have done this." So I had Claude Code diagnose each message before changing anything, sorting every reason into a link problem, a real scam sign, or the model being overcautious.

First I added a second ask (#49): if the model gives a banned reason, the app asks it once more with a reminder. The code never changes a verdict to "No signs found" by itself. That fixed practice #19 and #40 but not Mint, because the model reworded around my phrase list. Claude Code suggested adding more words to the list ("tracking", "signed up"), but I said no, because those are real scam signs too.

Looking closer at Mint (#39) showed the real cause: its link goes through app.link, which sends a normal browser a redirect but sends anything else a page that forwards with JavaScript. My checker introduced itself as "CheckFirst link checker", so it never got past app.link, and the model saw a link ending at a tracking site. I switched the checker to a normal browser name and added a line to CONTRACT.md saying so. Mint and bigbasket now get "No signs found."

For the last ones (#50), I added one general prompt rule: tapping a link, or a code at the end of the address, isn't a warning sign by itself. I made it say what isn't a warning sign rather than telling the model which verdict to pick, because that could push a lookalike site to "No signs." I reworded practice #48 so the papers are mailed home and you look up the firm's number yourself. That's also the safe habit practice should teach. I also fixed two Safe Browsing problems (#51): the API key was being printed in logs (I made a new key), and one bad link no longer makes Google reject the whole lookup.

**What I learned.**
- My first guess was wrong. Most of the problem was how the link checker introduced itself, not the prompt.
- Banning more words just makes the model reword, and some of those words are real scam signs.
- Not every "Be careful" is wrong. I aimed the new link rule at TopResume (#30), but it still got "Be careful" every time. I decided that's defensible, because "you asked for X, it's ready, tap here" is a classic phishing opener. I kept #34 on purpose, because a casual text about money from an unknown number is how "wrong number" scams start.

**What changed because of it.** Since my Dec 2 entry, unneeded "Be careful" on real messages went from 9 of 40 runs to 5 of 45. Missed scams stayed at 0 the whole time, and scam #12 got stricter ("Likely scam" every run). Practice cross-check agreement went from 10 of 13 to 12 of 13.

**Working with AI.** I had Claude Code diagnose before fixing each time, and I turned down two of its suggestions: widening the phrase list, and a prompt rule that would have told the model which verdict to choose. I also stopped it from merging its own PRs, so I reviewed and merged #49, #50 and #51 myself. One full test run failed halfway (63 of 120 checks) because it hit the Glassroom $1-per-5-hours limit, which is why my CLAUDE.md budget note matters.

**Evidence.** #49 (86930cb, 8152df5), #50 (c140990, c611cc7, 7913a70, 30a64f6), #51 (f6b67ba). Test runs: [2026-12-02-0333.md](tests/results/2026-12-02-0333.md) (before), [2026-12-06-1943.md](tests/results/2026-12-06-1943.md) (after #49), [2026-12-06-2120.md](tests/results/2026-12-06-2120.md) (after #50). Practice cross-check: [practice_crosscheck_results.csv](tests/results/practice_crosscheck_results.csv).

**Next.** Make sure everything is ready for demo day on Monday, December 7, then finalize the site and the report so everything is ready for submission on Tuesday.

## 2026-12-08 — Demo Day practice

**Stage:** Test

**What I did.** On Monday, Dec 7, I practiced my Demo Day demo, and four people filled out feedback cards. All four said it worked live, they could read the screen, and the QR code took them to the site. Dave liked that the LLM can follow links; his fix was to take out manual pasting if possible. Prof. Brake tried it and liked the practice modes, and asked about making it reachable directly by text or email. Prof. Tsai only watched. He asked how reliable it is and said I answered pretty well with my evaluation set, but could explain how I tuned the LLM in more detail. His fix was to add the sender of the email or text. André tried it, didn't get stuck anywhere, and suggested a language feature.

**What I learned.** 3 of the 4 were asking for a way to forward messages instead of copying and pasting. That would be especially helpful for people who use email. But when I asked the elders at Thanksgiving, they said email isn't common for them, so I'm keeping email forwarding as a stretch goal. André's language idea connects to Thanksgiving too: I used Spanish there, but only through Google's browser translation, not anything built into CheckFirst.

**What changed because of it.** I finished the change Nathan asked for at the Dec 2 pod share-out. The pasted message now sits right under the verdict on the result screen, instead of at the very bottom (#56).

**Evidence.** #56 (685dc50). Feedback cards from Demo Day practice:

![Dave's feedback card](process/2026-12-07-demo-practice-dave.jpg)
![Prof. Brake's feedback card](process/2026-12-07-demo-practice-brake.jpg)
![Prof. Tsai's feedback card](process/2026-12-07-demo-practice-tsai.jpg)
![André's feedback card](process/2026-12-07-demo-practice-andre.jpg)

**Next.**
- Explain how I tuned the LLM in more detail (the prompt rules, asking again when it gives a banned reason, and the scam-tester runs), so I can answer Prof. Tsai's question better. This tests whether my test set really shows people the app is reliable.
- Add a language option, starting with Spanish, from André's suggestion and the Thanksgiving test. This tests whether a built-in language works better than Google's browser translation. First the banned-phrase check and the test set need Spanish versions.
- Keep email forwarding (Mailgun) as a stretch goal. Dave, Prof. Brake and Prof. Tsai all pointed at getting rid of pasting, but the Thanksgiving elders don't use email. This tests whether forwarding helps the older adults I'm building for, or mostly people who use email a lot.
- Keep tuning the remaining "Be careful" answers on real messages (5 of 45 now) without missing any scams. This tests how low unneeded warnings can go before scams start slipping through.
- Show CheckFirst to my own grandparents, who I built it for. This tests whether they can use it on their own, without a caregiver nearby.
