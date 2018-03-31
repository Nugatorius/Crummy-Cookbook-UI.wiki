
# Crummy Cookbook App

***

## React Native Setup

### Versions Used

* React-Native-cli: 2.0.1
* React-Native: 0.50.3
* React-Redux: 5.0.7
* Redux: 3.7.2

### Initial setup

In your local, run `npm install -g react-native-cli`. Then to generate the app, run `react-native-init <app-name>`. This generates the initial folder structure for your react native app. You can also use `create-react-native-app` if it's preferred by you.

In the `package.json`, you can find the version for react and react-native used. Suppose your machine is incompatible with the generated react native version(basically a particular error while building with react-native run-ios), change the version of react-native to a compatible one. For this project, we had to change the react native version from 0.54.3 to 0.50.3.

### App Structure

```
├── README.md
├── android
├── ios
├── app.json
├── index.js
├── package-lock.json
├── package.json
└── src
    ├── Components
    │   ├── Header
    │   │   ├── Header.style.js
    │   │   ├── Header.test.js
    │   │   └── index.js
    ├── Actions
    │   └── index.js
    ├── index.js
    ├── Reducers
    │   ├── counter.js
    │   ├── index.js
    │   └── navigation.js
    └── Routes
        └── index.js
``` 
