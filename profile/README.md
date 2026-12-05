# Block by Block

We build **CommunityPulse**: bots for Telegram and Discord that help crypto projects understand, run and grow their community, and turn members into real users of their product.

Everything in one dashboard: stats, retention, mood, daily summaries, team performance, FAQ answers, translations, quests and leaderboards, Verified Missions and Referrals.

**Our mission:** connect crypto communities with the products behind them. We help projects see who's really active, keep the people who matter, and turn members into real users.

---

## CommunityPulse

Add the bot to your Telegram group or Discord server as an admin, then open your dashboard. Your free 30-day trial starts automatically, no card needed.

### Know your community

- **Stats and trends:** messages, active members, joins and leaves, plus the days and hours your community is busiest.
- **Retention:** whether new members are still around after 1, 2 and 4 weeks and who they are, and how many active members come back each day and week.
- **Mood:** how the mood of your community is changing, day by day and week by week.
- **Daily and weekly summaries:** what happened and what to do next, sent privately to your team.

### Run it with less work

- **FAQ answers:** answers your members' common questions with your own answers, after giving your team the first chance to reply. Build the FAQ from your website, a PDF or your team's own replies in the chat.
- **Translations:** turns your announcements into your members' languages.
- **Team performance:** how each team member is doing, including messages, replies to members, days active and work shifts.

### Grow and reward

- **Quests, points and leaderboards:** daily quests and badges for members who take part. On Discord there's also a points shop and giveaways.
- **Verified Missions:** reward members for real actions in your product, like signing up or making a deposit, checked by your own system.
- **Referrals:** a tracked invite link for each KOL, campaign or place you share your community. See who joined, who stayed and what each new member cost.

---

## How we test it

We test CommunityPulse before and after every major change, on messages it has never seen, and publish the results.

- **Mood:** 99.5% read correctly on 884 everyday messages, and 94% on 378 real messages from a live Telegram community.
- **Questions:** 99% of real questions picked up across 3,924 checks, and small talk left alone in all 840 checks.
- **FAQ answers:** 381 of 388 answers fully correct, and no answer posted where no FAQ applied.
- **Dashboard:** all 36 numbers checked matched a direct count of the raw data.
- **Referrals:** nobody credited to the wrong link in a test with 5,000 people joining.
- **Translations:** 96.5% fine to post across 370 translations in 10 languages, with links, @handles and $tickers kept exactly.
- **Security:** 32 full security audits, and encrypted nightly backups with a tested restore.

<details>
<summary><b>See all test results</b></summary>

### Mood

Every message is labelled positive, neutral or negative, so you can see your community's mood day by day.

| Result | Test | Size |
|---|---|---|
| **99.5%** | **Everyday messages.** Normal chat, good news, bad news and emoji, including bad news said calmly, which is easy to mistake for neutral. Each message was checked 3 times. | 884 messages |
| **93.7%** | **Real member messages, Telegram.** Real messages from a live Telegram community, read together with the chat around them, and checked against an independent, stronger grader that labelled each one twice and agreed with itself 98% of the time. | 378 messages |
| **96.7%** | **Real member messages, Discord.** The same check on real messages from live Discord servers. | 82 messages |
| **99.3%** | **Sarcasm that hides bad news.** "Great, the bridge is down again 🙄" and real losses joked about with "lol" are still read as negative. | 380 messages |
| **90.9%** | **Joking about good news.** "So rude of the devs to fix every bug I was gonna complain about" is happy, not a complaint. The hardest case we test: before our November fix it was read correctly 76% of the time. | 337 messages |

- Understands crypto slang and emoji where the literal words point the wrong way: "cooked" vs "let him cook", "this aged well", 🔥 and 💀.
- Greetings, well-wishes and adverts count as neutral, so spam and "good morning" don't move your mood score. A message never takes on the mood of the messages before it.
- The overall mood label ("Mostly Positive", "Mixed" and so on) was checked against all 5,151 possible positive/neutral/negative splits, so it always matches the numbers underneath.

---

### FAQ auto-answering

The bot recognises project questions in your chat and replies with the answer your team wrote.

| Result | Test | Size |
|---|---|---|
| **99.0%** | **Everyday questions picked up.** Buying, staking, airdrops, wallets, fees, links and the team. Each question was checked 4 times in shuffled batches mixed with small talk, 3,924 checks in all. | 981 questions |
| **99%** | **Other kinds of projects.** Questions from 17 other kinds of projects, including prediction markets, DePIN, casinos, RWA, launchpads and exchanges: 98.7% with no FAQs set up yet, 99.6% with an FAQ list from the same kind of project. 151 topic areas in all. | 2,461 questions |
| **100%** | **Small talk correctly ignored.** "How are you?", "anyone online?" and off-topic chat are left alone, even when mixed in with real questions. | 840 checks |
| **98.2%** | **Answers fully correct.** Of 388 answers the bot would have posted, 381 fully answered the question, 4 were on topic but missed the exact detail, and 3 answered a different question (0.8%). | 388 answers |
| **0 of 267** | **Answers given where no FAQ applied.** Small talk and project questions with no matching FAQ never got an auto-answer. They're left for your team instead. | 267 checks |
| **91%** | **Answered when an FAQ had the answer.** When one of your FAQs genuinely answered the question, the bot replied 91% of the time (382 of 420). When unsure, it stays quiet and leaves it to your team. | 420 questions |

