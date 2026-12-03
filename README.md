# Electronic Voting System

A small command-line voting app written in Java, built as an OOP project.

Voters sign up, log in with a PIN, and cast one anonymous ballot each. Before a vote counts, the app checks that voting is open, the voter is 18 or older, and they haven't voted yet.

## Run it

You need the Java JDK 11 or newer. No libraries or build tools.

```bash
git clone https://github.com/dtran2108/electric-voting-system.git
cd electric-voting-system
javac *.java
java Main
```

The election starts open with three sample candidates. Type `register` to sign up, then `vote`.

## Commands

| Command | What it does |
| --- | --- |
| `register` | Sign up with a name, birthday (YYYY-MM-DD) and PIN (digits only, at least 4) |
| `vote` | Log in with your voter ID and PIN, then pick a candidate number, or `a` to abstain |
| `candidates` | List the candidates |
| `tally` | Show the current count |
| `voters` | List registered voters and their IDs (a demo helper) |
| `close` / `reopen` | Stop or restart voting |
| `reset` | Throw out all ballots so everyone can vote again (voters stay registered) |
| `help` | Show the command list |
| `quit` / `exit` | Leave the app |

## Example

```text
> register
Name: An Nguyen
Birthday (YYYY-MM-DD): 2000-05-14
Choose a PIN (digits only, min 4): 1234
Confirm PIN: 1234
Registered. Your voter ID is:
  65110327810311712110111020000514
Keep it somewhere safe — you'll need it to log in.

> vote
Voter ID: 65110327810311712110111020000514
PIN: 1234
Login successful.
Candidates:
  1. Alice Smith (Green)
  2. Bob Jones (Blue)
  3. Eve Carter (Red)
Pick a candidate number, or 'a' to abstain: 2
Vote recorded for candidate 2.

> tally
Tally:
  1. Alice Smith    (Green)  0 vote(s)  (0.0% of valid)
  2. Bob Jones      (Blue)  1 vote(s)  (100.0% of valid)
  3. Eve Carter     (Red)  0 vote(s)  (0.0% of valid)
  Abstain: 0
  Total: 1 cast (1 valid, 0 abstain)
```

Your voter ID is built from the character codes of your name plus your birthday, so it's long. If you lose it, `voters` shows it again.

## How the code is laid out

| File | Job |
| --- | --- |
| `Main.java` | Sets up the election, connects all the objects, and runs the command loop |
| `VotingMachine.java` | Runs the voting flow: login, eligibility checks, casting ballots, counting |
| `Election.java` | Holds the candidate list (5 max) and whether voting is open |
| `Candidate.java` | A candidate's number, name and party |
| `Voter.java` | A voter's name, birthday, ID, age check and "has voted" flag |
| `VoterRegistry.java` | The list of registered voters |
| `AuthInterface.java` | The login contract that `VotingMachine` relies on |
| `PinAuthenticator.java` | PIN login, the only `AuthInterface` implementation so far |
| `Ballot.java` | One ballot: a candidate or an abstain, plus a timestamp |
| `BallotBox.java` | Holds the submitted ballots |
| `TallyResult.java` | The results: votes per candidate, abstains, totals |

A few choices worth knowing about:

- **Login is swappable.** `VotingMachine` only knows `AuthInterface`, so PINs could be replaced with cards or fingerprints without touching the voting code.
- **Ballots are anonymous.** A ballot stores the choice and a timestamp, not who cast it.
- **No half-cast votes.** A voter is marked as "voted" only after their ballot is in the box. If that step fails, they can try again.

## Changing the setup

Candidates are hard-coded in the `Main` constructor. Edit the `addCandidate(...)` lines there, keeping them before `election.open()`. An election can have up to 5 candidates.

The voting age is the `VOTING_AGE` constant at the top of `Main.java`.

## Limitations

It's a demo, not something to run a real election on:

- Everything lives in memory. Quitting wipes all voters and ballots.
- PINs are stored as plain text.
- There's no admin login. Anyone at the prompt can close voting, reset ballots, or list voter IDs.
- Two people with the same name and birthday get the same ID, so the second one can't register.
