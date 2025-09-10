# Displayable Classes

## AdventureStore

Constructor for the `adventure` store which holds all [[Configuration Options]] and state variables.

## AdventureNineSliceFrame

A simple Nine Slice displayable for rectangular backgounds which retrieves its margin data from `adventure.margins`, and allows for child content. Used for [[Choice Menu|Choice Menus]] prompts and [[Toolbar]] background.

# Internal Classes

## AdventureGetMousePosition

Used internally by the `[[adventure_interaction|Screens/adventure_interaction]]` screen for tracking mouse interactions.

## AdventureBaseConditionProcessor

Used internally by `adventure_check_condition` and `adventure_validate_condition`.

## AdventureConditionValidator

Used internally by `adventure_validate_condition`

## AdventureConditionEvaluator

Used internal by `adventure_check_condition`
