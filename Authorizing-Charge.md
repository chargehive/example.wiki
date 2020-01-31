To initialize the payment authorization
```
ChargeHive.authorizeCharge();
```

To react to the authorization response, set up event listeners:
```
ChargeHive.addEventListener(
  ChargeHive.events.ON_SUCCESS,
  function (event)
  {
    console.info("ON_SUCCESS", event.detail);
  }
);
```