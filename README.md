# RescueRoute

A Python scheduler that pairs surplus food with a recipient organization and a volunteer driver. This was a three-person CPSC 335 project at California State University, Fullerton.

## Scheduling decisions

FIFO processes donations in order of pickup readiness. The greedy strategy prioritizes the shortest shelf life. Both check accepted food types, recipient capacity, closing time, driver availability, vehicle capacity and pickup limits.

## Reproduce the demo

From the project directory with Python 3, using only the standard library:

```bash
python3 main.py
python3 -m unittest discover -s tests -v
```

Both strategies assigned 3 of 4 donations (130 items) in the sample dataset. Neither strategy outperformed the other on this sample. Donation D-1003 had no compatible recipient and volunteer pair.

![Comparison of scheduling results](docs/01-Scheduling.png)

![Assignments and unmatched donation](docs/02-Assignments.png)

## Code and tests

- [Data loader](data_loader.py) reads the three CSV files in [data](data/) and validates the inputs.
- [Scheduler](scheduler.py) applies each ordering rule and checks feasible matches.
- [Metrics](metrics.py) summarizes assignments, quantity and urgency.
- [Tests](tests/) cover malformed input, conflicting requests, capacity constraints and scheduling order.

![16 passing tests from the demo](docs/03-Tests.png)

## Team responsibilities

My focus was integration, metrics, testing and documentation. My teammates focused on input validation, matching and the two scheduling algorithms.
