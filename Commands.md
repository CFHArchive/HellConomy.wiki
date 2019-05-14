# About
HellConomyoffers various built-in commands to provide servers with an experience that is not only user-friendly, but powerful for administrators.

# Commands
All commands provided within HellConomy.

### /account
##### About: All commands focused around account maintenance.


| Command                                                                       | Permission          | Description                                                                           |
|-------------------------------------------------------------------------------|---------------------|---------------------------------------------------------------------------------------|
| account create | hellconomy.account.create | Creates a new account. |
| account delete | hellconomy.account.delete | Deletes an account.    |
| account import | hellconomy.account.import | Imports account balances from an extracted.yml file. |

### /money
##### About: All commands that used to interact with the server's money system.
##### Shortcuts: /money balance(/bal, /balance), /money pay(/pay), /money top(/baltop)


| Command                                                                       | Permission          | Description                                                                           |
|-------------------------------------------------------------------------------|---------------------|---------------------------------------------------------------------------------------|
| money balance [world] | hellconomy.money.balance | Displays your current holdings. |
| money give \<player\> \<amount\> [world] | hellconomy.money.give | Adds money into your economy, and gives it to a player. |
| money other \<player\> | hellconomy.money.other| Displays the holdings of another player. |
| money pay \<player\> \<amount\> | hellconomy.money.pay | Use some of your holdings to pay another player. |
| money set \<player\> \<amount\> [world] | hellconomy.money.set | Set the holdings of a player. |
| money take \<player\> \<amount\> [world] | hellconomy.money.take | Removes money from your economy, specifically from a player's balance. |
| money top [page] | hellconomy.money.top | A list of players with the highest balances. [page] The page number to view. Defaults to 1. |

### Miscellaneous Commands
##### About: All commands that don't fit into the other categories.


| Command                                                                       | Permission          | Description                                                                           |
|-------------------------------------------------------------------------------|---------------------|---------------------------------------------------------------------------------------|
| convert <old> | hellconomy.convert | Converts balances from another economy plugin to HellConomy. |

