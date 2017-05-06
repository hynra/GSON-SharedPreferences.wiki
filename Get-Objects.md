## Get Object Array

- `.getObjects(object)`

```java
try {
      Profile[] profiles = (Profile[]) gsonSharedPreferences.getObjects(new Profile());
      Log.i(TAG, profiles[1].getUserName());
    } catch (ParsingException e) {
         e.printStackTrace();
    }
```

## Get Json Array

- `.getJsonArray(object)`

```java
try {
    JSONArray array = gsonSharedPreferences.getJsonArray(new Profile());
    } catch (ParsingException e) {
         e.printStackTrace();
    }
```


## Get Json array String

- `.getJsonArrayString(object)`

```java
try {
    Log.i(TAG, gsonSharedPreferences.getJsonArrayString(new Profile()));
    } catch (ParsingException e) {
         e.printStackTrace();
    }
```