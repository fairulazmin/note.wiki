## Clone from existing repository

### Clone
```
git clone https:***repository address***.git
```
### Install node modules
```
npm install
```
### Install dependencies
```
npm install package.json
```

## Create new app

### Create project
```
npx create-react-app app-name
```

### Change directory to app-name
```
cd app-name
```

### Start the app
```
npm start
```

## Install dependencies

### [Bootstrap](https://getbootstrap.com/docs/5.0/getting-started/introduction/)
```
npm i bootstrap
```
Inside **index.js** add
```
import 'bootstrap/dist/css/bootstrap.css'
```

### [Font Awesome](https://fontawesome.com/)
```
npm i font-awesome
```
Inside **index.js** add
```
import 'font-awesome/css/font-awesome.css'
```

### [React Router](https://reactrouter.com/web/guides/quick-start)
```
npm i react-router-dom
```
Inside **index.js** add
```
import { BrowserRouter } from 'react-router-dom'
```
Wrap _App_ inside **index.js** with _BrowserRouter_
```
<BrowserRouter><App /><BrowserRouter/>
```

### [React Joi](https://www.npmjs.com/package/react-joi)
```
npm i react-joi
```

### [Lodash](https://lodash.com/)
```
npm i react-router-dom
```
Inside component add
```
import _ from 'lodash'
```