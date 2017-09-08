# Top-Level Constructor

## IapList(...)

Return a list of IAP items (```IapConsumable()``` and/or ```IapProduct()```), in the form required for ```iap_activate()```.

### Example
```
my_products = IapList(
  IapConsumable("Coin100", "100 Coins", "Money to spend on gadgets", "$0.99"),
  IapConsumable("Coin100", "500 Coins", "More money to spend on gadgets at a discount", "$2.99"),
  IapConsumable("Coin100", "1000 Coins", "Lots of money to spend on gadgets at a massive discount", "$4.99"),
  IapProduct("ExtraLevelPack", "Extra Level Pack", "50 more levels for sample game", "$0.99"),
  IapProduct("NoAds", "Remove Ads", "Stop ads from interrupting your game", "$4.99")
);
```

# Subsidiary Constructors

## ```IapConsumable(id, title, description, price)```

Denotes a map for an IAP consumable item, with the given specs. On UWP specifically, the map will contain an additional ```"type"``` key set to ```"Consumable"```.

### Example
```
my_products = IapList(
  IapConsumable("Coin100", "100 Coins", "Money to spend on gadgets", "$0.99"),
  IapConsumable("Coin100", "500 Coins", "More money to spend on gadgets at a discount", "$2.99"),
  IapConsumable("Coin100", "1000 Coins", "Lots of money to spend on gadgets at a massive discount", "$4.99")
);
```

## ```IapProduct(id, title, description, price)```

Denotes a map for an IAP non-consumable item, with the given specs. On UWP specifically, the map will contain an additional ```"type"``` key set to ```"Durable"```.

### Example
```
my_products = IapList(
  IapProduct("ExtraLevelPack", "Extra Level Pack", "50 more levels for sample game", "$0.99"),
  IapProduct("NoAds", "Remove Ads", "Stop ads from interrupting your game", "$4.99")
);
```