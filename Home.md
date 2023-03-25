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

* ∑ₙ(𝑾ₙ*𝒂ₙ) = 𝑾ₙ𝒂ⁿ = 𝑾𝒂

Be aware of these rules.
Nonetheless, I start and end with the explicit notation.

## Style

Referencing Wikipedia's
[Mathematical operators and symbols in Unicode](https://en.wikipedia.org/wiki/Mathematical_operators_and_symbols_in_Unicode)
and
[Unicode subscripts and superscripts:](https://en.wikipedia.org/wiki/Unicode_subscripts_and_superscripts)

* Small(a..z): variables
* Bold italic capital(𝑨..𝒁): multi-indexed variables, matrices.
* Bold italic small(𝒂..𝒛): single-indexed variables, vectors.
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
𝒂ₕ := ⎡(𝒃ₕ + ∑ᵢ(𝑾ₕᵢ * 𝒂ᵢ))
   = ⎡ 𝒃ₕ+𝑾ᵢ𝒂ⁱ
⎦𝒂ₕ = 𝒃ₕ+𝑾ᵢ𝒂ⁱ
⎦(𝒂ₕ) = 𝒃ₕ + ∑ᵢ(𝑾ₕᵢ * 𝒂ᵢ)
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
𝒗ₕ := ⎦(𝒂ₕ)
𝒗 = ⎦𝒂
# Error in ouput value from errors in bias and weights:
𝒗ₕ + 𝒆ₕ := (𝒃ₕ + 𝜺ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝜺ᵢ) * 𝒂ᵢ)
𝒗+𝒆 = 𝒃+𝜺 + (𝑾+𝜺)ᵢ𝒂ⁱ
𝒆 = 𝒃+𝜺 + (𝑾+𝜺)ᵢ𝒂ⁱ - 𝒗
𝒆 = 𝒃 + 𝜺 + 𝑾ᵢ𝒂ⁱ + 𝜺ᵢ𝒂ⁱ - 𝒗
𝒆 = 𝜺 + 𝜺ᵢ𝒂ⁱ + 𝒃 + 𝑾ᵢ𝒂ⁱ - 𝒗
𝒆 = 𝜺 + 𝜺ᵢ𝒂ⁱ + 𝒗 - 𝒗
𝒆 = 𝜺 + 𝜺ᵢ𝒂ⁱ
𝒆ₕ = 𝜺ₕ + 𝜺ᵢ𝒂ⁱ
# Assume equipartition of errors:
∀ᵢ{ 𝜺ᵢ = 𝜺ₕ } # TODO: switch 𝜺ₕ to a derived constant scalar
𝒆ₕ = 𝜺ₕ + 𝜺ₕ∑𝒂ᵢ
𝒆ₕ = 𝜺ₕ(1 + ∑𝒂ᵢ)
𝜺ₕ = 𝒆ₕ / (1 + ∑𝒂ᵢ)
# Mu
𝝁ₕ := 1 + ∑ᵢ(𝒂ᵢ)
𝝁 = 1+∑𝒂
𝜺ₕ = 𝒆ₕ / 𝝁ₕ
𝜺 = 𝒆/𝝁
𝒆 = 𝜺𝝁
# Activation error
𝒂ₕ + 𝜹ₕ = ⎡(𝒗ₕ + 𝒆ₕ)
𝒂+𝜹 = ⎡ 𝒗+𝒆
    ~ ⎡𝒗+𝒆(1-𝒂)𝒂
    ~ 𝒂+𝒆(1-𝒂)𝒂
𝒂ₕ + 𝜹ₕ ~ 𝒂ₕ + (𝒆ₕ * (1 - 𝒂ₕ) * 𝒂ₕ)
𝜹ₕ ~ 𝒆ₕ * (1 - 𝒂ₕ) * 𝒂ₕ
𝜹 ~ 𝒆(1-𝒂)*𝒂
𝜹 ~ 𝜺𝝁(1-𝒂)*𝒂
𝜹ₕ ~ 𝜺ₕ * 𝝁ₕ * (1-𝒂ₕ) * 𝒂ₕ
```
## Propagation of errors level 2
```
# Error in ouput value from errors in bias and weights and activation:
𝒗ₕ + 𝒆ₕ := (𝒃ₕ + 𝜺ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝜺ᵢ) * (𝒂ᵢ + 𝜹ᵢ))
𝒗+𝒆 = 𝒃+𝜺 + ∑(𝑾+𝜺)(𝒂+𝜹)
    = 𝒃+𝜺 + ∑(𝑾𝒂+𝑾𝜹 + 𝜺𝒂+𝜺𝜹)
    = 𝒃+𝜺 + ∑(𝑾𝒂+𝑾𝜹 + 𝜺𝒂+𝜺²𝝁(1-𝒂ₕ)𝒂ₕ)
