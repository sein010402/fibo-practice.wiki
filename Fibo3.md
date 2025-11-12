```python
import math

def binet_fibonacci(n):
  phi = (1 + math.sqrt(5)) / 2
  result = (phi**n) / math.sqrt(5)
  return round(result)
```