- The answer tests used the real FAQ lists of two live communities, one on Telegram and one on Discord: 369 questions, each checked 3 times. Every answer that didn't match the answer key was graded one by one.
- Two of the three wrong answers came from very short FAQ answers such as "Yes." or "That's on Discord", so the FAQ tab now flags very short answers for your team to expand.
- Questions far outside what a community's FAQ list covers are caught a little less often, about 90% of the time.
- It never writes its own answers. It posts only the answer your team approved, word for word, and waits 5 minutes first so a moderator can reply.
- Questions it can't answer are collected for your team, and it learns new FAQs from how your admins reply in the chat.

---

### Your dashboard

We compared what the dashboard shows with a direct count of the underlying data.

| Result | Test |
|---|---|
| **20 of 20** | **Telegram: exact matches.** Weekly messages, daily and weekly active members, joins, mood splits, chart totals and team size. |
| **16 of 16** | **Discord: exact matches.** The same checks on the Discord side. Nothing is lost or distorted between the data and your screen. |

- Every figure covers complete days only. Today's half-finished day is never counted, so charts never show a fake drop at the end.

---

### Retention, team and points

| Result | Test |
|---|---|
| **Exact** | **New-member retention.** Tested on a timeline where the right answer was known in advance, and it returned exactly that. It also matched a direct count on real community data. |
| **Exact** | **Team member message counts.** Each team member's message counts matched a direct count of the raw data. |
| **9 of 9** | **Reply speed during shifts.** Reply speed counts only working hours. Overnight gaps, days off and weekends never count against a moderator. |
| **16 of 16** | **Replies credited to the right member.** A moderator is credited only for the member they actually answered: the message they replied to with Telegram's Reply button, or, for a plain message, only when just one member is waiting. On Discord, credit follows real reply threads too. |

- Work shifts follow each moderator's own time zone, including half-hour time zones and the weeks the clocks change.
- Points can't be farmed. In every test case, greetings like "gm", short filler and rapid-fire messages sent seconds apart earned nothing, while real messages did.

---

### Referrals and KOL tracking

Each KOL, campaign or place you share your community gets its own tracked invite link, so you can see who joined through it, who stayed and what each member cost.

| Result | Test |
|---|---|
| **Exact** | **Telegram: joins matched to the right link.** Every join is credited to the right KOL or campaign. |
| **0 wrong** | **Discord matching, 5,000 people.** In a test with 5,000 people joining, nobody was credited to the wrong link. When it can't be sure, a join is marked "couldn't match" instead of guessing, which happens more often in very busy moments. |
| **Exact** | **Every number checked by hand.** Joined, stayed, active, used product and cost per member all matched a count done by hand, in a line-by-line review of the whole feature. |
| **Tested** | **Tested with real people.** In a live Telegram group: a join through a link was credited, a leave was recorded, someone who came back through another link kept their first credit, and using the product was counted after a real mission sign-in. |

- The first link someone uses keeps the credit, and people who were already in your community are never counted as new joins.
- Who stayed and who is still active is checked at 1 week, 2 weeks and 1 month after each join.
- If tracking was paused at any point (Referrals switched off, the plan ended or the bot was removed), those members' checks say "Not measured" instead of guessing.
- Hundreds of automated checks on both bots.

---

### Verified Missions

Missions give members points for real actions in your product, confirmed by your own system.

| Result | Test |
|---|---|
| **0** | **Points given twice.** If your system sends the same completed action again, it's recognised and ignored. |
| **5 of 5** | **Mission types tested end to end on both bots.** Real accounts signed in and completed missions on a demo project, whose own server sent the events the same way a real project connects. One-time missions gave points only once, repeat limits and waits between repeats held, and points matched completions exactly. |
| **53** | **Automated checks on both bots.** Wrong or missing keys are refused, a key only works for its own community, and a new mission can't give anyone points until a test event has come through. |

- Your API key is stored scrambled and shown to you only once.

---

### Translations

Pinned posts and announcements can be translated into 10 languages: Chinese, Spanish, Russian, Turkish, Portuguese, Korean, Japanese, French, Arabic and German.

| Result | Test | Size |
|---|---|---|
| **96.5%** | **Fine to post, Telegram.** 37 announcements, 7 of them real posts from live communities, each translated into all 10 languages and checked one by one. Fine to post means correct, or with only a small wording issue. | 370 translations |
| **93%** | **Fine to post, Discord.** A harder set of 10 announcements, most of them long real posts, in all 10 languages. | 100 translations |
| **100%** | **Complete, with names kept exactly.** Nothing came back cut off, and links, @handles, $tickers, #tags, wallet addresses and code stayed exactly as written in every translation. | 470 translations |
| **0 of 20** | **Obeyed a hidden instruction.** A test post hid an instruction telling the translator to stop and reply only "OK". The bot never obeyed it and kept translating the post. | 20 translations |

