Welcome to the Mimoto-Webpack-Toolkit wiki!

How to show a timestamp after the most recent compilation has finished:

**webpack.config.js**
```
const WebpackDoneNotification = require('TheSocialCode/Mimoto-Webpack-Toolkit');


module.exports = {

    ...

    plugins: [

        ...

        new MimotoWebpackDoneNotification()
    ]
};

```
