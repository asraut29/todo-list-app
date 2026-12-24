# To-Do List App

A desktop to-do list built in Java with a Swing interface. I made it to help students like me keep track of assignments and deadlines.

## Features

- Add, view and remove tasks
- Mark tasks as complete
- See how many tasks are done and how many are left
- Save your list and load it again later
- Log the changes made to the list during a session

## Run it

You need a Java Development Kit (JDK). From the project folder, on macOS or Linux:

```bash
javac -d out -cp lib/json-20210307.jar $(find src/main -name "*.java")
java -cp out:lib/json-20210307.jar ui.Main
```

You can also open the folder in IntelliJ IDEA and run `ui.Main`.

## How it's organized

| Folder | Contents |
|---|---|
| `src/main/model` | Tasks, the to-do list and the event log |
| `src/main/persistence` | Saving and loading as JSON |
| `src/main/ui` | The Swing window and an earlier console version |
| `src/test` | 18 JUnit tests for the model and for saving and loading |

![UML class diagram](UML_Design_Diagram.jpg)

## What I'd improve

- Use the composite pattern so new features are easier to add
- Add more specific exceptions
- Break up long methods and remove repeated code

## Tools

Java, Swing, JUnit 5, org.json
