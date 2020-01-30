## Set Amount To Charge
Amount should be set in smallest denominator of that monetary unit.

Eg. 1 USD = 100 cents
```
ChargeHive.updateCharge({amount: 100, currency: 'USD'});
```

Eg. 0.00000014 BTC = 14 satoshi
```
ChargeHive.updateCharge({amount: 100, currency: 'USD'});
```