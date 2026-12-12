# library_manager

A text-based library management system in Java, built with [Felipe Santana](https://github.com/felipesantana123123) for the Object-Oriented Programming course at Instituto Superior Técnico (2025/26). The menus are in Portuguese and run on the course's `po-uilib` text interface library, which is included as `po-uilib.jar`.

## Features

- **Users:** register users, show one user or all of them, view a user's notifications and pay fines. Each user is classified as normal, compliant (*cumpridor*) or defaulting (*faltoso*) according to their recent returns, and the classification sets their borrowing limit and loan periods.
- **Works:** books and DVDs, loaded from an import file. Show one work, all works or all works by a creator, change a work's number of copies, and search works by a term.
- **Borrowing rules:** a request is refused if the user already has the work, is suspended, has reached their limit (1, 3 or 5 works depending on classification), if no copies are available, if the work is a reference work, or if it costs more than €25 and the user is not compliant.
- **Loans and fines:** the loan period depends on how many copies the work has and on the user's classification. Late returns cost €5 per day, and users with overdue works or unpaid fines are suspended until they settle.
- **Notifications:** a user who can't borrow a work because no copies are available can ask to be notified when one is returned.
- **Time and persistence:** an internal date can be advanced to simulate the passing of days. The whole library can be saved and reopened, or started from an import file.

## Design

- **Core and interface are separate:** `bci/core` holds the domain model (`Library`, `User`, `Creation`, `Request`, ...). `bci/app` holds the menu commands, which only call `LibraryManager`.
- **Each borrowing rule is its own class** in `bci/core/Rules/`, extending `Rule`. A request runs through the rules in order and is refused with the first one that fails, so rules can be added or changed without touching the request code.
- **Notifications use the Observer pattern:** works are subjects (`Subject`) and users subscribe to them as observers (`Observer`).
- **Saving uses Java serialization** of the whole library state.

## Menus

| Menu | Options |
|---|---|
| Main | Open file, save file, show date, advance date, open the users, works or requests menu |
| Users | Register user, show user, show user notifications, list users, pay fine |
| Works | Show work, show all works, show works by creator, change a work's copies, search |
| Requests | Request work, return work |

## Build and run

From the repository root (the folder with `bci/` and `po-uilib.jar`), in a Unix-like shell (Linux, macOS, Git Bash or WSL):

```bash
# Compile
javac -cp po-uilib.jar:. $(find bci -name "*.java")

# Run
java -cp po-uilib.jar:. bci.app.App

# Run, starting from an import file
java -Dimport=ex.im -cp po-uilib.jar:. bci.app.App
```

## License

[MIT](LICENSE)
