## Save from (Gson) object

`.saveObject(object)`

Example : 

```java
Profile mProfile = new Gson().fromJson(jsonObjectString, Profile.class);
gsonSharedPreferences.saveObject(mProfile);
```

## Save from JSON object

`.saveObject(jsonObject);`

Example : 

```java
jsonObject = new JSONObject(jsonObjectString);
gsonSharedPreferences.saveObject(jsonObject);
```

## Save from JSON string

`.saveObject(jsonObjectString)`

Example :

- `jsonObjectString` :
```json
{
   "user_id": 667,
   "user_name": "blog",
   "website": "http://blog.hynra.com"
}
```
- code :

```java
gsonSharedPreferences.saveObject(jsonObjectString);
```




