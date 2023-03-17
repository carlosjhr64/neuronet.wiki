# Neuronet wiki

Here's a quick review of the math.
Please note that I'm using `ruby` for highlighting.
Also, please allow the terse notation as the algebra gets gnarly.

## Squash:
```ruby
# Please let:
E[x] = Math.exp(x)
# Define the squash function:
|x = 1 / (1 + E[-x])
   = E[x] / (E[x] + 1)
   = E[x] / (1 + E[x])
# Identity:
1 - |x = 1 - (E[x] / (1 + E[x]))
       = (E[x] + 1 - E[x]) / (1 + E[x])
       = 1 / (1 + E[x])
       = |(-x)
|(-x) = 1 - |x
|x = 1 - |(-x)
```
## Unsquash:
```ruby
# Please let:
L[x] = Math.log(x)
# Recall that L and E are inverses:
L[E[x]] = x
# Define the unsquash function:
^x = L[x / (1 - x)]
# Show that unsquash is the inverse of squash:
^|x = ^(|x)
    = L[|x / (1 - |x)]
    = L[|x] - L[1 - |x]
    = L[E[x] / (E[x] + 1)] - L[1 - |x]
    = L[E[x]] - L[E[x] + 1] - L[1 - |x]
    = x - L[E[x] + 1] - L[1 - |x]
    = x - L[E[x] + 1] - L[1 - E[x] / (E[x] + 1)]
    = x - L[E[x] + 1] - L[(E[x] + 1 - E[x]) / (E[x] + 1)]
    = x - L[E[x] + 1] - L[1 / (E[x] + 1)]
    = x - L[E[x] + 1] - (L[1] - L[E[x] + 1])
    = x - L[E[x] + 1] - (0 - L[E[x] + 1])
    = x - L[E[x] + 1] + L[E[x] + 1]
    = x
```