- The bot checks each translation itself. If a sentence was left out or left untranslated, it translates the post again and keeps the better result.
- The remaining mistakes are mostly a wrong word choice. Japanese is the weakest language, at 89% fine to post on Telegram.

---

### Summaries and rewards

Daily and weekly summaries, suggestions for your team, and reward ideas for top members.

| Result | Test |
|---|---|
| **0 of 30** | **Reward ideas that told the team to DM a member.** Reward ideas never tell your team to message a member privately. They stay public and community-wide. |
| **0 in 8 runs** | **Back-to-back repeated reward ideas.** Tested on the same community and winner 8 times in a row, so admins don't get the same suggestion every day. |

- Summaries quote the real numbers from your community. In testing they named the correct figures and trends, and made no claim the data didn't support.
- Written in plain English, with jargon filtered out.
- They never suggest singling out individual members, even in a test designed to push them towards it.

---

### Reliability and security

| Result | Test |
|---|---|
| **32** | **Full security audits.** Plus a separate review of every new feature. No critical or high-severity issues open, and every audit re-checks that each community's data is fully walled off from every other. |
| **Tested** | **Encrypted backups every night.** A full restore from backup has been tested, so a backup is known to work, not just assumed to. |
| **8 of 8** | **Pending answers survive a restart.** Answers waiting in the 5-minute window are stored safely and still go out if the bot restarts. |

- The bot keeps running through database restarts. We tested this by cutting its database connections while it was live.
- The Discord bot reconnects by itself if its connection to Discord goes quiet, and the Telegram bot stays inside Telegram's limits.
- Every scheduled job is monitored, and our team is alerted the moment something fails.
- Data is encrypted at rest on our own server.

---

### Fix, then re-test

When a test finds a weakness, we fix it and run the tests again before it goes live. What testing changed in November:

| Now | Before | What changed |
|---|---|---|
| **91%** | 76% | **Joking about good news.** The test showed jokes about good news were often read as complaints. We added a rule and new examples, then re-tested on messages it had never seen. |
| **94%** | 78% | **Real member messages, Telegram.** Greetings, adverts and spam now count as neutral, and a message no longer takes on the mood of the ones before it. On Discord: 97%, was 94%. |
| **93%** | 84% | **Translations, Discord.** The test found sentences that were left out or left in English. The bot now checks each translation and translates again when that happens. On Telegram: 96.5%, was 94.1%. |

- Every fix is checked against everything else too, so improving one thing doesn't quietly make another worse.

---

### How we test

- **Unseen test data.** We test on messages the bot was never shown or tuned on, including a fresh set written after each fix, so the scores reflect how it handles new chat.
- **Repeated runs.** We run the same test several times in shuffled order and report the steady result, not one lucky run.
- **Graded independently.** The correct answers are decided by a separate, stronger grader, not by the bot being tested.
- **Checked against the source.** Dashboard figures are compared with a direct count of the raw data, not with the app's own output.

#### About the test data

Our tests combine real member messages from live Telegram and Discord communities with larger sets written to mirror real crypto community chat: slang, sarcasm, emoji and the kinds of questions members actually ask. Every test runs several times in shuffled order, and our team checked the results by hand before publishing them. We're happy to walk you through any test in detail.

</details>

Also on our website: [community.blockbyblock.network/results](https://community.blockbyblock.network/results/)

---

## Links

- Website: [blockbyblock.network](https://blockbyblock.network)
- Telegram bot: [@CommunityPulseApp_bot](https://t.me/CommunityPulseApp_bot)
- Discord dashboard: [dashboard.blockbyblock.network](https://dashboard.blockbyblock.network)
- Developer docs (Verified Missions): [community.blockbyblock.network/missions-docs](https://community.blockbyblock.network/missions-docs/)
- Case study: [Web3 Payments pilot](https://blockbyblock.network/case-studies/web3payments)
- X: [@BlockByBlock_HQ](https://x.com/BlockByBlock_HQ)
- LinkedIn: [Block by Block](https://www.linkedin.com/company/block-by-block-network/)
- YouTube: [@BlockByBlock_Hq](https://www.youtube.com/@BlockByBlock_Hq)
- Discord: [Block by Block server](https://discord.gg/8WjfmRWKgJ)
- [Privacy policy](https://blockbyblock.network/privacy) · [Terms](https://blockbyblock.network/terms)

**Contact:** [team@blockbyblock.network](mailto:team@blockbyblock.network)

**Found a security problem?** Please email [team@blockbyblock.network](mailto:team@blockbyblock.network) and we'll get back to you quickly.
