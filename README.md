# udharoo

Mobile app for Udharoo done by Manas Basnet.

Documentation is incomplete, 
Only major things are listed.

# Flutter setup

- Flutter SDK should be >= 3.29
- I forgot dart sdk , but look up the 3.29 compatible dart sdk.

# Setup launch config

launch configuration if using VSCode
``` json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Development",
      "request": "launch",
      "type": "dart",
      "program": "lib/main.dart",
      "args": ["--flavor", "dev", "--target", "lib/main.dart"]
    },
    {
      "name": "Staging",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_staging.dart",
      "args": ["--flavor", "staging", "--target", "lib/main_staging.dart"]
    },
    {
      "name": "Production",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_production.dart",
      "args": ["--flavor", "prod", "--target", "lib/main_production.dart"]
    },
    {
      "name": "Development (Release)",
      "request": "launch",
      "type": "dart",
      "program": "lib/main.dart",
      "flutterMode": "release",
      "args": ["--flavor", "dev", "--target", "lib/main.dart"]
    },
    {
      "name": "Staging (Release)",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_staging.dart",
      "flutterMode": "release",
      "args": ["--flavor", "staging", "--target", "lib/main_staging.dart"]
    },
    {
      "name": "Production (Release)",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_production.dart",
      "flutterMode": "release",
      "args": ["--flavor", "prod", "--target", "lib/main_production.dart"]
    }
  ]
}
```


# Project Setup

Project requires the integration of firebase
My Project is private , so setup firebase with flutterfire cli for 3 configutations in firebase

firebase_options_dev, firebase_options_staging, firebase_options_prod ( you can choose not to have many projects if you want to do with only one)

After the generation of files:

firebase_options_dev.dart
firebase_options_dev.dart
firebase_options_dev.dart


download the google-services.json for each configuration and put them in 

android/app/src/dev for dev config
android/app/src/staging for staging config
android/app/src/prod for production config

## Note: Make sure to put your debug keystore in your firebase project. 

If shorebird configuration fails , remove them from the app , as it affects the app minimally and can be changed/implemented pretty easily.

# Running The Project

- Delete pubspec.lock manually if flutter clean cmd doesnot remove it automatically

run 
``` dart
flutter clean
flutter pub get
flutter run
```

or run from the debugger if running on vscode
(Make sure the proper installation of flutter and dart sdk in VSCode)

# Finally