# 𝜺² is vanishingly small...
𝒗+𝒆 ~ 𝒃+𝜺 + ∑(𝑾𝒂+𝑾𝜹 + 𝜺𝒂)
    ~ 𝒃+𝑾ᵢ𝒂ⁱ + 𝜺+𝑾ᵢ𝜹ⁱ+𝜺ᵢ𝒂ⁱ
    ~ 𝒗 + 𝜺+𝑾ᵢ𝜹ⁱ+𝜺ᵢ𝒂ⁱ
𝒆 ~ 𝜺+𝑾ᵢ𝜹ⁱ+𝜺ᵢ𝒂ⁱ
𝒆ₕ ~ 𝜺ₕ + 𝑾ᵢ𝜹ⁱ + 𝜺ᵢ𝒂ⁱ
   ~ 𝜺ₕ + 𝜺ᵢ𝒂ⁱ + 𝑾ᵢ𝜹ⁱ
   ~ 𝜺ₕ(1+∑𝒂ᵢ) + 𝑾ᵢ𝜹ⁱ # ∀ᵢ{ 𝜺ᵢ = 𝜺ₕ }
   ~ 𝜺ₕ𝝁ₕ + 𝑾ᵢ𝜹ⁱ
   ~ 𝜺ₕ𝝁ₕ + 𝑾ᵢ𝜺ⁱ𝝁ⁱ(1-𝒂ⁱ)𝒂ⁱ
   ~ 𝜺ₕ(𝝁ₕ + 𝑾ᵢ𝝁ⁱ(1-𝒂ⁱ)𝒂ⁱ)
# Notice that:
0 < 𝒂 < 1
0 < a(1-a) < 0.25 = ¼
# So there's an upper bound for 𝒆ₕ:
|𝒆ₕ| < 𝜺ₕ(𝝁ₕ + ¼|𝑾ᵢ|𝝁ⁱ) # Weight may be negative, so need absolute value.
|𝒆ₕ| < 𝜺ₕ * (𝝁ₕ + (¼ * ∑ᵢ(|𝑾ₕᵢ| * 𝝁ᵢ)))
```
## Explicit propagation of errors level 2
```
𝒗ₕ := 𝒃ₕ + ∑ᵢ(𝑾ₕᵢ * 𝒂ᵢ)
𝒗ₕ + 𝒆ₕ := (𝒃ₕ + 𝜺ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝜺ᵢ) * (𝒂ᵢ + 𝜹ᵢ))
𝒗ᵢ + 𝒆ᵢ := (𝒃ᵢ + 𝜺ᵢ) + ∑ⱼ((𝑾ᵢⱼ + 𝜺ⱼ) * (𝒂ⱼ + 𝜹ⱼ))
𝒂ᵢ + 𝜹ᵢ := ⎡(𝒗ᵢ + 𝒆ᵢ)
        = ⎡((𝒃ᵢ + 𝜺ᵢ) + ∑ⱼ((𝑾ᵢⱼ + 𝜺ⱼ) * (𝒂ⱼ + 𝜹ⱼ)))
        = ⎡(𝒃ᵢ + 𝜺ᵢ + ∑ⱼ(𝑾ᵢⱼ*𝒂ⱼ + 𝜺ⱼ*𝒂ⱼ + 𝑾ᵢⱼ*𝜹ⱼ + 𝜺ⱼ*𝜹ⱼ))
        = ⎡(𝒃ᵢ + 𝜺ᵢ + 𝑾ᵢⱼ𝒂ʲ + 𝜺ⱼ𝒂ʲ + 𝑾ᵢⱼ𝜹ʲ + 𝜺ⱼ𝜹ʲ)
        = ⎡(𝒃ᵢ + 𝜺ᵢ + 𝑾ᵢⱼ𝒂ʲ + 𝜺ⱼ𝒂ʲ + 𝑾ᵢⱼ𝜹ʲ) # 𝜺𝜹  vanishes
        = ⎡(𝒃ᵢ + 𝑾ᵢⱼ𝒂ʲ + 𝜺ᵢ + 𝜺ⱼ𝒂ʲ + 𝑾ᵢⱼ𝜹ʲ)
        = ⎡(𝒃ᵢ + 𝑾ᵢⱼ𝒂ʲ + 𝜺ⱼ + 𝜺ⱼ𝒂ʲ + 𝑾ᵢⱼ𝜹ʲ) # All 𝜺 are the same
        = ⎡(𝒃ᵢ + 𝑾ᵢⱼ𝒂ʲ + 𝜺(1 + ∑𝒂ⱼ) + 𝑾ᵢⱼ𝜹ʲ)
        = ⎡(𝒃ᵢ + 𝑾ᵢⱼ𝒂ʲ + 𝜺𝝁ⱼ + 𝑾ᵢⱼ𝜹ʲ)
        ~ 𝒂ᵢ + (𝜺𝝁ⱼ + 𝑾ᵢⱼ𝜹ʲ)(1-𝒂ᵢ)𝒂ᵢ
