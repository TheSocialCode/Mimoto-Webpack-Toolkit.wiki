Welcome to the Mimoto-Webpack-Toolkit wiki!

How to show a timestamp of the last compile use in your Webpack config:

```
const WebpackDoneNotification = require('TheSocialCode/Mimoto-Webpack-Toolkit');


module.exports = {

    ...

    plugins: [
        new MimotoWebpackDoneNotification()
    ]
};

```
