# Neuronet wiki

Here's a quick review of the math.
Please allow the terse notation as the algebra gets gnarly.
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

The product, `*`, may be implied:

* a*b = a b = ab
* (a+b)*(c+d) = a+b c+d

Definitions are set by `:=` and consequent equivalences by `=`.

I may use Einstein notation.
And once indices are shown, they may be temporarily dropped:

* ∑(wₙ*aₙ) = wₙaⁿ = wa = aw = aⁿwₙ

I find the above rules works just find for me.
Just be aware of these rules.
Nonetheless, I start and end with the explicit notation.

## Squash
```
# Please let:
⎤x := Math.exp(x)
# Define the squash function:
⎡x := 1 / (1 + Math.exp(-x))
⎡x = 1/(1+⎤-x)
   = 1 / 1+⎤-x
   = ⎤x / ⎤x+1
   = ⎤x / 1+⎤x
   = ⎤x/(1+⎤x)
# Equivalences:
1-⎡x = 1 - ⎤x/(1+⎤x)
     = 1 - ⎤x / 1+⎤x
     = ⎤x+1-⎤x / 1+⎤x
     = 1 / 1+⎤x
     = ⎡-x
⎡-x = 1-⎡x
⎡x  = 1-⎡-x
# Derivative:
𝓓x⎡x = 𝓓x 1/(1+⎤-x)
     = 1/(1+⎤-x)² -𝓓x⎤-x
     = 1/(1+⎤-x)² ⎤-x
     = ⎤-x/(1+⎤-x)² 
     = ⎤-x/(1+⎤-x) 1/(1+⎤-x)
     = ⎤-x/(1+⎤-x) ⎡x
     = 1/(⎤x+1) ⎡x
     = 1/(1+⎤x) ⎡x
     = ⎡-x ⎡x
     = 1-⎡x ⎡x
     = (1-⎡x)*⎡x
```
## Unsquash
```
# Please let:
⎣x := Math.log(x)
# Recall that Log and Exp are inverses:
⎣⎤x = x
# Define the unsquash function:
⎦x := Math.log(x / (1 - x))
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
## Activation
```
# The activation of the m-th Neuron:
aₘ := ⎡(b+∑(wₘₙ*aₙ))
    = ⎡(b + wₙaₙ)
⎦aₘ = b + wₙaₙ
```
## Mirroring
```
# The bias and weight of a neuron that roughly mirrors the value of another:
𝖛 := -1,0,1
𝖛 := ⎦𝖆
𝖆 := ⎡(𝖇 + 𝖜*𝖆)
# Notice that:
𝖆 = ⎡𝖛
⎡0 = ½
# Find the bias and weight:
𝖛 = ⎦⎡(𝖇 + 𝖜*𝖆)
𝖛 = ⎦⎡(𝖇 + 𝖜*⎡𝖛)
𝖛 = 𝖇 + 𝖜⎡𝖛
# Set the value to zero:
0 = 𝖇 + 𝖜⎡0
𝖇 = -𝖜⎡0
𝖇 = -½𝖜
𝖜 = -2𝖇
# Set the value to one and substitute the bias:
1 = 𝖇 + 𝖜⎡1
1 = -½𝖜 + 𝖜⎡1
1 = 𝖜(⎡1 - ½)
𝖜 = 1 / (⎡1 - ½)
𝖇 = ½ / (½ - ⎡1)
# Verify this works when value is negative one:
-1 = 𝖇 + 𝖜⎡-1
-1 = -½𝖜 + 𝖜⎡-1
-1 = -½𝖜 + 𝖜(1-⎡1)
-1 = -½𝖜 + 𝖜 - 𝖜⎡1
-1 = ½𝖜 - 𝖜⎡1
1 = 𝖜⎡1 - ½𝖜
1 = 𝖜(⎡1 - ½)
𝖜 = 1 / (⎡1 - ½) # OK
```
## Propagation of errors

The following is most applicable to a simple Perceptron:
```
# Value is the unsquashed activation:
vₘ := ⎦aₘ
# Error in ouput from errors in bias and weights:
vₘ+𝛦ₘ := (b+𝜀ₘ) + ∑((wₘₙ+𝜀ₙ) * aₙ)
v+𝛦 = b+𝜀 + (w+𝜀)ₙaⁿ
𝛦 = b+𝜀 + (w+𝜀)ₙaⁿ - v
𝛦 = b + 𝜀 + wₙaⁿ + 𝜀ₙaⁿ - v
𝛦 = 𝜀 + 𝜀ₙaⁿ + b + wₙaⁿ - v
𝛦 = 𝜀 + 𝜀ₙaⁿ + v - v
𝛦ₘ = 𝜀ₘ + 𝜀ₙaⁿ
# Assume equipartition of errors:
∀ₙ{ 𝜀ₙ = 𝛆 }
𝛦ₘ = 𝛆 + 𝛆∑aₙ
𝛦ₘ = 𝛆(1 + ∑aₙ)
𝛆 = 𝛦ₘ / (1 + ∑aₙ)
```