𝒂ᵢ + 𝜹ᵢ ~ 𝒂ᵢ + (𝜺𝝁ⱼ + ∑ⱼ(𝑾ᵢ * ⱼ𝜹ⱼ)) * (1 - 𝒂ᵢ) * 𝒂ᵢ
𝜹ᵢ ~ (𝜺𝝁ⱼ + ∑ⱼ(𝑾ᵢⱼ * 𝜹ⱼ)) * (1 - 𝒂ᵢ) * 𝒂ᵢ
𝜹ᵢ ~ (𝜺𝝁ⱼ+𝑾ᵢⱼ𝜹ʲ)(1-𝒂ᵢ)𝒂ᵢ
𝜹ᵢ ~ 𝜺𝝁ⱼ(1-𝒂ᵢ)𝒂ᵢ + 𝑾ᵢⱼ𝜹ʲ(1-𝒂ᵢ)𝒂ᵢ
# Consider the case where the j-th level is error free input:
𝜹ᵢ ~ 𝜺𝝁ⱼ(1-𝒂ᵢ)𝒂ᵢ # 𝜹ʲ is zero
𝒗ₕ + 𝒆ₕ := (𝒃ₕ + 𝜺ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝜺ᵢ) * (𝒂ᵢ + 𝜹ᵢ))
        ~ (𝒃ₕ + 𝜺ₕ) + ∑ᵢ((𝑾ₕᵢ + 𝜺ᵢ) * (𝒂ᵢ + 𝜺𝝁ⱼ(1-𝒂ᵢ)𝒂ᵢ))
        ~ 𝒃ₕ + 𝜺ₕ + 𝑾ₕᵢ(𝒂ⁱ + 𝜺𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ) + 𝜺ᵢ(𝒂ⁱ + 𝜺𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ)
        ~ 𝒃ₕ + 𝜺ₕ + 𝑾ₕᵢ𝒂ⁱ + 𝜺𝑾ₕᵢ𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ + 𝜺ᵢ(𝒂ⁱ + 𝜺𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ)
        ~ 𝒗ₕ + 𝜺 + 𝜺𝑾ₕᵢ𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ + 𝜺ᵢ(𝒂ⁱ + 𝜺𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ)
        ~ 𝒗ₕ + 𝜺 + 𝜺𝑾ₕᵢ𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ + 𝜺ᵢ𝒂ⁱ # 𝜺² vanishes
        ~ 𝒗ₕ + 𝜺𝑾ₕᵢ𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ + 𝜺 + 𝜺ᵢ𝒂ⁱ
        ~ 𝒗ₕ + 𝜺𝑾ₕᵢ𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ + 𝜺(1+∑𝒂ᵢ)
        ~ 𝒗ₕ + 𝜺𝑾ₕᵢ𝝁ⱼ(1-𝒂ⁱ)𝒂ⁱ + 𝜺𝝁ᵢ
        ~ 𝒗ₕ + 𝜺∑𝝂ᵢ + 𝜺𝝁ᵢ
𝒆ₕ ~ 𝜺∑𝝂ᵢ + 𝜺𝝁ᵢ
𝜺 ~ 𝒆ₕ / (𝝁ᵢ + ∑𝝂ᵢ)
𝝂ᵢ := 𝑾ₕᵢ𝝁ⱼ(1-𝒂ᵢ)𝒂ᵢ
```
