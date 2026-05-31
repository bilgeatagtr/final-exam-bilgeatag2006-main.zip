# Grading Report

Final Grade: 3.70/10

## Rubric

### Question 1: Filtering Valid Sensor Readings

| Criteria | Points |
|---|---:|
| Loop through the `temp` parameter | 0.80/1.60 |
| Check the lower and upper bounds | 1.00/1.20 |
| Append valid readings and preserve order | 0.20/0.80 |
| Return the filtered list | 0.30/0.40 |
| **Question 1 Total** | **2.30/4.00** |

### Question 2: Accessible Connected Rooms

| Criteria | Points |
|---|---:|
| Handle a location that is not in `rooms` | 0.00/0.60 |
| Retrieve current room pathways | 0.90/1.20 |
| Iterate through connected rooms | 0.00/1.80 |
| Filter only accessible connected rooms | 0.35/1.80 |
| Return list of accessible room names | 0.15/0.60 |
| **Question 2 Total** | **1.40/6.00** |

## Final Score

| Question | Score |
|---|---:|
| Question 1: `01-filter` | 2.30/4.00 |
| Question 2: `02-pathways` | 1.40/6.00 |
| **Final Grade** | **3.70/10** |

## Submission Details

- Submitted: 2026-05-06 09:46:39 -0400
- Graded commit: 098c96c2ceeb34ace749d90dac3106fbd67216ed

## Instructor Feedback

In `filter_temperatures`, there is a relevant attempt to loop, compare bounds, append readings, and return a result, but syntax and structure problems keep the function from running. In `get_accessible_rooms_from`, the pathway lookup idea is visible, but the function raises an error before it can handle invalid rooms or filter connected rooms. The returned value is not yet a reliable list of accessible room names.
