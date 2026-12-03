# Round 1 Decision
Here is your Round 1 feedback from the bootcamp teachers, line by line from the rubric. 

**1	Research, use cases, opportunities & risks** 
- What is good: You clearly explain what an insurance assistant must never do (coverage, claims, liability decisions). Four use cases with a clear AI role, and a solid risks table with mitigations.
- What can be improved: The research cites no outside sources about the insurance sector; all numbers come from the synthetic sample. use_cases.md does not say why the use cases fit a medium-sized company.

**2	Dashboard (communication layer)**
- What is good: Clear KPI row and a real story: when reviews arrive, what they are about, which customers get unhappier. The documentation is honest that the data is synthetic.
- What can be improved: Some labels are in German ("Wochentag", "Montag", "(Alle)") and the "Enquiry Types" chart shows confusing labels ("0,0% 217"). The "54% auto-resolvable" tile suggests automatic replies, while your workflow keeps publication manual, so the two should tell the same story. Remove the leftover "[cite: 1, 2]" in the documentation.

**3	POC + LangSmith monitoring**
- What is good: A very well designed workflow - personal data is masked first, answers come only from approved sources, and negative or sensitive cases wait for staff approval. Your chat page shows it working live: a bad review is passed to a colleague, and a question is answered from the FAQ. The 13 LangSmith traces from n8n cover enquiries, reviews and the weekly report. Your limits section is very honest.
- What can be improved: There is no small test set yet, and tokens and cost per run don't show in your traces. The invalid-input message starts with == and has a typo ("enteryour"). Your chat page contains the live n8n webhook address in a public repo, so anyone could use it and your OpenAI credits.

**4	Cost / timeline + documentation**
- What is good: Now with money: a clear labour range (€2,500–€3,600) and tool prices with links to the official pricing pages (€26.80/month plus usage).
- What can be improved: The €400 day rate has no source. The timeline covers building the prototype, not bringing it to the company. The README still links the old .md FAQ and policy files, which are now PDFs.

**5	Submission + decision write-up**
- What is good: README, requirements.txt and .env.example with placeholders only.
- What can be improved: Write feedback/round1_decision.md (it has only the title now): what you keep for Round 2, what you change, and why. Changing the use case is allowed and does not cost points.
	
In short: A careful, safety-first design with a clear human check, and now it runs live, with a chat page, traces and real costs. Thank you for adding all of this so quickly.

**Some ideas from looking at your project (your choice)**

- Your reviews and your company sell different things. The Kaggle reviews talk about car, home and renters insurance, but your FAQ file shows Blue Insurance sells travel, car-hire excess, pet and gadget insurance. Synthetic reviews written about those products (you could even generate them from your FAQ) would make use case 1 and use case 2 describe the same company.
- Your FAQ IDs are a ready-made test set. Every FAQ has an ID like FAQ-GEN-02. Ten test questions where you know which FAQ should answer them would show whether the assistant finds the right source, and the ID makes it easy to check.
- For a travel insurer, the "after hours" point gets stronger. Travellers have problems abroad, in other time zones, at night. That makes your 24/7 argument more convincing than generic synthetic timestamps can.
- "Auto-resolvable" could become "one-click approve". If positive reviews get a ready draft that staff approve with one click, you keep the time saving and your "never publish automatically" rule. The dashboard and the workflow would then tell one story.
- Your traces could tell you what the knowledge base is missing. Several traced answers start with "I'm sorry, but I couldn't find?". Each of those is a question your FAQ doesn't cover yet. Counting them per topic in the weekly report would show which FAQ to write next.
