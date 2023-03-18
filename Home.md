# Neuronet wiki

Here's a quick review of the math.
Please note that I'm using `ruby` for highlighting.
Also, please allow the terse notation as the algebra gets gnarly.

Operator precedence is as in
[ruby](https://ruby-doc.org/core-2.6.2/doc/syntax/precedence_rdoc.html):

* Unary right binding operators
* *, /
* +, -
* =

But I add spacing to create groups:

* a + b/c + d = a + (b/c) + d
* a+b / c+d = (a+b) / (c+d)

The above spacing rule reduces the amount of symbols needed to show structure
and makes the algebra less cluttered.

## Squash:
```ruby
# Please let:
⎤x = Math.exp(x)
# Define the squash function:
⎡x = 1 / (1 + Math.exp(-x))
⎡x = 1 / 1+⎤-x
   = ⎤x / ⎤x+1
   = ⎤x / 1+⎤x
# Identity:
1-⎡x = 1 - ⎤x / 1+⎤x
     = ⎤x+1-⎤x / 1+⎤x
     = 1 / 1+⎤x
     = ⎡-x
⎡-x = 1-⎡x
⎡x  = 1-⎡-x
```
## Unsquash:
```ruby
# Please let:
⎣x = Math.log(x)
# Recall that Log and Exp are inverses:
⎣⎤x = x
# Define the unsquash function:
⎦x = Math.log(x / (1 - x))
⎦x = ⎣ x/(1-x)
# Show that unsquash is the inverse of squash:
⎦⎡x = ⎦ ⎡x
    = ⎣ ⎡x/(1-⎡x)
    = ⎣⎡x - ⎣ 1-⎡x
    = ⎣ ⎤x/(⎤x+1) - ⎣ 1-⎡x
    = ⎣⎤x - ⎣ ⎤x+1 - ⎣ 1-⎡x
    = x - ⎣ ⎤x+1 - ⎣ 1-⎡x
    = x - ⎣ ⎤x+1 - ⎣ 1-⎤x/(⎤x+1)
    = x - ⎣ ⎤x+1 - ⎣ (⎤x+1-⎤x)/(⎤x+1)
    = x - ⎣ ⎤x+1 - ⎣ 1/(⎤x+1)
    = x - ⎣ ⎤x+1 - (⎣1 - ⎣ ⎤x+1)
    = x - ⎣ ⎤x+1 - (0 - ⎣ ⎤x+1)
    = x - ⎣ ⎤x+1 - (-⎣ ⎤x+1)
    = x - ⎣ ⎤x+1 + ⎣ ⎤x+1
    = x
```
