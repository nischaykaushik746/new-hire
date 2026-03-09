# Harbor Task: Log Filter

## Overview

This task implements a simple log filtering utility using the Harbor task framework.  
The agent reads a log file, processes its content, and writes the filtered results to an output file.

The goal of the task is to demonstrate a basic **data-processing pipeline** where input logs are analyzed and specific entries are extracted.

---

## Task Description

The agent is given a log file located at:

/app/logs.txt

Each line represents a log entry.

The task requires the agent to:

1. Read the log file.
2. Filter log entries containing the keyword **ERROR**.
3. Write the filtered entries to:

/app/errors.txt

---

## Example

### Input (logs.txt)

INFO Server started  
ERROR Database connection failed  
INFO Request received  
ERROR Timeout occurred  

### Output (errors.txt)

ERROR Database connection failed  
ERROR Timeout occurred  

---

## Task Structure

harbor_tasks/log-filter  
├── README.md  
├── task.toml  
├── instruction.md  
├── environment  
│   ├── Dockerfile  
│   └── logs.txt  
├── solution  
│   └── solve.sh  
└── tests  
    ├── test.sh  
    └── test_outputs.py  

---

## Components

### task.toml
Defines task metadata, resource limits, and environment configuration.

### instruction.md
Contains instructions that guide the agent on how to process the input data.

### environment/
Contains environment setup files including:
- Dockerfile
- Input data file (`logs.txt`)

### solution/
Contains the reference solution used by the Oracle agent.

### tests/
Contains verification scripts used to validate the task output.

---

## Running the Task

### Oracle Test

Run the reference solution to verify that the task works correctly:

uv run harbor run --agent oracle --path harbor_tasks/log-filter --job-name oracle

Expected result:

Score: 1.0

---

### NOP Test

Run the no-operation agent to ensure the task does not pass automatically:

uv run harbor run --agent nop --path harbor_tasks/log-filter --job-name nop

Expected result:

Score: 0.0

---

## Linting

Run Ruff to check code quality:

uvx ruff check harbor_tasks/log-filter

---

## Validation

Run Harbor sanity checks:

bash scripts_bash/check-task-sizes.sh harbor_tasks/log-filter  
bash scripts_bash/harbor-check-task-absolute-path.sh harbor_tasks/log-filter  
bash scripts_bash/harbor-validate-task-fields.sh harbor_tasks/log-filter/task.toml  
bash scripts_bash/check-canary.sh harbor_tasks/log-filter  

---

## Requirements

- Docker
- uv package manager
- Harbor framework

---

## Author

Nischay
