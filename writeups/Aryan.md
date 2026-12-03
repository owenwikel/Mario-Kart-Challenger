# Individual Write-up: Aryan Patil

**What changed from the spec, and why?**
I owned the view. I added a second constructor, `ChallengerView(InputStream, PrintStream)`, so the view could be tested with typed input instead of swapping out `System.in` and `System.out`. I also made `readChoice()` return "6" (Quit) when input runs out, so the menu can't loop forever. As a team, the biggest change was Automatic Rejoining: losers now go to the back of the line instead of leaving.

**What does "separation of concerns" mean to me now?**
In Week 10 I thought it meant putting input/output in one class and logic in another. Now I think of it as what each class is allowed to know. `ChallengerView` never imports the model or the queue. It only gets Strings, a String[] and one int.

**Where did keeping the model and view apart pay off?**
`ChallengerModelTest` runs the whole game with no view. When Nishitha added Automatic Rejoining, only the model and its tests changed. For the win streak, the view only gained one method.

**What did the D4 feature reveal, and what would I draw differently?**
Our D3 prediction for the view matched. The surprise was that the controller's fake `TestView` had to gain `showStreak` too. If I started over, I would draw a view interface so the real view and the test view both implement it.

**Where did MVC feel like overhead?**
For a six-option menu, three layers felt like a lot, and showing the streak touched the model, controller and view. We kept the controller thin, with one model call per menu choice, and skipped an observer setup since only menu commands change the model.

**How did my approach to GenAI shift?**
In Project 1 I used GenAI very minimally, only to review code I had written by hand. In Project 2 we had Claude write first drafts of our scope, spec and most classes, and we checked at the end by running all 102 tests and reading each one. In Project 3 Claude still drafted a lot, including `ChallengerView` and its tests, but I reviewed after every step and asked questions. For example, I had it fix Preston's `testInvalidWinner` because the test was wrong, not the code, and I asked "why is leaderboard dropped?" before accepting the README. It was good at spotting mismatches across the team's code and at writing end-to-end tests. The downside was that I had to have it explain each part so I could defend it myself.
