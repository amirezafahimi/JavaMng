# JavaMng

A small command-line program in Java for keeping a list of employees. It was written to practise classes and inheritance.

## What it does

The menu has three actions:

1. **Add a person**: an accountant, a mobile programmer or a web programmer
2. **See one person's info**: search by id
3. **See all info**: print the saved file `ATM6.txt`

## Code

| File in `src/` | Content |
|---|---|
| `Person.java` | Base class: type, name, id, work experience |
| `Accountants.java` | Adds the degree |
| `MobileProgrammer.java` | Adds the last job and programming language |
| `WebProgrammer.java` | Adds the last job and number of projects |
| `ManagementSystem.java` | The menu, saving and reading |

## Run

Needs a JDK.

```bash
javac -d out src/*.java
java -cp out ManagementSystem
```

## Known limits

- The program saves to a fixed Windows path (`C:\Users\amirreza\IdeaProjects\Project1\ATM6.txt`) but reads `ATM6.txt` from the current folder. To use it on another computer, change the path in `save()` and `main()` in `ManagementSystem.java` to `ATM6.txt`.
- Search by id only finds people added since the program started.
- The menu has no exit option. Stop it with Ctrl+C.
