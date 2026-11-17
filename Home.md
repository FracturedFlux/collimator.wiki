# Disclaimer
Collimator will not work for translated text, or really text of any kind. It is only intended to be used with custom font sprite displays, meaning actionbar text can't coexist with it.

# Usage

## Setting
(functions `collimator:api/set` and `collimator:api/macro/set`)
Sets the value of the given display. Does not need to be run every tick for the display to work, the library does that itself. Should only be used when the display needs to be visually updated.

### Arguments:

### `id` (string)
The unique identifier for the display. Follows the same rules as command storage naming, where it doesn't have to be namespaced correctly, and doesn't reference any registry, but namespacing is still important as it has to be unique.

### `value` (text component)
Your actionbar display exactly as it would be written in a /title command. Displays should be tested as a title command beforehand anyway, to make sure it looks how you want it to look.

### `width` (integer)
The exact amount of pixels the display takes up horizontally. This NEEDS to be exact, or it will break everyone else's displays too. For example, if your display is the exact width of the player's hotbar, `width` would be `180`.

## Setting
(functions `collimator:api/remove` and `collimator:api/macro/remove`)
Removes the given display

### Arguments:

### `id` (string)
The unique identifier for the display. See above.

# Argument Usage
Arguments can be passed in through 2 methods, storage and macro. 

## Storage 
(functions `collimator:api/set` and `collimator:api/remove`)

Arguments are passed into command storage, in `collimator:storage args`.

Example:
```mcfunction
data modify storage collimator:storage args.id set value "foo:bar"
data modify storage collimator:storage args.value set value <text component>
data modify storage collimator:storage args.width set value <width>

function collimator:api/set
```

## Macro
(functions `collimator:api/macro/set` and `collimator:api/macro/remove`)

Arguments are passed into a macro, in `args`.

Example:
```mcfunction
function collimator:api/macro/set {args:{id:"foo:bar",value:<text component>,width:<width>}}
```


