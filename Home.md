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

* ∑ₙ(𝑾ₙ*𝐚ₙ) = 𝑾ₙ𝐚ⁿ = 𝑾𝐚

Be aware of these rules.
Nonetheless, I start and end with the explicit notation.

## Style

Referencing Wikipedia's
[Mathematical operators and symbols in Unicode](https://en.wikipedia.org/wiki/Mathematical_operators_and_symbols_in_Unicode)
and
[Unicode subscripts and superscripts:](https://en.wikipedia.org/wiki/Unicode_subscripts_and_superscripts)

* Small(a..z): variables
* Bold italic capital(𝑨..𝒁): multi-indexed variables, matrices.
* Bold small(𝐚..𝐳): single-indexed variables, vectors.
* Double struck small(𝕒..𝕫): finite ordered sets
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
𝐚ₕ := ⎡(𝐛ₕ + ∑ᵢ(𝑾ₕᵢ * 𝐚ᵢ))
   = ⎡ 𝐛ₕ+𝑾ᵢ𝐚ⁱ
⎦𝐚ₕ = 𝐛ₕ+𝑾ᵢ𝐚ⁱ
⎦(𝐚ₕ) = 𝐛ₕ + ∑ᵢ(𝑾ₕᵢ * 𝐚ᵢ)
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
## Propagation of errors level 1(Perceptron)
```
# Value is the unsquashed activation:
𝐯ₕ := ⎦(𝐚ₕ)
𝐯 = ⎦𝐚
# Error in ouput value from errors in bias and weights:
𝐯ₕ + 𝐞ₕ := (bₕ + 𝛆ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝛆ᵢ) * 𝐚ᵢ)
𝐯+𝐞 = b+𝛆 + (𝑾+𝛆)ᵢ𝐚ⁱ
𝐞 = b+𝛆 + (𝑾+𝛆)ᵢ𝐚ⁱ - 𝐯
𝐞 = b + 𝛆 + 𝑾ᵢ𝐚ⁱ + 𝛆ᵢ𝐚ⁱ - 𝐯
𝐞 = 𝛆 + 𝛆ᵢ𝐚ⁱ + b + 𝑾ᵢ𝐚ⁱ - 𝐯
𝐞 = 𝛆 + 𝛆ᵢ𝐚ⁱ + 𝐯 - 𝐯
𝐞 = 𝛆 + 𝛆ᵢ𝐚ⁱ
𝐞ₕ = 𝛆ₕ + 𝛆ᵢ𝐚ⁱ
# Assume equipartition of errors:
∀ᵢ{ 𝛆ᵢ = 𝛆ₕ }
𝐞ₕ = 𝛆ₕ + 𝛆ₕ∑𝐚ᵢ
𝐞ₕ = 𝛆ₕ(1 + ∑𝐚ᵢ)
𝛆ₕ = 𝐞ₕ / (1 + ∑𝐚ᵢ)
# Mu
𝛍ₕ := 1 + ∑ᵢ(𝐚ᵢ)
𝛍 = 1+∑𝐚
𝛆ₕ = 𝐞ₕ / 𝛍ₕ
𝛆 = 𝐞/𝛍
𝐞 = 𝛆𝛍
# Activation error
𝐚ₕ + 𝛅ₕ = ⎡(𝐯ₕ + 𝐞ₕ)
𝐚+𝛅 = ⎡ 𝐯+𝐞
    ~ ⎡𝐯+𝐞(1-𝐚)𝐚
    ~ 𝐚+𝐞(1-𝐚)𝐚
𝐚ₕ + 𝛅ₕ ~ 𝐚ₕ + (𝐞ₕ * (1 - 𝐚ₕ) * 𝐚ₕ)
𝛅ₕ ~ 𝐞ₕ * (1 - 𝐚ₕ) * 𝐚ₕ
𝛅 ~ 𝐞(1-𝐚)*𝐚
𝛅 ~ 𝛆𝛍(1-𝐚)*𝐚
𝛅ₕ ~ 𝛆ₕ * 𝛍ₕ * (1-𝐚ₕ) * 𝐚ₕ
```
## Propagation of errors level 2
```
# Error in ouput value from errors in bias and weights and activation:
𝐯ₕ + 𝐞ₕ := (bₕ + 𝛆ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝛆ᵢ) * (𝐚ᵢ + 𝛅ᵢ))
𝐯+𝐞 = b+𝛆 + ∑(𝑾+𝛆)(𝐚+𝛅)
    = b+𝛆 + ∑(𝑾𝐚+𝑾𝛅 + 𝛆𝐚+𝛆𝛅)
    = b+𝛆 + ∑(𝑾𝐚+𝑾𝛅 + 𝛆𝐚+𝛆²𝛍(1-𝐚ₕ)𝐚ₕ)
# 𝛆² is vanishingly small...
𝐯+𝐞 ~ b+𝛆 + ∑(𝑾𝐚+𝑾𝛅 + 𝛆𝐚)
    ~ b+𝑾ᵢ𝐚ⁱ + 𝛆+𝑾ᵢ𝛅ⁱ+𝛆ᵢ𝐚ⁱ
    ~ 𝐯 + 𝛆+𝑾ᵢ𝛅ⁱ+𝛆ᵢ𝐚ⁱ
𝐞 ~ 𝛆+𝑾ᵢ𝛅ⁱ+𝛆ᵢ𝐚ⁱ
𝐞ₕ ~ 𝛆ₕ + 𝑾ᵢ𝛅ⁱ + 𝛆ᵢ𝐚ⁱ
   ~ 𝛆ₕ + 𝛆ᵢ𝐚ⁱ + 𝑾ᵢ𝛅ⁱ
   ~ 𝛆ₕ(1+∑𝐚ᵢ) + 𝑾ᵢ𝛅ⁱ # ∀ᵢ{ 𝛆ᵢ = 𝛆ₕ }
   ~ 𝛆ₕ𝛍ₕ + 𝑾ᵢ𝛅ⁱ
   ~ 𝛆ₕ𝛍ₕ + 𝑾ᵢ𝛆ⁱ𝛍ⁱ(1-𝐚ⁱ)𝐚ⁱ
   ~ 𝛆ₕ(𝛍ₕ + 𝑾ᵢ𝛍ⁱ(1-𝐚ⁱ)𝐚ⁱ)
# Notice that:
0 < 𝐚 < 1
0 < a(1-a) < 0.25 = ¼
# So there's an upper bound for 𝐞ₕ:
|𝐞ₕ| < 𝛆ₕ(𝛍ₕ + ¼|𝑾ᵢ|𝛍ⁱ) # Weight may be negative, so need absolute value.
|𝐞ₕ| < 𝛆ₕ * (𝛍ₕ + (¼ * ∑ᵢ(|𝑾ₕᵢ| * 𝛍ᵢ)))
```
## Explicit propagation of errors level 2
```
𝐯ₕ := bₕ + ∑ᵢ(𝑾ₕᵢ * 𝐚ᵢ)
𝐯ₕ + 𝐞ₕ := (bₕ + 𝛆ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝛆ᵢ) * (𝐚ᵢ + 𝛅ᵢ))
𝐯ᵢ + 𝐞ᵢ := (bᵢ + 𝛆ᵢ) + ∑ⱼ((𝑾ᵢⱼ + 𝛆ⱼ) * (𝐚ⱼ + 𝛅ⱼ))
𝐚ᵢ + 𝛅ᵢ := ⎡(𝐯ᵢ + 𝐞ᵢ)
        = ⎡((bᵢ + 𝛆ᵢ) + ∑ⱼ((𝑾ᵢⱼ + 𝛆ⱼ) * (𝐚ⱼ + 𝛅ⱼ)))
        = ⎡(bᵢ + 𝛆ᵢ + ∑ⱼ(𝑾ᵢⱼ*𝐚ⱼ + 𝛆ⱼ*𝐚ⱼ + 𝑾ᵢⱼ*𝛅ⱼ + 𝛆ⱼ*𝛅ⱼ))
        = ⎡(bᵢ + 𝛆ᵢ + 𝑾ᵢⱼ𝐚ʲ + 𝛆ⱼ𝐚ʲ + 𝑾ᵢⱼ𝛅ʲ + 𝛆ⱼ𝛅ʲ)
        = ⎡(bᵢ + 𝛆ᵢ + 𝑾ᵢⱼ𝐚ʲ + 𝛆ⱼ𝐚ʲ + 𝑾ᵢⱼ𝛅ʲ) # 𝛆𝛅  vanishes
        = ⎡(bᵢ + 𝑾ᵢⱼ𝐚ʲ + 𝛆ᵢ + 𝛆ⱼ𝐚ʲ + 𝑾ᵢⱼ𝛅ʲ)
        = ⎡(bᵢ + 𝑾ᵢⱼ𝐚ʲ + 𝛆ⱼ + 𝛆ⱼ𝐚ʲ + 𝑾ᵢⱼ𝛅ʲ) # All 𝛆 are the same
        = ⎡(bᵢ + 𝑾ᵢⱼ𝐚ʲ + 𝛆(1 + ∑𝐚ⱼ) + 𝑾ᵢⱼ𝛅ʲ)
        = ⎡(bᵢ + 𝑾ᵢⱼ𝐚ʲ + 𝛆𝛍ⱼ + 𝑾ᵢⱼ𝛅ʲ)
        ~ 𝐚ᵢ + (𝛆𝛍ⱼ + 𝑾ᵢⱼ𝛅ʲ)(1-𝐚ᵢ)𝐚ᵢ
𝐚ᵢ + 𝛅ᵢ ~ 𝐚ᵢ + (𝛆𝛍ⱼ + ∑ⱼ(𝑾ᵢ * ⱼ𝛅ⱼ)) * (1 - 𝐚ᵢ) * 𝐚ᵢ
𝛅ᵢ ~ (𝛆𝛍ⱼ + ∑ⱼ(𝑾ᵢⱼ * 𝛅ⱼ)) * (1 - 𝐚ᵢ) * 𝐚ᵢ
𝛅ᵢ ~ (𝛆𝛍ⱼ+𝑾ᵢⱼ𝛅ʲ)(1-𝐚ᵢ)𝐚ᵢ
𝛅ᵢ ~ 𝛆𝛍ⱼ(1-𝐚ᵢ)𝐚ᵢ + 𝑾ᵢⱼ𝛅ʲ(1-𝐚ᵢ)𝐚ᵢ
# Consider the case where the j-th level is error free input:
𝛅ᵢ ~ 𝛆𝛍ⱼ(1-𝐚ᵢ)𝐚ᵢ # 𝛅ʲ is zero
𝐯ₕ + 𝐞ₕ := (bₕ + 𝛆ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝛆ᵢ) * (𝐚ᵢ + 𝛅ᵢ))
        ~ (bₕ + 𝛆ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝛆ᵢ) * (𝐚ᵢ + 𝛆𝛍ⱼ(1-𝐚ᵢ)𝐚ᵢ))
        ~ bₕ + 𝛆ₕ + 𝑾ₕᵢ(𝐚ⁱ + 𝛆𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ) + 𝛆ᵢ(𝐚ⁱ + 𝛆𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ)
        ~ bₕ + 𝛆ₕ + 𝑾ₕᵢ𝐚ⁱ + 𝛆𝑾ₕᵢ𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ + 𝛆ᵢ(𝐚ⁱ + 𝛆𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ)
        ~ 𝐯ₕ + 𝛆 + 𝛆𝑾ₕᵢ𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ + 𝛆ᵢ(𝐚ⁱ + 𝛆𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ)
        ~ 𝐯ₕ + 𝛆 + 𝛆𝑾ₕᵢ𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ + 𝛆ᵢ𝐚ⁱ # 𝛆² vanishes
        ~ 𝐯ₕ + 𝛆𝑾ₕᵢ𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ + 𝛆 + 𝛆ᵢ𝐚ⁱ
        ~ 𝐯ₕ + 𝛆𝑾ₕᵢ𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ + 𝛆(1+∑𝐚ᵢ)
        ~ 𝐯ₕ + 𝛆𝑾ₕᵢ𝛍ⱼ(1-𝐚ⁱ)𝐚ⁱ + 𝛆𝛍ᵢ
        ~ 𝐯ₕ + 𝛆∑𝛎ᵢ + 𝛆𝛍ᵢ
𝐞ₕ ~ 𝛆∑𝛎ᵢ + 𝛆𝛍ᵢ
𝛆 ~ 𝐞ₕ / (𝛍ᵢ + ∑𝛎ᵢ)
𝛎ᵢ := 𝑾ₕᵢ𝛍ⱼ(1-𝐚ᵢ)𝐚ᵢ
```
