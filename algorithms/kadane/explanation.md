## The Algorithm in Plain English

Keep track of two variables:

```python
current_sum  # best sum ending at current position
best_sum # overall best sum we've seen
```

For each number in the array ask:
"Should I extend my current subarray, or start a new one from here?"

```python
current_sum = max(number, current_sum + number)
best_sum = max(best_sum, current_sum)
```

At the end, best_sum is your answer!
