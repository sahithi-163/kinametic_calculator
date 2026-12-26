# Kinematic Calculator (C)

A menu-driven C program to solve missing kinematic quantities (**distance**, **speed**, **time**) and compute **fuel mileage** and **trip fuel cost** with input validation.

## Formulas
- **Distance:** `distanceKm = speedKmh * timeHours`
- **Speed:** `speedKmh = distanceKm / timeHours` (`timeHours > 0`)
- **Time:** `timeHours = distanceKm / speedKmh` (`speedKmh > 0`)
- **Fuel Mileage:** `mileage = distanceKm / fuelLiters` (`fuelLiters > 0`)
- **Trip Fuel Cost:** `tripCost = fuelLiters * fuelPrice`

## Variables Used
- `double distanceKm`
- `double timeHours`
- `double speedKmh`
- `double fuelLiters`
- `double fuelPrice`
- `double mileage`
- `double tripCost`

## Compile & Run
```bash
gcc -Wall -Wextra -Werror kinematic_calculator.c -o kinematic_calculator
./kinematic_calculator
