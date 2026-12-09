# 2. Review Pull Requests

**Course:** [skills/review-pull-requests](https://github.com/skills/review-pull-requests)

The repository held a small browser game. The course opened pull request #2 on the `update-game` branch to change the game-over message.

## In plain English

**Think of it like a teacher grading an essay.** The pull request is the essay handed in. A **review comment** is a note in the margin. A **suggested change** is the teacher writing the corrected sentence right there, so the student can accept it with one click instead of retyping it. **Approve** is the teacher signing off, and **merge** is the essay going into the final binder.

## What I did

1. Reviewed the PR's changes to `index.html`.
2. Left a review comment with a **suggested change** to make the message friendlier:

   ````markdown
   ```suggestion
   <h2 hidden>Game over! Want to play again?! Just click refresh. 🧑🚀!</h2>
   ```
   Let's make it a bit more friendly. 🤓
   ````

3. Committed the suggestion straight from the review.
4. Approved the PR ("Looks good to me. I think this is more intuitive. Nice work!") and merged it.

## The change

```diff
-<h2 hidden>Game over, refresh to play again 🧑‍💻 🤖!</h2>
+<h2 hidden>Game over! Want to play again?! Just click refresh. 🧑🚀!</h2>
```

## What I learned

- Reviewing a PR's changes line by line in the Files changed tab
- Suggested changes, which the author can commit with one click
- Comment, approve and request-changes reviews, and when each fits
