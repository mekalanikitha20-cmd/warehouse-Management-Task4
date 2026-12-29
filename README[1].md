# Warehouse Management – Task 4: Test and Document Application

## Purpose
This is a simulated Java warehouse-movement validation project. It uses the supplied fictional `practice-data.csv` as its input. No real warehouse, account, customer data, or production system is used.

## Project structure
- `input/`: original supplied practice data, data dictionary, mock input, and task reference PDFs.
- `src/WarehouseValidator.java`: validates movement records and writes a processed CSV.
- `tests/WarehouseValidatorTest.java`: executable validation checks.
- `output/`: generated processed movements and validation results.
- `evidence/`: console output from the test run.

## Input fields
The supplied data dictionary defines:
- `movement_id`: synthetic identifier; preserve as text.
- `sku`: synthetic identifier; preserve as text.
- `direction`: fictional practice value (`in` or `out`).
- `quantity`: fictional practice quantity.
- `warehouse`: warehouse identifier.

## Assumptions and validation rules
1. Each record has exactly five fields in the supplied order.
2. `movement_id`, `sku`, and `warehouse` must not be blank.
3. `direction` must be `in` or `out` (case-insensitive).
4. `quantity` must be a positive integer.
5. A movement ID may be accepted only once. The validator synchronizes the duplicate-ID check so concurrent attempts using the same ID cannot both be accepted.
6. Opening stock is not supplied. Therefore, this project does not determine whether an outgoing quantity exceeds available inventory.
7. CSV input is expected to follow the simple supplied format and does not implement quoted commas inside fields.

## Setup and run
Requires Java 8 or later. Open a terminal in the project root.

Compile:
```bash
javac -d output src/WarehouseValidator.java tests/WarehouseValidatorTest.java
```

Run the supplied practice data:
```bash
java -cp output WarehouseValidator input/practice-data.csv output/processed-movements.csv
```

Run the tests:
```bash
java -cp output WarehouseValidatorTest
```

## Test cases and evidence
- T01 Normal input: a valid movement is accepted.
- T02 Missing input: blank required fields are rejected.
- T03 Constraint violation: quantity zero is rejected.
- T04 Concurrent duplicate movement ID: eight simultaneous attempts with the same ID result in exactly one acceptance.

The test program prints expected and observed results. The captured run is stored in `evidence/test-run.txt`. The processed input/output workflow is represented by `input/practice-data.csv` -> `output/processed-movements.csv`.

## Limitations
This is a local simulation, not a production inventory system. It does not persist stock balances, authenticate users, connect to a database, or enforce stock availability because no opening-stock dataset or stock policy was supplied.
