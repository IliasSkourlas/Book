# Book

A terminal app for sharing physical books with friends, and for knowing where each book is.

![The welcome screen of the Book terminal app](docs/welcome.png)

You add your books and choose the friends who may carry each one. A book then travels from hand to hand inside that circle, without having to come home first.

**Status:** finished in 2019 and no longer developed. The idea continued as a web app in [BookOne](https://github.com/IliasSkourlas/BookOne).

## How a book travels

1. **Offer.** The person holding the book offers it. While the owner has it, they can add friends to its pool of carriers.
2. **Accept.** Someone in the pool accepts, and becomes the new carrier.
3. **Pass it on.** The new carrier can offer it to the next person.
4. **Home.** When the owner takes the book back, they can thank the last carrier with a "Clap".

## What you can do

Everything works with single keys. Press `i` to see the menu.

| Key | Action | Key | Action |
|---|---|---|---|
| `m` | My books | `s` | Give a book |
| `h` | Books in my hand | `a` | Accept a book |
| `c` | Who carries my books | `e` | Enter a new book |
| `o` | How often books have moved | `w` | Write a short review |
| `p` | A book's pool of carriers | `d` | Delete your book |
| `r` | Read reviews | `z` `+` `-` | Update, add or delete a user |
| `f` | Find a book | `l` | Go back to login |
| `u` | User info | `Esc` | Quit |

There are four roles: view only, view and edit, view, edit and delete, and administrator. Only the administrator can manage users.

## Built with

C# on .NET Framework 4.6.1, SQL Server with stored procedures, and [Dapper](https://github.com/DapperLib/Dapper).

## Run it

You need Windows, Visual Studio with the .NET Framework 4.6.1 targeting pack, and SQL Server (the free Express edition is enough).

1. In SQL Server, create a login named `User1` with a password of your own.
2. Open `script.sql`. Change the two file paths near the top so they match your SQL Server folder, then run the script. It creates the `BookOne` database with sample data.
3. In `BookOne/BookOne/App.config`, change the server name and password in the `conBook` setting to yours.
4. Open `BookOne/BookOne.sln` in Visual Studio, restore the NuGet packages and start it.
5. Make the window at least 112 columns by 32 rows, and log in with one of the sample users from the `LogIn` table.

## Known limits

- Adding a user with `+` reports success but saves nothing.
- Passwords are stored as plain text, so use it for learning and not with real accounts.

## Author

[Ilias Skourlas](https://github.com/IliasSkourlas)
