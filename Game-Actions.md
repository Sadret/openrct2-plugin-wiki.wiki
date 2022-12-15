## Introduction to Game Actions

Game actions constitute the internal interface between the human player and the game state. Every action of the player that results in a change of the game state creates and executes a game action in OpenRCT2's game engine. Here, the game state of a scenario is seen as the map, including all elements and entities on it, and all scenario-specific settings and values, for example the amount of money the player has, or the advertising campaigns that are currently running. Not part of the game state are general settings like the sound volume or the game's language, and the view that the player has, for example which windows are open or in which camera perspective the main viewport is.

**Player interactions that trigger a game action:**
- Placing or removing tracks, scenery, paths, banners or walls.
- Raising or lowering the surface, or changing it's texture.
- Starting a marketing campaign.
- Taking up or paying back a loan.
- Changing the research settings.
- Changing the price of a ride, a shop item or the park entrance fee.
- Hiring and firing staff, changing their orders or patrol area.
- ...

**Player interactions that do not trigger a game action:**
- Rotating or zooming the camera.
- Opening a window.
- Changing the sound volume.
- Changing the language of the game, or the units.
- ...

Although plugins usually have a way to directly change the game state without going through game actions, in most cases game actions should be the default way how plugins interact with the game state. The big advantages are:
- Validation of the game state and the action's parameters, e.g. collision checking for place actions.
- Automatic money spending for all actions that have a cost associated with them.
- Multiplayer safety with no additional expense.
- No way to screw up the game state in a way that cannot be fixed from within the game.

## Calling Game Actions

Usually, calling game actions is done in two phases: First, the action is queried. The game checks if it is valid to execute the action in the current game state, but the action is not executed yet. If the action is invalid, then the query returns an explanation why this is the case. Otherwise, it returns information about the action, for example the associated costs. In the second step, the action is actually executed. Note that before the execution, the action is validated again. The difference to the first phase is that in case of an invalid action, an error is displayed to the player.

![action error message](https://github.com/Sadret/openrct2-plugin-wiki/blob/master/images/action_error.png?raw=true)

In the plugin API, the methods for querying and executing game actions are `context.queryAction` and `context.executeAction`, respectively. They have 2-3 parameters:
1. [required] The action name / identifier.
2. [required] The action arguments.
3. [optional] A callback function that yields information about the success of the action and about money spendings.

All action names and their arguments can be found in the openrct2.d.ts file.

### Code

<details>
<summary>Querying a game action:</summary>

```javascript
context.queryAction(
	"footpathplace", {
		x: 2464,
		y: 2272,
		z: 128,
		object: 0,
		railingsObject: 0,
		direction: 255,
		slope: 0,
		constructFlags: 0
	},
	function(result) {
		console.log(result);
	}
);

// console output:
{
	error: 0,
	cost: 120,
	expenditureType: 3
}
```
</details>
<details>
<summary>Executing a game action:</summary>

```javascript
context.executeAction(
	"footpathplace", {
		x: 2464,
		y: 2272,
		z: 128,
		object: 0,
		railingsObject: 0,
		direction: 255,
		slope: 0,
		constructFlags: 0
	},
	function(result) {
		console.log(result);
	}
);

// console output:
{
	error: 0,
	cost: 120,
	expenditureType: 3
}
```
</details>
<details>
<summary>Combined query and execute:</summary>

```javascript
var action = "footpathplace";
var args = {
	x: 2464,
	y: 2272,
	z: 128,
	object: 0,
	railingsObject: 0,
	direction: 255,
	slope: 0,
	constructFlags: 0
};
context.queryAction(action, args, function(result) {
	if (!result.error)
		context.executeAction(action, args);
	else
		; // handle failed action
});
```
</details>

## Custom Actions
[TODO]

## Action Hooks
[TODO]