A String used to specify the operation used for [Value Modifiers](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type)).

| Note |
| ---- |
| The listed values are ordered based on the order of priority; with `add_base_early` being applied before the other modifiers and `set_total` being applied last. |

## Settings

## Base Phase

| Operation | Formula | Description |
| ----------- | ----------- | ----------- |
| add_base_early | NewBase = Base + Value | Adds the modifier value to the base value. |
| multiply_base_additive | NewBase = Base + (Base * Value) | Adds the base value multiplied by the modifier value to the current base value. |
| multiply_base_multiplicative | NewBase = Base * (1 + Value) | Multiplies the current base value by 1 plus the modifier value. |
| add_base_late | NewBase = Base + Value | Adds the modifier value to the base value, after multiplicative base modifiers. |
| min_base | NewBase = max(Base, Value) | Sets the bigger value between the base value and the modifier value as the new base value. |
| max_base | NewBase = min(Base, Value) | Sets the smaller value between the base value and the modifier value as the new base value. |
| set_base | NewBase = Value | Sets the modifier value as the new base value. |

## Total Phase

| Operation | Formula | Description |
| ----------- | ----------- | ----------- |
| add_total_early | NewTotal = Total + Value | Adds the modifier value to the total value. |
| multiply_total_additive | NewTotal = Total + (TotalBase * Value) | Adds the total base value multiplied by the modifier value to the current total value. |
| multiply_total_multiplicative | NewTotal = Total * (1 + Value) | Multiplies the total value by 1 plus the modifier value. |
| add_total_late | NewTotal = Total + Value | Adds the modifier value to the total value, after multiplicative total modifiers. |
| min_total | NewTotal = max(Total, Value) | Sets the bigger value between the total value and the modifier value as the new total value. |
| max_total | NewTotal = min(Total, Value) | Sets the smaller value between the total value and the modifier value as the new total value. |
| set_total | NewTotal = Value | Sets the modifier value as the new total value. |