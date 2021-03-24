# Meeting 1: [Thursday, January 21 @5-6pm]
**Draft of task seperation (not set in stone):** 
<br>

| Task | Assignee|
|----------------------------------------|---------|
|Risk Assessment & Risk Management Plan|Kelvin|
|Domain model|Shah|
|Design of UI| Pira|
|Scrum master|Daniel|

- Possibility of separating the group into teams of 3? To be further discussed.
- Comment: Release plan for sprint 2 can be done at the end (aka not a priority).

**Choice of project management tool:**
- Github project.

**To do for next meeting**
- Research technologies/frameworks so we can discuss next meeting and decide on which technologies/frameworks to use.
- Brainstorm user stories in [user stories draft google doc](https://docs.google.com/document/d/1thhdczjUavIwQr_T9JpC6xEIC3bSgFELmIODwx9u8QQ/edit?usp=sharing).
- Separate tasks (think about the ones you prefer to work on).

# Meeting 2: [Monday, January 25 @11:30am-1:30pm]
- Overviewed and agreed on the user stories.
- Decided on framework: Laravel.
  - Daniel will send documentations to help us get started.
- Divided the deliverable issues amongst ourselves. Assign yourself to more if you want.

**To do for next meeting:**
- Have half of our documents done.

# Meeting 3: [Thursday, January 28 @5-6pm with TA]
**User stories:**
- Only user level, no system level.
- It doesn't matter who the "as a [blank]" is. What matters is what's after (ie. I want to [blank], so that [blank]).
- We need an audit trail, so we should be more "aggressive" with the login.

**Mocking UI:**
- Means you can just draw it;
- Have some plan of how it will look like.

**Running prototype:**
- We choose what we want to implement.
- We can just have 1 model, 1 view, 1 controller and we will have points for UI prototypes and running prototype.
- We can just do UI too and no real running functionality.

**Docker:**
- Purpose is just to allow TA to be able to run the software if he wants to.

**Acceptance tests:**
- We have to make our excel file.
- It's probably just a simple checklist.
- No template.
- TA will take a note. Will get to us?

# Meeting 4: [Monday, February 1st @11:30am-1:30pm]

| Task | Assignee|
|----------------------------------------|---------|
|Make release plan excel template|Celia|
|Look into acceptance tests|Celia and Kelvin|
|Look into version control for github| Michael|
|Fill in the release plan template|Pasha|
|Look into Docker|Pira|
|Finish UI|Pira|
|Look into PHP unit|Daniel|
|Relook the risk assessment doc|Armando|
|Finish the SAD doc|Shah and Julien|
|Help finish the SAD diagram|Pasha|

# Demo 1: [Thursday, February 4 @5-6pm]

**What we need to add:**
1. Someone who keeps track of material shortage (not production team, because they only know about shortage as they produce bikes)
2. Someone needs to buy ("customer" type)
3. In order for the accountant to get payment information, they should get it from someone like sales person or another role

**Note:**
TA does not care about aesthetic, cares more about performances

# Meeting 5: [Monday, February 8 @11:30am-1:30pm]
**What we did:**
- Reviewed the types of roles.
- Divided the user stories into tasks.

**To do (Celia):**
- Create the user story issues on GitHub.
- Update the release plan user story numbering.

Note: Will need to update the SAD diagram to reflect the types of users.

# Meeting 6: [Monday, February 8 @11:30am-12pm]
- Shah presented his production UI (issue 40).
- Pira presented his log system.

# Meeting 7: [Thursday, February 18 @7-8pm with TA]
**Discussion about Sprint 1 grading:**
- User story backlog (-1pt):
  - We should have covered all departments. 
  - Did not take off points for the look.

- SAD (-1pt):
  - We lost points because our SAD and release plan were not consistent with each other. "The component diagram does not reflect the features in your release plan."

- Prototype (-2pt):
  - We did not lose 2 points, in the GitHub grading, he deducted marks in the wrong row. He wanted to deduct marks for testing plan.

- Testing plan:
  - No conclusion.

- Sprint 1 grade: 16/20

**For Sprint 2:**
- We should fill in the gaps from Sprint 1 (take what he told us in slack and complete them) and do the equivalent amount of work for Sprint 2.
- He's grading more on consistency throughout all our documents. And not on the number of features.
- Pay attention to code quality!
- If we did not update some documents, we should include it in our submission but specify we did not update anything.
- Testing report:
  - List the test and what they do + Code coverage.
  - Checkout testing plan template in Sprint 1 folder. There are a lot of details in there but not all of them are necessary, but the “big bulks” should be included. (We can choose what to include from the details). The big bulks are the SECTIONS, the bullet points in them are the details.

# Meeting 8: [Tuesday, February 23 @7-8pm]
| Task | Assignee|
|----------------------------------------|---------|
|Create a template for bug fixing report|Celia|
|Populate the bug fixing report|Everyone|
|Release plan|Celia|
|UI modeling of Sprint #3| Pasha|
|Update SAD|Shah and Julien|
|Update USB|Daniel and Armando|
|Update risk management plan|Michael, Armando and Kelvin|
|Update testing plan|Daniel and Armando|
|Update acceptance test|Daniel and Armando|
|Unit test|Those who did their own code, should do the unit test for it|

# Demo 2: [Thursday, February 25 @6:30-7:15pm]
**Critics:**
- Bug report:
  - Have more columns (eg. issue #, who found the bug, who fixed the bug, severity of bug, date discovered).

- UI:
  - Should be more reflective of how the UI will look like.
  - TA says that he wants to have a better idea of what the running software would look like and says that he can't do that with the prototypes.
  - Eg. If a view has 3 tables, show 3 tables in the prototype.

- Risk management plan report:
  - Mitigation plan: Best to have an extra procedure (but we wouldn't lose points for that). We can keep doing what we did.

- Testing report:
  - For next sprint we should have code coverage and what tool we used for it (add this into the testing report excel).

- Our code:
  - Our code should have more comments.

- Demoing:
  - We should be more organized (ie. we should know who's presenting which part).

# Meeting 9: [Wednesday, March 3 @11:30am-1pm]
**Changes to the inventory page:**
- The inventory person can no longer edit or add materials/parts. This will be done by the product manager. 
  - Update the USB to reflect changes.
  - Will need to remove the "edit" and "add parts/materials" button from the inventory page and move it to the product manager page.

**Tasks:**
- View the release the plan for individual task division.
- Update the bug report template (Celia).

# Meeting 10: [Friday, March 12 @2:40pm-4pm]
| Task | Assignee|
|----------------------------------------|---------|
|Look into static analysis tool for code quality|Pasha Pishdad|
|Look into code coverage|Julien Xu|
|Make the relationship tables|Daniel Gauvin|

**Goal:** Have the coding finished by Monday, March 15

# Meeting 11: [Monday, March 15 @11:30am-12:30pm]
**Code coverage:**
- Julien used xdebug.
- Was able to generate a report but it all came out as 0%.

**Static analysis tool:**
- Pasha used/looked into php code snifer and php mess detector.
- Wasn't able to get it work properly.
- Pira will help him look into it. Possibly Larastan.

**Coding updates:**
- Michael, Shah, Kelvin are done with most of their coding part.
- Michael is missing some tests.
- Kelvin is missing some user authentication to add.
- The rest are not quite done.

**Task distribution:**
| Task | Assignee|
|----------------------------------------|---------|
|Risk management plan|Armando Mancino|
|Basic testing plan|Armando Mancino|
|Acceptance tests document|Armando Mancino|
|Look into making a test for changing machine status|Armando Mancino|
|UI prototypes|Michael|
|Add more details in our README|Kelvin|
|SAD|Shah|

# Demo 3: [Thursday, March 18 @6:30-7:05pm]
**Help tool tip:**
- The TA said it isn't a minimum requirement.
- Michael pointed out its min req 11 (The system should follow “good” UI principles, like help, tooltips, etc.), but the TA said "help, tooltips" are just examples and are not mandatory.

**Conventions:**
- He asked about our conventions.
- Pira showed that we usually name our files and variables using snake case (_) eg. create_sales_table.
- TA asked we should document our coding conventions somewhere (eg. In README).

**Do we need to deploy our system on the cloud**:
- Yes.

# Meeting 12: [Wednesday, March 24 @2:45-4pm]
**Clarification about user types:**
- The product manager will check at Sales. If they see a new Sale for a bicycle, he will plan the production of that bicycle for the manufacturer worker to build.
- Removed vendor.

**User stories:**
- Removed some user stories under "REQUIREMENTS NOT CLASSIFIABLE BY IN MINIMAL REQUIREMENTS (ABOVE)".

**Email system:**
- Check if we can use real emails (easier) or we need to use fake emails (harder).

**Task division:**
- Check release plan.
