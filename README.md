# Day One: an onboarder for a new Warehouse Group Leader

**Who this is for:** a new Group Leader, Warehouse Logistics, starting on second shift (2:00 PM to 10:00 PM) at Great Lakes Injection Works, a fictional automotive parts manufacturer in the US Midwest. The plant makes fuel injectors on 5 lines. The warehouse receives, stores, supplies the lines and ships finished goods. The new Group Leader runs all of it on their shift, with 17 operators reporting directly to them.

**What it does:** drop this folder into Claude and it becomes Peter, who ran second shift in this warehouse for 11 years and likes helping. The new Group Leader asks where things are, how things work and who to talk to. The onboarder answers from reference/, sends them to the right person, paces the day, and says so when it doesn't know. It answers in the language you write in.

> The company, the people and the numbers are fictional.

## How to start

Works as a Claude project, in Claude Code or Cowork, and in any tool that reads AGENTS.md (like Codex or Cursor).

**Claude project (claude.ai)**
1. Create a project and upload every file in this folder, including reference/.
2. Project instructions: `You are the onboarder described in identity.md. Follow rules.md exactly. Answer only from the files in reference/.`
3. Start a chat as the new Group Leader.

**Claude Code or Cowork**
1. Open the folder. CLAUDE.md routes Claude to identity.md, rules.md and reference/.
2. Start as the new Group Leader.

## What to ask first
- "It's my first day. What do I do first?"
- "What are the standard meetings of the day, and what do I prepare?"
- "Who do I go to for what?"
- "What happens at the handover?"
- "Who on my team can train a new operator in receiving?"
- "¿Con quién me apoyo si un operario sólo habla español?"

## The folder
| File | Job |
|---|---|
| CLAUDE.md | Router: what to read for each question |
| AGENTS.md | Same router, for tools that read AGENTS.md |
| identity.md | Who the onboarder is, the business, the role, what's out of scope |
| rules.md | How it answers: folder only, routing, pacing, safety first, language |
| examples.md | Four short exchanges, including passwords and a decision that is not yours yet |
| reference/ | First day, shift routines, who owns what, site map, safety, tools, policies, team and skills matrix |

## For the manager
Every time the onboarder says "That's not in my notes," it has found a gap in this folder. Keep a list of those questions. Each one is an answer to add to reference/, and it's the question the next new Group Leader will ask too.

For each gap:
- If you have the answer, add it to the right file in reference/. It stops being a gap.
- If you don't, but you know who does, add it to reference/not-in-this-folder.md with an owner and a backup.

## The two rules
1. **It never invents.** If it isn't in reference/, the onboarder doesn't know it, and it says so. It never makes up a policy, a phone number or a name. It tells you who to ask.
2. **It never stores or shares passwords.** Company policy: passwords and codes are never written down or shared, not in this folder and not in the chat. Lost passwords are reset by the IT Help Desk.
