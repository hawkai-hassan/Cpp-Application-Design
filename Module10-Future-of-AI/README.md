# Future of the Application

This is a document that looks five years ahead for my Student Record Manager (a C++ CLI app which loads student records from a CSV file and allows you to view, add, sort, and search them). It identifies three tasks that AI could automate (boilerplate code, test generation and documentation) and two that should remain with the human developer (verification of correctness and setting the validation rules). The pattern that emerges is that AI is good at things where there is a rule, and people are required at the point where the rule has to be decided.

## Tasks AI Could Automate

* **Boilerplate code**: My Student class had six accessors (getId, getScore, getGrade, setId, setScore, setGrade) and each was a single line. That was the exercise that taught me encapsulation in module 6. Writing the same six for a Course class would teach me absolutely nothing as the field names completely define the pattern. In five years, I'd hand that work to an AI assistant and have the output in seconds. That's time saved for the bits that actually require thought.

* **Test generation**: I currently do this by just running the menu and typing the inputs myself. An AI assistant could easily read my validation functions and generate a whole raft of edge cases. Examples include an empty ID, a score of 100.1, a date like 2026-02-31, and a CSV row with a missing field. It's all very repetitive, very rule based and AI is very good at coming up with cases that you wouldn't necessarily think of. I'd still go and run the tests and read the failures myself.

* **Documentation**: My README file describes the code and it's very much liable to go out of date. It currently refers to main.cpp when in fact my file is mini_project.cpp. The AI could easily regenerate the README, the comments and the user guide from the code after each change. Documentation is really about summarising work that's already been done, so the AI is well suited to that task. A person still has to verify the summary is accurate.

## Tasks That Should Stay With Human Developers

* **Verifying correctness**: My binarySearch() returns the wrong answer on unsorted data and gives no error at all. If you add a student and then do a search before you've sorted the data it can easily return "Not Found" for a record that is in fact there. There is nothing in the code to catch that. The only person who would ever think to check for that is someone who knows that the sorted data requirement exists. An AI can produce code that looks correct but is subtly broken. A human has to understand the constraints of the algorithm and has to check that the code respects those constraints. This is also why my README has a warning that you must sort first.

* **Validation rules**: My code requires scores between 0 and 100 and will only accept uppercase grades A-F. It won't tell you why those are the rules, because the rules are from how an institution does its grading. So some institutions will have scores above 100 (extra credit), some will have plus and minus grades, some will accept lower case input. My grade cutoffs in calculateLetterGrade() are 90, 80, 70 and 60 but a school could well have different cutoffs. AI can enforce a rule once you've given it a rule. A person who understands the institution has to work out what the rule is.


In all three AI tasks the rule is already known, and it's just a matter of applying it, which is why AI can do it so quickly. In the two human tasks someone has to decide what the rule is, or what constraint to check against, and that comes from an understanding of the institution and the algorithm, not from the code.




