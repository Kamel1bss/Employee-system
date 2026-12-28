# Employee records in C++

My first C++ course application splits a console menu into functions for adding, listing, updating and deleting employees.

From the repository root, build [main.cpp](FirstConsoleProgram/main.cpp) with g++ and run it.

```bash
g++ -std=c++17 FirstConsoleProgram/main.cpp -o employees
./employees
```

Try this session, pressing Enter after each value.

| Menu choice | Next inputs | Effect |
| --- | --- | --- |
| 1 | `Mina`, `25`, `4000`, `F` | Add Mina |
| 1 | `Ari`, `30`, `5000`, `M` | Add Ari |
| 4 | `Mina`, `4500` | Update by name |
| 2 | — | List both employees with Mina at 4500 |
| 3 | `30`, `35` | Delete by age, including both endpoints |
| 2, then 5 | — | See only Mina, then exit |

Adding accepts spaces in names, but salary lookup reads one word. Deletion sets age to zero so the listing skips that row. It never reuses the slot. Keep runs small. The four in-memory arrays have 50 slots, and the update and delete loops inspect one extra slot. Exiting clears the session.
