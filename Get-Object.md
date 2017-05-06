## Get Object

- `.getObject(object)`

```java
try {
    Profile profile = (Profile) gsonSharedPreferences.getObject(new Profile());
    Log.i(TAG, profile.getUserName());
    } catch (ParsingException e) {
         e.printStackTrace();
    }
```

## Get Json Object

- `.getJsonObject(object)`

```java
try {
    JSONObject object = gsonSharedPreferences.getJsonObject(new Profile());
    } catch (ParsingException e) {
         e.printStackTrace();
    }
```


## Get Json Object String

- `. getJsonObjectString(object)`

```java
try {
    Log.i(TAG, gsonSharedPreferences.getJsonObjectString(new Profile()));
    } catch (ParsingException e) {
         e.printStackTrace();
    }
```


