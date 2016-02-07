When you've thoroughly tested all of your new features, and you're confident you want to deploy, you'll need to do a couple things. First you need to set the environment variable `UNI` to be your UNI. Then you need to set the environment variable `PASSWORD` to your password.
```
$ export UNI=abc1212
$ export PASSWORD=mY_v3rY_g00d_P45SWoRD
```
*NEVER commit and push code with your password in it.*

Execute the deployment script.
```
$ npm run deploy
```
