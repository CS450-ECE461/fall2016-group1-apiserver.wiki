## POST: ```/api/v1/users```

Creates a new user.

### Body Properties

```Content-Type```: ```application/json```

Key | Type | Validation | Description | Required?
--- | --- | --- | --- | ---
```id``` or ```_id``` | String | ```validator.isAlplanumeric``` | The unique identifier for the user  | True
```firstName``` | String | ```validator.isAlpha``` | The user's first name | True
```middleName``` | String | ```validator.isAlpha``` | The user's middle name | False
```lastName``` | String | ```validator.isAlpha``` | The user's last name | True
```emailAddress``` | String | ```validator.isEmail``` | The user's email address | True
