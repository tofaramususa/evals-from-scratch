# Week 0: setup notes

## Checklist
- [ ] `harbor --version` works
- [ ] Ran one Terminal-Bench task with `-a oracle` (expect reward 1)
- [ ] Ran the same task with `-a nop` (expect reward 0)
- [ ] Found where the reward was written and the logs Harbor saved
- [ ] Answered the questions below in my own words

## Questions to answer (my own words)
1. What does each file in the task do, and *when* does it run (build, agent phase, verifier phase)?
2. Why are the tests copied into the container only after the agent finishes?
3. Where does the reward come from, and what would make it wrong?
4. What does the do-nothing (nop) run prove that the oracle run doesn't?
5. What could an agent do inside the container to get reward without solving the task?

## My answers
