# python-course-design-topic-3 — Digital Clock

A runnable Python course design project that renders a real-time digital clock (`HH:MM:SS` with Chinese unit labels) on screen using Python's built-in `turtle` and `time` modules.

## What It Does
- Draws 7-segment style digits dynamically for hours, minutes, and seconds.
- Uses color changes and labels (`时`, `分`, `秒`) to separate time units clearly.
- Refreshes continuously in a loop (`while True`) with `tracer` and `time.sleep(1)` to display live local time.

## Output Preview
![Digital Clock Output Preview](timer.png)

## Repository Structure
- `khalid timer.py` — Main digital clock implementation (rename or wrap as `main.py` if your submission strictly checks `main.py` as the entry point)
- `timer.png` — Captured output preview of the running clock
- `README.md` — Project documentation, test record, and role breakdown

## How to Run
1. Clone or open the repository:
   ```bash
   git clone [https://github.com/khalidbd78/python-course-design-topic-3.git](https://github.com/khalidbd78/python-course-design-topic-3.git)
   cd python-course-design-topic-3
