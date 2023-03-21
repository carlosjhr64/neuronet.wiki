# Neuronet wiki

Here's a quick review of the math.
Please allow the terse notation as the algebra gets gnarly.

## Syntax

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
* x² = xx = x*x

Definitions are set by `:=` and consequent equivalences by `=`.

I may use Einstein notation.
And once indices are shown, they may be temporarily dropped:

* ∑ₙ(𝐰ₙ*𝐚ₙ) = 𝐰ₙ𝐚ⁿ = 𝐰𝐚 = 𝐚𝐰 = 𝐚ⁿ𝐰ₙ

Be aware of these rules.
Nonetheless, I start and end with the explicit notation.

## Style

Referencing Wikipedia's
[Mathematical operators and symbols in Unicode](https://en.wikipedia.org/wiki/Mathematical_operators_and_symbols_in_Unicode)
and
[Unicode subscripts and superscripts:](https://en.wikipedia.org/wiki/Unicode_subscripts_and_superscripts)

* Small(a..z): variables
* Bold small(𝐚..𝐳): indexed variables
* Double struck small(𝕒..𝕫): finite sets
* Bold Fraktur small(𝖆..𝖟): derived constant parameters

## Squash
```
# Please let:https://en.wikipedia.org/wiki/Unicode_subscripts_and_superscripts
⎤(x) := Math.exp(x)
# Define the squash function:
⎡(x) := 1 / (1 + Math.exp(-x))
⎡(x) = 1 / (1 + ⎤(-x))
⎡x = 1 / 1+⎤-x
   = ⎤x / ⎤x+1
⎡x = ⎤x / 1+⎤x
⎡(x) = ⎤(x) / (1 + ⎤(x)) # Alternate definition of squash
# Equivalence 1-⎡x:
1 - ⎡(x) = 1 - (⎤(x) / (1 + ⎤(x)))
1-⎡x = 1 - ⎤x / 1+⎤x
     = ⎤x+1-⎤x / 1+⎤x
     = 1 / 1+⎤x
1-⎡x = ⎡-x
1 - ⎡(x) = ⎡(-x)
# Equivalence ⎡-x:
⎡(-x) = 1 - ⎡(x)
⎡-x = 1-⎡x
# Equivalence⎡x:
⎡(x) = 1 - ⎡(-x)
⎡x = 1-⎡-x
# Derivative:
𝓓x(⎡(x)) = 𝓓x(1 / (1 + ⎤(-x)))
𝓓x⎡x = 𝓓x(1 / 1+⎤-x)
     = 1/(1+⎤-x)² -𝓓x⎤-x
     = 1/(1+⎤-x)² ⎤-x
     = ⎤-x/(1+⎤-x)² 
     = ⎤-x/(1+⎤-x) 1/(1+⎤-x)
     = ⎤-x/(1+⎤-x) ⎡x
     = 1/(⎤x+1) ⎡x
     = 1/(1+⎤x) ⎡x
     = ⎡-x ⎡x
𝓓x⎡x = 1-⎡x ⎡x
𝓓x(⎡(x)) = (1 - ⎡(x)) * ⎡(x)
```
## Unsquash
```
# Please let:
⎣(x) := Math.log(x)
# Recall that Log and Exp are inverses:
⎣(⎤(x)) = x
⎣⎤x = x
# Define the unsquash function:
⎦(x) := Math.log(x / (1 - x))
⎦(x) = ⎣(x / (1 - x))
⎦x = ⎣ x/(1-x)
# Show that unsquash is the inverse of squash:
⎦(⎡(x)) = ⎦(⎡(x))
⎦⎡x = ⎦ ⎡x
    = ⎣ ⎡x/(1-⎡x)   # by definition of unsquash, it's the log of...
    = ⎣⎡x - ⎣ 1-⎡x
    = ⎣ ⎤x/(⎤x+1) - ⎣ 1-⎡x   # by alternate definition of squash.
    = ⎣⎤x - ⎣ ⎤x+1 - ⎣ 1-⎡x
    = x - ⎣ ⎤x+1 - ⎣ 1-⎡x
    = x - ⎣ ⎤x+1 - ⎣ 1-⎤x/(⎤x+1)
    = x - ⎣ ⎤x+1 - ⎣ (⎤x+1-⎤x)/(⎤x+1)
    = x - ⎣ ⎤x+1 - ⎣ 1/(⎤x+1)
    = x - ⎣ ⎤x+1 - (⎣1 - ⎣ ⎤x+1)
    = x - ⎣ ⎤x+1 - (0 - ⎣ ⎤x+1)
    = x - ⎣ ⎤x+1 - (-⎣ ⎤x+1)
    = x - ⎣ ⎤x+1 + ⎣ ⎤x+1
⎦⎡x = x
⎦(⎡(x)) = x
```
## Activation
```
# The activation of the h-th Neuron(in level h connecting to level i):
𝐚ₕ := ⎡(𝐛ₕ + ∑ᵢ(𝐰ₕᵢ * 𝐚ᵢ))
   = ⎡ 𝐛ₕ+𝐰ᵢ𝐚ⁱ
⎦𝐚ₕ = 𝐛ₕ+𝐰ᵢ𝐚ⁱ
⎦(𝐚ₕ) = 𝐛ₕ + ∑ᵢ(𝐰ᵢ * 𝐚ᵢ)
```
## Mirroring
```
# The bias and weight of a neuron that roughly mirrors the value of another:
𝕧 := {-1, 0, 1}
𝕒 := ⎡(𝖇 + (𝖜 * 𝕒)) = ⎡ 𝖇+𝖜*𝕒
𝕧 := ⎦(𝕒) = ⎦𝕒
# Notice that:
𝕒 = ⎡(𝕧) = {⎡(-1), ⎡(0), ⎡(1)}
⎡(0) = ⎡0 = ½
# Find the bias and weight:
𝕧 = ⎦⎡(𝖇 + (𝖜 * 𝕒))
  = ⎦⎡𝖇+𝖜𝕒
  = ⎦⎡ 𝖇+𝖜⎡𝕧
  = 𝖇+𝖜⎡𝕧
𝕧 = 𝖇 + (𝖜 * ⎡(𝕧))
# Set the value to zero:
0 = 𝖇 + 𝖜⎡(0)
0 = 𝖇+𝖜⎡0
𝖇 = -𝖜⎡0
𝖇 = -½𝖜
𝖜 = -2𝖇
# Set the value to one and substitute the bias:
1 = 𝖇 + 𝖜⎡(1)
1 = 𝖇+𝖜⎡1
1 = -½𝖜+𝖜⎡1
1 = 𝖜(⎡1 - ½)
𝖜 = 1 / (⎡1 - ½)
𝖇 = ½ / (½ - ⎡1)
# Verify this works when value is negative one:
-1 = 𝖇 + (𝖜 * ⎡(-1))
-1 = 𝖇 + 𝖜⎡-1
-1 = -½𝖜 + 𝖜⎡-1
-1 = -½𝖜 + 𝖜(1-⎡1)
-1 = -½𝖜 + 𝖜 - 𝖜⎡1
-1 = ½𝖜 - 𝖜⎡1
1 = 𝖜⎡1 - ½𝖜
1 = 𝖜(⎡1 - ½)
𝖜 = 1 / (⎡1 - ½)
𝖜 = 1 / (⎡(1) - ½) # OK
```
## Propagation of errors for a Perceptron
```
# Value is the unsquashed activation:
vₘ := ⎦aₘ
# Error in ouput value from errors in bias and weights:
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
# Mu
𝛍 := 1+∑aₙ)
𝛆 = 𝛦/𝛍
# Activation error
aₘ+𝛅ₘ = ⎡(vₘ+𝛦ₘ)
     ~ ⎡v + 𝛦(1-a)a
𝛅ₘ ~ 𝛦ₘ*(1-aₘ)*aₘ
   ~ 𝛆(1 + ∑aₙ)(1-aₘ)aₘ
   ~ 𝛆𝛍(1-aₘ)aₘ
# Error in ouput value from errors in bias and weights and activation:
vₘ+𝛦ₘ := (b+𝛆) + ∑((wₘₙ+𝛆) * (aₙ+𝛅ₙ))
v+𝛦 = b+𝛆 + ∑((w+𝛆)(a+𝛅))
    = b+𝛆 + ∑(wa+w𝛅 + 𝛆a+𝛆𝛅)
    = b+𝛆 + ∑(wa+w𝛅 + 𝛆a+𝛆²𝛍(1-aₘ)aₘ)
# 𝛆² is very small...
v+𝛦 ~ b+𝛆 + ∑(wa+w𝛅 + 𝛆a)
    ~ b+wₙaⁿ + 𝛆+wₙ𝛅ⁿ+𝛆ₙaⁿ
    ~ v + 𝛆+wₙ𝛅ⁿ+𝛆ₙaⁿ
𝛦 ~ 𝛆+wₙ𝛅ⁿ+𝛆ₙaⁿ
  ~ 𝛆+𝛆ₙaⁿ + wₙ𝛅ⁿ
  ~ 𝛆(1+∑aₙ) + wₙ𝛅ⁿ
  ~ 𝛆𝛍 + wₙ𝛅ⁿ
  ~ 𝛆𝛍 + wₙ * 𝛆𝛍(1-aₘ)aₘ
```
