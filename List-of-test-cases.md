|Test Case ID| Name | Description | Requirement ID|
|--|------|-------------|---------|
|TC_01|testAddDuplicateRecipe()|Test added duplicate recipe in the coffee maker|R_02|
|TC_02|testAddRecipeMoreThanExceedAmount()|Test added recipe over three times|R_02|
|TC_03|testDeleteRecipe()|Test to delete recipe in the coffee maker|R_03|
|TC_04|testDeleteRecipeWhenRecipeBookIsEmpty()|Test to delete recipe when the recipe book is empty|R_03|
|TC_05|testDeleteRecipeWithNegativeIndexRecipe()|Test to delete recipe when the index is negative|R_03|
|TC_06|testDeleteRecipeWithOutOfBoundIndexRecipe()|Test to delete recipe when the index is out of bound|R_03|
|TC_07|testEditRecipe()|Test to edit recipe in the coffee maker|R_04|
|TC_08|testEditRecipeWhenRecipeBookIsEmpty()|Test to edit recipe when the recipe book is empty|R_04|
|TC_09|testEditRecipeWithNegativeIndexRecipe()|Test to edit recipe when the index is negative|R_04|
|TC_10|testEditRecipeWithOutOfBoundIndexRecipe()|Test to edit recipe when the index is out of bound|R_04|
|TC_11|testAddInventory()|Test to add an inventory for the coffee maker|R_05|
|TC_12|testAddInventoryException()|Test to add an exception cases for an inventory|R_05|
|TC_13|testCheckInventory()|Test to check the quantity of an inventory|R_06|
|TC_14|testNotEnoughInventory()|Test to check that there is enough inventory to make a coffee|R_06|
|TC_15|testMakeCoffee()|Test to check the payment of coffee|R_07|
|TC_16|testPaidLessThanCoffeeCost()|Test to check that we will get our money back when our money is not enough to purchase a coffee|R_07|
|TC_17|testPaidEqualToCoffeeCost()|Test to check that we will not get a change back|R_07|
|TC_18|testPaidMoreThanCoffeeCost()|Test to check that we will get a change back|R_07|
|TC_19|testMakeCoffeeWithNegativeIndexRecipe()|Test to make a coffee when the index is negative|R_07|
|TC_20|testMakeCoffeeWithOutOfBoundIndexRecipe()|Test to make a coffee when the index is out of bound|R_07|
|TC_21|testMakeCoffeeWithNullRecipe()|Test to make a coffee when we input the null recipe|R_07|
|TC_22|testSetChocolate()|Test to check if the amount of chocolate is added correctly|