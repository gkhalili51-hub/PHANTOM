
name: Build APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extract Project
        run: |
          unzip -q PHANTOM_CARD_Android_Project_fixed.zip -d .

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        run: gradle -p PHANTOM_CARD assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: PHANTOM-CARD-APK
          path: PHANTOM_CARD/app/build/outputs/apk/debug/*.apk
