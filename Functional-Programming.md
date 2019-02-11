### Only final data structures

The final properties were used in all models in the system. Even when we want to add new property to an object, we create a deep copy of it with new desired parameters: [Example](https://github.com/ValeriyaKaleriya/Nutrition-Counter/tree/master/src/main/java/edu/beuth/nutrition/models)


### (Mostly) side effect free functions

All functions are side effect free: [Example](https://github.com/ValeriyaKaleriya/Nutrition-Counter/blob/master/src/main/java/edu/beuth/nutrition/services/CalculatorService.java)


### The use of higher order functions

Here you can find an [example](https://github.com/ValeriyaKaleriya/Nutrition-Counter/blob/master/src/main/java/edu/beuth/nutrition/services/CalculatorService.java) of this kind.

“CalculateIngredientCalories” in here we're passing a lambda function: [Example](https://github.com/ValeriyaKaleriya/Nutrition-Counter/blob/master/src/main/java/edu/beuth/nutrition/services/CalculatorService.java)


### Functions as parameters and return values

“CalculateIngredientCalories” in here we're passing a lambda function: [Example](https://github.com/ValeriyaKaleriya/Nutrition-Counter/blob/master/src/main/java/edu/beuth/nutrition/services/CalculatorService.java)

### Use clojures / anonymous functions

In calculateCalories we have a lambda function which is anonymous: [Example](https://github.com/ValeriyaKaleriya/Nutrition-Counter/blob/master/src/main/java/edu/beuth/nutrition/services/CalculatorService.java)