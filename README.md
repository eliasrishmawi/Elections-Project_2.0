# Greek Election Simulator 2.0

This project was developed for the **CS240: Data Structures** course (Winter Semester 2024–2025).  
It simulates Greek parliamentary elections by processing a sequence of events through various data structures, managing districts, voting stations, political parties, candidates, voters, and ultimately forming the parliament.

---

## 📌 Project Overview

The simulator handles:
- **56 Districts** (configurable number of seats per district)
- **5 Political Parties** (indexed 0-4)
- **Dynamic voting stations** organized via hash table
- **Voters** organized in complete binary trees per station
- **Candidates** organized in binary search trees per party
- **Parliament formation** using D'Hondt method for seat allocation

---

## 🏗️ Data Structures Implementation

### Hash Table (Stations)
- Universal hashing: `h(sid) = ((a * sid + b) mod p) mod m`
- Collision resolution via sorted linked lists
- Dynamic sizing based on input parameters

### Complete Binary Trees (Voters)
- One tree per voting station
- Organized as heap-like complete trees for efficient insertion
- Tracks voter registration and voting status

### Binary Search Trees (Candidates)
- One BST per political party
- Organized by candidate ID for efficient lookup
- Stores candidate information, votes, and election status

### Arrays
- **Districts**: Fixed array of 56 districts with seat counts and vote tallies
- **Parties**: Fixed array of 5 parties tracking elected candidates

### Linked List (Parliament)
- Stores elected candidates in order of election
- Maintains party affiliation and district information

---

## ⚡ Supported Events

- `A <maxStations> <maxSid>` – Announce elections and initialize data structures
- `D <did> <seats>` – Create district with specified number of seats
- `S <sid> <did>` – Create voting station in a district
- `R <vid> <sid>` – Register voter at a station
- `C <cid> <pid> <did>` – Register candidate for a party in a district
- `V <vid> <sid> <cid> <pid>` – Cast vote (supports blank: cid=-1, invalid: cid=-2)
- `M <did>` – Count votes in a district
- `N` – Form parliament using proportional representation
- `I <did>` – Print district information
- `J <sid>` – Print station details and registered voters
- `K <pid>` – Print party candidates
- `L` – Print complete parliament composition

### Bonus Events
- `BU <vid> <sid>` – Unregister voter from station
- `BF` – Free all allocated memory

---

## ⚙️ How to Build & Run

### Compile
```bash
make
```

### Run
```bash
./main testfiles/<file_name>
```

### Available Test Files
- `testfiles/tiny.txt` – Small test case
- `testfiles/tiny-bonus-shuffled.txt` – Tiny test with bonus events
- `testfiles/small-bonus.txt` – Larger test case with bonus events

### Clean Build
```bash
make clean
```

---

## 📊 Implementation Details

- **Language**: C
- **Memory Management**: Manual allocation/deallocation with bonus free function
- **Hash Function**: Universal hashing with prime modulus
- **Vote Counting**: D'Hondt method for proportional seat distribution
- **Voter Organization**: Complete binary trees for balanced insertion
- **Candidate Organization**: BSTs for efficient searching by ID

---

## 👤 Author

Elias Rishmawi  
Course: CS240 Data Structures  
Winter Semester 2024-2025

