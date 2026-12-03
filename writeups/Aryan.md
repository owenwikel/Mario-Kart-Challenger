# Individual Write-up: Aryan Patil

**What changed from the spec, and why?**
I owned the view, so most of my changes are there. The spec gave `ChallengerView` one constructor that read from the keyboard. I added a second one, `ChallengerView(InputStream, PrintStream)`, because otherwise the only way to test the view was to swap out `System.in` and `System.out`. I also made `readChoice()` return "6" (Quit) when input runs out, because the controller treats a missing choice as invalid and would show the menu forever. For the win streak, `showStreak` prints "No win streak yet." before the first race, which the spec never covered. As a team, the biggest change is Automatic Rejoining: the spec said a loser leaves and has to use Add Player again, but in the final build the model puts them at the back of the line.

**What does "separation of concerns" mean to me now?**
In Week 10 I thought it meant putting input/output in one class and logic in another. Now I think of it as what each class is allowed to know. `ChallengerView` never imports `ChallengerModel`, `LinkedQueue` or `Node`. It only gets Strings, a String[] and, after D4, one int. So the test for a good boundary is: if one class changes, how many others have to?

**Where did keeping the model and view apart pay off?**
`ChallengerModelTest` runs the whole game with no view at all. When Nishitha added Automatic Rejoining, only `ChallengerModel` and its tests changed. The queue and my view did not. The win streak was similar: the view gained one method that takes an int, and none of my other view methods changed.

**What did adding the D4 feature reveal, and what would I draw differently?**
Our D3 prediction for the view and controller matched almost exactly. The surprise was the controller's fake `TestView`: every time the view gains a method the controller calls, the fake has to gain it too. If I started over, I would draw a view interface on the system diagram so the real view and the test view both implement it, and the compiler would tell us what is missing. I would also have `recordWinner` return a small result (winner, loser, streak) instead of only the champion's name, so the controller could show who rejoined without new getters.

**Where did MVC feel like overhead?**
For a six-option text menu, three layers plus `GameNightApp` felt like a lot. The streak only needed to be displayed, but it still touched the model, the controller and the view. We handled this by keeping the controller thin (one model call per menu choice) and by skipping an observer/listener setup, since nothing changes the model except a menu command.

**How did my approach to GenAI shift?**
In Project 1 I used GenAI very minimally, only to review code I had written by hand. In Project 2 we handed Claude the first drafts of our scope and spec documents and most of our classes. Our checking mostly came at the end: we ran all 102 tests in Eclipse, read each test, matched the enum order to the numbered menus, and made design calls like matching cards by name only as a group.

In Project 3 Claude still drafted a lot: my scope and spec sections, the system diagram, `ChallengerView`, `ChallengerViewTest`, the streak display, and my README sections. What changed is that I reviewed after every step instead of at the end, and I asked questions instead of just running tests. When Claude found that Preston's `testInvalidWinner` was failing, it explained that the test was wrong, not the code, and I told it to fix that one assertion ("Did you fix Preston's test? Fix it if not"). When the README dropped the Leaderboard, I asked "why is leaderboard dropped?" and found out it was our team's earlier decision, not Claude's. In D4 it also caught that our README said the "Nobody is waiting to challenge Alex" message was done when the code still had the old one.

What went well: Claude could read the whole team's code in seconds and spot mismatches, and it wrote end-to-end tests that type a full game night into the real view, controller and model, which I would not have known how to do. What went poorly: it couldn't push, so I spent time on Git steps and pulling in the right order, and because it wrote most of my code, I had to have it explain each part so I could defend it in the oral grading. The main shift is that in Project 2 GenAI wrote and we checked, while in Project 3 I used it more like a teammate I questioned at each step.

*I drafted this write-up with Claude from our deliverables and GenAI notes, then reviewed and edited it.*
