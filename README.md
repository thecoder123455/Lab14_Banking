# Lab14_Banking# Lab 14 - Networking Banking Application

## Author
Nick Gillam

## Course
CPE-2600 - Systems Programming

## Description
This program implements a client-server banking application using TCP sockets. The client prompts the user for an account number and a banking command. The server processes the requested transaction and sends a response back to the client.

The server maintains individual account balances and records successful transactions in a transaction log file.

## Features
- TCP socket communication
- Supports up to 100 individual bank accounts
- Default starting balance of $1000.00
- Withdrawals and deposits
- Balance inquiries
- Insufficient funds detection
- Negative transaction amount detection
- Timestamped transaction logging
- Termination of both programs upon the exit command

## Compilation
Compile both programs using:

```bash
make
```

## Running the Program
Open two terminals.

In the first terminal, start the server:

```bash
./Server
```

In the second terminal, start the client:

```bash
./Client
```

The default server IP address is 127.0.0.1, and the port
number is 1234.

## Available Commands

| Command | Description |
|---------|-------------|
| withdraw 100 | Withdraw $100 from the account |
| deposit 200 | Deposit $200 into the account |
| balance | Display the current account balance |
| exit | Terminate both the client and server |

## Transaction Log
Successful transactions are recorded in transaction_log.txt.

Each entry includes:
- Date and time
- Account number
- Transaction type
- Transaction amount
- Remaining account balance

## Files
- Server.c - Server-side banking operations
- Client.c - Client-side user interface and communication
- Makefile - Compiles both programs
- README.md - Program documentation
- transaction_log.txt - Generated transaction log

## Cleaning
Remove compiled executables using:

```bash
make clean
```