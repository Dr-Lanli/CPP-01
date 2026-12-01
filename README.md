# C++ Module 01

Memory allocation, pointers to members, references, and `switch` statements in **C++98** (42 Common Core).  
This module covers dynamic memory allocation (`new` / `delete` and `new[]` / `delete[]`), stack vs. heap lifetimes, pointers vs. references, C++ file streams (`std::ifstream` / `std::ofstream`), pointers to member functions, and `switch` statements.

All exercises compile with `c++` using `-std=c++98 -Wall -Wextra -Werror`.

---

## Project Structure

```text
CPP-01/
├── en.subject .pdf
├── ex00/
│   ├── Makefile
│   ├── Zombie.cpp
│   ├── Zombie.hpp
│   ├── main.cpp
│   ├── newZombie.cpp
│   └── randomChump.cpp
├── ex01/
│   ├── Makefile
│   ├── Zombie.cpp
│   ├── Zombie.hpp
│   ├── main.cpp
│   └── zombieHorde.cpp
├── ex02/
│   ├── Makefile
│   └── main.cpp
├── ex03/
│   ├── HumanA.cpp
│   ├── HumanA.hpp
│   ├── HumanB.cpp
│   ├── HumanB.hpp
│   ├── Makefile
│   ├── Weapon.cpp
│   ├── Weapon.hpp
│   └── main.cpp
├── ex04/
│   ├── Makefile
│   ├── main.cpp
│   └── test.txt
├── ex05/
│   ├── Harl.cpp
│   ├── Harl.hpp
│   ├── Makefile
│   └── main.cpp
└── ex06/
    ├── Makefile
    ├── harlFilter.cpp
    ├── harlFilter.hpp
    └── main.cpp
```

---

## Exercises

### ex00: BraiiiiiiinnnzzzZ

Demonstrates heap allocation and object lifetime using a `Zombie` class with a private `_name` attribute, `announce()`, `setName()`, `getName()`, a default constructor, and a destructor that prints `<name> has been destroyed`.

- `Zombie::newZombie(std::string name)`: allocates a `Zombie` on the heap with `new`, sets its name, and returns the pointer so it can be used outside the function scope.
- `Zombie::randomChump(std::string name)`: allocates a `Zombie`, sets its name, makes it announce `<name>: BraiiiiiiinnnzzzZ...`, and deletes it.

**Build & Run:**
```bash
cd ex00
make
./Zombie
```

---

### ex01: Moar brainz!

Allocates a horde of `N` `Zombie` objects in a single array allocation (`new Zombie[N]`) via `Zombie::zombieHorde(int N, std::string name)`, sets each zombie's name, calls `announce()` on each, and returns a pointer to the first zombie.

The test suite in `main.cpp` exercises `3` zombies, `1` zombie, `0` zombies, an empty name, and special characters, deallocating each horde with `delete[]`.

**Build & Run:**
```bash
cd ex01
make
./ZombieHorde
```

---

### ex02: HI THIS IS BRAIN

Illustrates the relationship between a variable, a pointer, and a reference using:
- `std::string brain = "HI THIS IS BRAIN"`
- `std::string *stringPTR = &brain`
- `std::string &stringREF = brain`

Prints the memory addresses (`&brain`, `&stringPTR`, `&stringREF`) followed by their values (`brain`, `stringPTR`, `stringREF`).

**Build & Run:**
```bash
cd ex02
make
./Brain
```

---

### ex03: Unnecessary violence

Implements three classes to contrast holding a `Weapon` by reference versus setting a weapon after construction:
- `Weapon`: holds a private `_type` string with `getType()` and `setType()`.
- `HumanA`: takes a `name` and a `Weapon &` reference in its constructor, storing the reference so changes to the `Weapon` are reflected in `attack()`.
- `HumanB`: takes only a `name` in its constructor and assigns a weapon later via `setWeapon(Weapon weapon)` (storing `_weapon` as a `std::string`).

**Build & Run:**
```bash
cd ex03
make
./HumanViolence
```

---

### ex04: Sed is for losers

Takes three command-line arguments: `<filename>`, `s1`, and `s2`.  
Reads `<filename>` with `std::ifstream` and writes the modified content to `<filename>_copy` with `std::ofstream`, replacing every occurrence of `s1` with `s2` using `std::string::find` and `std::string::substr` (without `std::string::replace` or C file functions).

**Build & Run:**
```bash
cd ex04
make
./Sed <filename> <s1> <s2>
```

---

### ex05: Harl 2.0

Implements the `Harl` class with four private member functions (`debug()`, `info()`, `warning()`, `error()`) and a public `complain(std::string level)` method.

Uses an array of pointers to member functions (`void (Harl::*ptr[])(void)`) mapped to `"DEBUG"`, `"INFO"`, `"WARNING"`, and `"ERROR"` rather than `if` / `else if` / `else` chains.

**Build & Run:**
```bash
cd ex05
make
./Harl
```

---

### ex06: Harl filter

Takes a single command-line argument specifying a log level (`DEBUG`, `INFO`, `WARNING`, or `ERROR`, matched case-insensitively) and uses a `switch` statement on `enum levels` to display all messages from that level and above. Unrecognized inputs print `[ Probably complaining about insignificant problems ]`.

**Build & Run:**
```bash
cd ex06
make
./harlFilter "WARNING"
./harlFilter "I am not sure how tired I am today..."
```

---

## Makefile Targets

All exercises (`ex00`–`ex06`) provide standard Makefile rules:
- `make` / `make all`: builds the executable
- `make clean`: removes object files
- `make fclean`: removes object files and the executable
- `make re`: rebuilds from scratch

## Author
Lilian Monsat

[LinkedIn](https://www.linkedin.com/in/lilian-monsat)

## 42 School

This project was developed as part of the school's curriculum (https://42luxembourg.lu/).