When summoning using Foundry Summons, you can provide the following arguments to the `foundrySummons.openMenu`.

| Property | Default | Description | 
| -------- | ------- | ----------- |
| sourceTokens | canvas.tokens.ownedTokens | Provide a list of token documents that are available as possible summoners. | 
| creatures | [loadPacks()](https://github.com/MrVauxs/foundry-summons/blob/main/src/summon/menu/loadPacks.js) | The list of creatures you can summon. The list of things you can input are described below the table. | 
| location | [warpgate.crosshairs.show()](https://github.com/MrVauxs/foundry-summons/blob/main/src/summon/menu/SummoningMenu.svelte#L142) | The location of the summoned token. Should be an object with `x` and `y` coordinates at least, preferably a Template document. |
| amount | { value: 1, locked: false } | How many creatures you want to summon and whether it is configurable inside the menu or not. | 
| filters | - | An array of objects that filters the `creatures` array. [Examples](https://github.com/MrVauxs/foundry-summons/blob/main/src/summon/menu/defaultFilters.js). |
| sorting | [Alphabetical](https://github.com/MrVauxs/foundry-summons/blob/1e48bed206597ab48e50fe1dd16a99f297e5a02a/src/summon/menu/SummoningMenu.svelte#L26-L29) + [System Defaults](https://github.com/MrVauxs/foundry-summons/blob/main/src/summon/menu/defaultSorting.js) | Sorting Methods for creatures. |
| updates | - | [warpgate's Spawning Options](https://trioderegion.github.io/warpgate/global.html#Shorthand). |
| options | { defaultFilters: true, defaultSorting: true, noAnimation: false } | |
| options.defaultFilters | true | Whether to include the default system + settings filters (such as filtering out image-less creatures). |
| options.defaultSorting | true | As above but for sorting. |
| options.noAnimation | false | Disables animations if true, causing the token to spawn with 0 opacity. Use it when adding your own one-off animations. |
| options.autoPick | undefined | If true, skips the summoning menu and goes directly to picking a location and summoning if there is only one creature to summon. |


# Filters
```js
{
    name: string,
    function: (creaturesArray) => creaturesArray.filter(x => x),
    locked: boolean
}
```

# Creatures
The property allows for the following:
- CompendiumCollection
- String of an imported Actor's Name ("Zombie Shambler")
- String of an imported Actor's ID
- String of a world Folder's name, containing creatures
- Array of Any of the Above
- `undefined` or `false` will cause Foundry Summons to load the default array.