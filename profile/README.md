# Open Tests Project

Psychological tests as free, open-source apps for research and teaching.

Each test is a native app for iOS and for Android, written from the
published procedure. An app has no server and uses no network: what a
participant does stays on the device until the researcher exports it, as
plain tables and JSON. The project builds only tests that are free to
implement.

## The tests

| Test | iOS | Android | State |
| --- | --- | --- | --- |
| Implicit Association Test | [iat-ios](https://github.com/Open-Tests-Project/iat-ios) | [iat-android](https://github.com/Open-Tests-Project/iat-android) | iOS: an app, with tests of your own and an editor. Android: a first app with the three tests that come with it, in development and not on Google Play yet |
| Trail Making Test | [tmt-ios](https://github.com/Open-Tests-Project/tmt-ios) | [tmt-android](https://github.com/Open-Tests-Project/tmt-android) | iOS: an app, in development. Android: a first app, in development, tried on an emulator only and not on Google Play |

## What makes a test the same test everywhere

[open-tests-spec](https://github.com/Open-Tests-Project/open-tests-spec)
holds what every platform shares: the description of each test file and
procedure, the cases every implementation has to reproduce, the scoring
with the result each example must give, the tables an export must write,
and the names of the colours and sizes. Each app is held to it by its own
tests.

## For researchers

- The apps save every trial with its timing, and export the sessions you
  choose as one zip file: tables in CSV, and the sessions as they were
  saved in JSON.
- A test of your own for the IAT can be written in the browser, with the
  [editor](https://open-tests-project.github.io/open-tests-spec/editor/iat/),
  and opened in the iOS app.
- The apps give no norms, cut-offs or diagnoses.
- A question or a fault: open an issue in the repository of the app.

## Earlier work

The other repositories here are earlier work of the project and are not
being worked on at present.

The five repositories named above are under the MIT licence.
