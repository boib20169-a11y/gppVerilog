# Summary
This project covers the development of a Verilog processor across three main phases: **Stage 1** establishes the core processor structure using a 9-state Moore FSM and 4-to-16 decoder, stores student number inputs ($A = 42$, $B = 51$) in latches, runs a 9-function ALU, drives a 4-digit 7-segment display, and verifies hardware via Vivado testbenches on a Basys 3 board; **Stage 2** swaps out the ALU logic to handle new operations like bit shifting, rotation, and finding minimums; and **Stage 3** simplifies the hardware to two 7-segment displays to show the current state alongside a yes/no output comparing digits of $A = 42$ against the student number.

# Stages Description

## 1st Stage
* Core Hardware & Control: Built the initial processor around a Control Unit with a 9-state Moore FSM and a 4-to-16 decoder (made from two 3-to-8 decoders).
* Data Storage: Used positive level-sensitive latches to store the last 4 digits of my student number as hex inputs (A = 42, B = 51).
* ALU Logic: Designed an ALU with 9 operations, including addition (A + B), subtraction, complementation of A, and bitwise NAND.
* Display Output: Used four 7-segment displays: display 1 shows the current student number state, displays 2 & 3 show the 8-bit hex output, and display 4 flags negative subtraction results.
* Testing & Deployment: Verified the Verilog design using testbenches in Vivado (waveforms saved in Waveforms), and deployed it to a Basys 3 board using the included .xdc file (source files in GPP.srcs).

## 2nd Stage
* The second stage just implements the ALU differently with different functionality such as rotation, shifting, inverting significance,
finding the min, and so on.

## 3rd Stage
* The third stage implements the whole processor differently with the two of the segments removed with only two remaining. One
of the segments is meant to display the current state decoded as the same ordering of my student number. The second segment
displays yes or no depending if one the digits of A = 42 is less than the current student number.

## Installation


# Result
Everything function properly after a few tweaks, debugging, and checks. The videos for each of the stages demo could be
found in this drive: https://drive.google.com/drive/folders/179-qpa-ajPAbaxFXqla3Ac9mFIZmWPay?usp=drive_link .

Before watching the video:
There were a bit of mistakes in what I said in the first demo for the ordering of the functionality.


