# About
HellConomy offers conversion from 33 other economy plugins through the Conversion Module.

# How to Convert from The New Economy
Conversion from The New Economy is not the same as below. Instead, use /tne extract with TNE running, and then use /account import with HellConomy running.

# How To Use
Before starting please backup your old economy's database.

To use, simply install the Conversion Module, and run once. After the first run
a file called convert.yml will appear to allow you to configure your old plugin's
database settings. After configuring, if your old plugin used flatfile, SQLite, or H2 please
place the file in your /plugins/HellConomy directory or set `Conversion.File` in
convert.yml to `../<old plugin directory>/<file>`. After this, simply start your server back up, or
reload your conversion module and type the command /convert <old plugin name>. Your old
balances will be exported to extracted.yml, and automatically restored to your HellConomy database. Please note: This process may take awhile to complete depending upon the size of your old economy database.

# Supported
The official list of plugins supported for conversion.

- AdvancedEconomy
- BasicEconomy
- BConomy
- BEconomy
- Blings
- BOSEconomy
- CraftConomy
- DevCoinSystem
- EasyCoins
- ECEconomy
- EconomyAPI
- EcoPlugin
- EcoSystem
- EssentialsEco
- FeatherEconomy
- FeConomy
- GemsEconomy
- gMoney
- iConomy
- Meep
- Meller
- MineCoin
- MineCoinsYML
- MineConomy
- MinetopiaEconomy
- MoConomy
- RealEconomy
- SaveEconomy
- SimpleConomy
- SimplisticEconomy
- SQLConomy
- SwiftEconomy
- TokensEconomy
- TownyEco
- XConomy