# Taskaty

A simple command-line task manager written in Python.

## Setup

    pip install tabulate
    cd taskaty

## Usage

    python app.py add "Buy milk" -d "2 liters"
    python app.py add "Finish report" -s 2026-12-14 -e 2026-12-20
    python app.py list
    python app.py list --all
    python app.py check -t 1
    python app.py remove -t 1
    python app.py reset

| Command | What it does |
|---|---|
| add | Add a task (optional: -d description, -s start date, -e end date, format YYYY-MM-DD) |
| list | Show unfinished tasks (--all shows finished ones too) |
| check -t N | Mark task number N as done |
| remove -t N | Delete task number N |
| reset | Delete all tasks |

## Tech

Python, argparse, tabulate. Tasks are stored in a plain text file.
