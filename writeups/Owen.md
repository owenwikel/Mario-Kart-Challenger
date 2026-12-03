# Owen Wikel – Individual Writeup

**What changed from our spec, and why.** I owned ChallengerModel and its tests, so most of my changes were in the rules. Our spec said recordWinner should throw when no race was active, but the method table left it out, so I followed the stricter version. I added name rules to addPlayer (20 characters max, at least one letter) because our scope promised bad input would be handled, and the spec never said how. I also made recordWinner ignore extra spaces and capital letters, then later fixed it so the champion keeps the spelling from the line instead of whatever was typed. Those came from testing: typing "alex" made the champion show up as "alex".

**Separation of concerns, now vs. Week 10.** In Week 10 I thought it meant putting code in different files. Now I think of it as each class owning one job and not knowing more than it needs to. ChallengerModel has no Scanner or System.out. It only answers questions and throws errors, and the controller decides how to show them.

**Where keeping the model and view apart paid off.** The win streak was the clearest example. On my side it was one field, one getter and a few lines in recordWinner. LinkedQueue and Node did not change at all, and I could test the whole feature in ChallengerModelTest without ever opening the menu.

**What adding the D4 feature revealed.** Order matters inside recordWinner. The streak update has to come after every check that can throw, so bad input never changes it, and before the champion is replaced, or there is no old champion to compare with. The spelling fix also showed that two tests in other files had been checking the bug, not the right behavior. If I started over, I would draw one clear place in the model where names get cleaned up, instead of handling them in a few spots.

**Where MVC felt like overhead.** A small change like the streak still touched all three layers, and the controller's fake TestView had to gain every new view method. We handled it by splitting the work by layer, so each person changed only their class and its tests.

**How my GenAI use changed across the three projects.** In Project 1 I barely used it and wrote everything myself. In Project 2 I used it to review code I had already written. In Project 3 I wrote ChallengerModel myself with GenAI only pointing out bugs. It worked well for checking that my tests covered every branch and for spotting problems like the champion spelling bug. It worked poorly when it guessed about parts of our code it had not seen, so I always checked its answers against our actual code.
