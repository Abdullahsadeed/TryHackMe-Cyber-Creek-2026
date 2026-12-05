
# 🌊 Cyber Creek — SideQuest 02: Box Office

<p align="center">
  <strong>TryHackMe Advent of Cyber 2026</strong><br>
  File Forensics • Medium • 60 Points
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-TryHackMe-red?style=for-the-badge&logo=tryhackme">
  <img src="https://img.shields.io/badge/Category-File_Forensics-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Points-60-purple?style=for-the-badge">
</p>

> A forensic investigation into a suspicious video message, hidden binary data, ELF reconstruction, and a Sokoban puzzle.

---

## 📌 Challenge Information

| Attribute | Details |
|---|---|
| Event | Advent of Cyber 2026 |
| Series | Cyber Creek |
| SideQuest | 02 |
| Challenge | Box Office |
| Category | File Forensics |
| Difficulty | Medium |
| Points | 60 |
| Estimated Time | 120 minutes |
| Flag Format | `ABC-DEFGH` |

## 🎯 Objective

The Yeti has sent another mysterious message.

This time, the investigation begins with a video file that appears ordinary at first glance. The objective is to uncover hidden information inside the video, reconstruct a concealed Linux executable, and solve the puzzle it contains to recover the final code.

## 🗺️ Investigation Roadmap

```text
YETI VIDEO MESSAGE
        |
        v
VIDEO FRAME ANALYSIS
        |
        v
MP4 CONTAINER INSPECTION
        |
        v
HIDDEN DATA IN FREE ATOM
        |
        v
ELF RECONSTRUCTION
        |
        v
SOKOBAN PUZZLE
        |
        v
FINAL CODE
```

---

## 🔍 01 — Initial Video Investigation

The investigation started by examining the supplied video message.

One detail immediately raised suspicion: the video appeared mostly static, yet its bitrate was unusually high.

This suggested that the file might contain additional data beyond its visible audio and video streams.

### Frame Analysis

The video was inspected frame by frame to investigate:

- Visual inconsistencies
- Hidden messages
- Unusual frame differences
- Potential steganographic content

The animation itself did not reveal an obvious secret.

Instead of spending more time searching the visible frames, the investigation moved deeper into the file structure.

---

## 🧩 02 — Inspecting the MP4 Container

MP4 files use a structured container format built around atoms, also known as boxes.

These atoms organize information such as:

- Video and audio streams
- Metadata
- Timing information
- Media sample descriptions
- Additional container data

During the investigation, an unusually large trailing `free` atom was discovered.

### Why Was This Interesting?

A `free` atom normally represents unused space inside an MP4 container.

However, this particular atom contained approximately **7,487 bytes**.

Rather than ordinary padding, it contained additional information that led to the hidden executable.

This was the turning point of the investigation.

---

## 🧬 03 — Extracting the Hidden Executable

Further inspection of the trailing `free` atom revealed several important components:

1. A riddle containing reconstruction instructions.
2. An ELF header represented as hexadecimal data.
3. Program header information.
4. Raw executable code.

The embedded ELF information described a file whose expected size matched the original video.

Its entry point also indicated that executable code was located within the trailing data.

### ELF Reconstruction

The recovered hexadecimal data was decoded to obtain the ELF header.

The reconstruction process involved replacing the first 64 bytes with the recovered ELF header.

This restored the executable's expected structure and allowed the hidden program to run under Linux.

The original video had effectively concealed a Linux executable.

---

## 🖥️ 04 — Executing the Reconstructed ELF

After reconstructing the executable, it was launched in a Linux environment.

Instead of producing ordinary command-line output, the program opened a Sokoban-style puzzle.

The investigation had moved from file forensics into interactive problem-solving.

The objective was now to push four crates onto specific letter tiles while satisfying the puzzle's destination constraints.

---

## 🎮 05 — Understanding the Sokoban Puzzle

The puzzle involved four crates:

- Crate A
- Crate B
- Crate C
- Crate D

The objective was to place all four crates onto designated letter tiles.

However, simply reaching any four tiles was not sufficient. The final arrangement had to satisfy the required ordering condition.

### Available Destination Tiles

The letter tiles were:

`B C D | F G H I J`

Finding the correct arrangement required understanding which destinations could be reached and how the crates could be positioned without violating the puzzle's movement constraints.

---

## 🧠 06 — Solving the Puzzle with BFS

The puzzle can be represented as a state-space search problem.

Breadth-First Search (BFS) is a suitable approach because it systematically explores reachable states.

Each state represents a particular arrangement of the player and crates.

The search explores possible movements until a valid final configuration is found.

### Successful Crate Arrangement

The recovered arrangement was:

| Crate | Final Destination |
|---|---|
| A | D |
| B | F |
| C | I |
| D | J |

The remaining destination letters were:

`B C G H`

Combining the remaining letters in the required order produced the final code.

---

## 🏁 07 — Final Answer

**Recovered Code:**

`BCA-BGHCD`

---

## 🧰 Tools & Techniques

| Tool / Technique | Purpose |
|---|---|
| FFmpeg | Video frame inspection |
| MP4 atom analysis | Container structure investigation |
| Hexadecimal analysis | Inspecting embedded binary data |
| ELF analysis | Understanding executable structure |
| Linux | Executing the reconstructed program |
| Breadth-First Search | Exploring puzzle states |

---

## 📚 Key Takeaways

### File Forensics

- A file extension does not reveal everything contained inside a file.
- MP4 container atoms can contain information beyond ordinary media streams.
- Unusual trailing data deserves further investigation.

### Binary Analysis

- ELF headers define important executable properties.
- Entry points and program headers help explain how an executable is loaded.
- Understanding offsets and binary structures is essential for file reconstruction.

### Problem Solving

- Sokoban can be modelled as a state-space search problem.
- BFS provides a systematic way to explore reachable configurations.
- Puzzle constraints matter just as much as reaching the destination.

---

## 📝 Final Thoughts

Cyber Creek SideQuest 02 combined digital forensics, binary analysis, Linux executable reconstruction, and algorithmic problem-solving.

What initially appeared to be an ordinary video turned out to contain a hidden executable and an entirely different challenge.

The biggest lesson from this investigation:

**Never assume that what you see in a file is everything it contains.**

---

<p align="center">
  <strong>🌊 CYBER CREEK — SIDEQUEST 02 COMPLETED</strong><br>
  <em>Look deeper. Follow the data. Question everything.</em>
</p>
