# Parametric life table model


| Law                | μₓ (force of mortality)         | S₀(x) (survival function)         | ₜpₓ (t-year survival)                  | qₓ (annual mortality rate)           |
|--------------------|---------------------------------|------------------------------------|----------------------------------------|--------------------------------------|
| **Constant Force** | λ                         | exp(-λx)                  | exp(-λt)                         | 1 - exp(-λ)                     |
| **Gompertz**       | B·Cˣ                      | exp(-B·(Cˣ - 1)/ln(C))    | exp(-B·(Cˣ·(Cᵗ - 1)/ln(C)))      | 1 - exp(-B·(Cˣ·(C - 1)/ln(C)))  |
| **Makeham**        | A + B·Cˣ                  | exp(-A·x - B·(Cˣ - 1)/ln(C)) | exp(-A·t - B·(Cˣ·(Cᵗ - 1)/ln(C))) | 1 - exp(-A - B·(Cˣ·(C - 1)/ln(C))) |
| **De Moirve**      | 1/(ω - x)                 | 1 - x/ω                    | (1 - (x + t)/ω) / (1 - x/ω)      | 1/(ω - x)                       |

*λ, A, B, C* : Law parameters

x: Age

t: Time (years)

ω: maximum age in table