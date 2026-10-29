# Project Structure

We use MVVM in this project :
- M is Model
- V is View 
- VM is View Model
------------------------------
## M-Model
- Model for data and configuration.

### JsonStorage

A lightweight local JSON storage utility for saving and loading application data without SQLite.

**File:** `lib/Models/dbAsJson/JsonData.dart`  
**JSON file:** `dataSayltApp.json`

#### 1. Usage

Create an instance:

```dart
final storage = JsonStorage();
```

#### 2. Save Data

```dart
await storage.save({
  'appName': 'SayIt',
  'darkMode': true,
});
```

Accepts `Map<String, dynamic>` and saves the data as JSON.

#### 3. Load Data

```dart
final data = await storage.load();

print(data['appName']);
print(data['darkMode']);
```

Returns a `Map<String, dynamic>`. Returns an empty map if the file does not exist or is empty.

#### 4. Update Data

```dart
final data = await storage.load();

data['darkMode'] = false;

await storage.save(data);
```

**Note:** `save()` replaces the entire file. Load and modify existing data before saving to preserve other values.

#### 5. Important Notes

- Uses `path_provider`, `dart:io`, and `dart:convert`.
- Data is stored locally and works offline.
- Files are generally deleted when the app is uninstalled.
- Suitable for small settings and simple data, not complex queries or large datasets.
- Uses `dart:io`, so it is not directly compatible with Flutter Web.