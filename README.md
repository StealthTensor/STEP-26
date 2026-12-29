# STEP-26

My Java coursework from the STEP classes at SRM, 2026: one small console bank, built up over 20 activities.

<p align="center">
  <img src="docs/img/console-bank.webp" width="760" alt="A terminal running the console bank. A transfer with a wrong PIN is refused, the same transfer with the right PIN succeeds, and the transaction history lists it.">
  <br><sub>Part of a real run of activity 20. Blue is what I typed. The accounts are made up.</sub>
</p>

## What it covers

Every activity is a complete program of its own, so you can open two folders side by side and see what changed.

| Activities | New idea |
|---|---|
| [1](activity1), [2](activity2) | One `Account` class and a program that tries it out |
| [3](activity3), [4](activity4) | Age checks, a PIN, and suspending an account |
| [5](activity5), [6](activity6) | Own exceptions instead of returning true or false |
| [7](activity7), [8](activity8) | Savings, current, fixed deposit and salary accounts, each with its own rules |
| [9](activity9), [10](activity10) | An abstract account class, transfers and monthly interest |
| [11](activity11), [12](activity12) | An interface, and a factory (one class that creates every account type) |
| [13](activity13), [14](activity14) | Minimum balance and interest looked up by how long someone has been a customer, first in code, then from `.properties` files |
| [15](activity15), [16](activity16) | Transfers with a daily limit, and a record for every transaction |
| [17](activity17), [18](activity18) | Each transaction as a command object, saved to a file, to memory or to a pretend database |
| [19](activity19), [20](activity20) | A service layer, and the menu in the picture on top of it |

## Run it

You need a JDK. I used version 21. This starts the finished bank:

```bash
git clone https://github.com/StealthTensor/STEP-26.git
cd STEP-26/activity20
mkdir -p bin && cp -r src/main/resources/config bin/
javac -encoding UTF-8 -d bin $(find src -name "*.java")
java -cp bin com.gdb.Main
```

From activity 3 on, each activity has a README or a page in `docs/` with its own commands, for Windows too.

## Limits

- This is class work. The task sheets (the PDFs and the instructions in each activity) come from the course, and some activities start from code the sheet hands out.
- The test programs print what happened, and some print PASS or FAIL. They are not JUnit tests, so you have to read the output.
- In activity 20 the menu offers a Salary account, but the factory there doesn't know that type and answers "Unknown account type".
- Accounts live in memory and are gone when you exit. Only the transaction history is kept, in `data/transactions.ser`.
- Opening and maturity dates are fixed text, not real dates.

## What is where

| Folder | What it holds |
|---|---|
| `activity1` to `activity20` | The activities in order |
| `22-8`, `5-9`, `19-9` | Earlier copies of activities 1 to 7 and 10, sorted by class date |
