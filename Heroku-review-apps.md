- [Heroku reviews app](#heroku-reviews-app)
  * [Access to the deployed app](#access-to-the-deployed-app)
  * [Get reivew apps information](#get-reivew-apps-information)
  * [Heroku config](#heroku-config)
  * [View review app pipeline in Heroku dashboard](#view-review-app-pipeline-in-heroku-dashboard)
  * [Roll back in master app](#roll-back-in-master-app)

## Heroku reviews app
We currently use Heroku review apps to provide the PR automatic deployment to accelerate the functional verification spped. The introduction can be found in here: [Heroku review apps link](https://devcenter.heroku.com/articles/github-integration-review-apps)

### Access to the deployed app
1. You must have a Heroku account. [Follow this guide](http://docs.railsbridge.org/installfest/create_a_heroku_account) to create your account.
2. Ash the collaborator permission in the Teams development channel. 
3. Download Heroku cli
4. Run `heorku login` with your credential.

### Get reivew apps information
The app name should start with `terra-core-deployed` and follow with the PR number. For example: `terra-core-deployed-pr-326`. [example PR with review app](https://github.com/cerner/terra-core/pull/326) 

1. To get bash on the review app.
  - `heroku run -a terra-core-deployed-326 bash` will give a bash by ssh.
2. Get all logs for specified PR review app.
  - `heroku logs -a terra-core-deployed-326 -n 1000 > log.file` will output recent 1000 messages to your specifed log file in local. The messages are coming from Heroku log stream service([link](https://devcenter.heroku.com/articles/logging)).

### Heroku config
1. Heroku review apps require `app.json` to config dyno environment. [Heroku doc](https://devcenter.heroku.com/articles/app-json-schema) and [Terra-core config](https://github.com/cerner/terra-core/blob/master/app.json)

2. Add script into package.json to do `prebuild` work(install lerna) before `npm run bootstrap`.
  - `"heroku-prebuild": "..."`

3. Add script into package.json to do `postbuild` work(install devDependencies and build assets) after `npm install`.
  - `"heroku-postbuild": "..."`

4. Add `engines` into package.json to config node version to 6.9.4 .
```
"engines": {
  "node": "6.9.4"
},
```

### Roll back in master app
In Heroku app activity tab, we can roll the master back to previous commit.
![activity tab](https://cloud.githubusercontent.com/assets/3724179/26004887/e9800f38-36fc-11e7-941b-5fdae2074d28.png)

### View review app pipeline in Heroku dashboard
1. Heroku default dashboard. After you have been added as collaborator, you should see `terra-core-deployed` in your app list.
![dashboard](https://cloud.githubusercontent.com/assets/3724179/25870771/ed4c707c-34ca-11e7-942b-f8e85eb11229.png)
2. After clicking the `terra-core-deployed` app, you will see all deployed apps.
![pipeline view](https://cloud.githubusercontent.com/assets/3724179/25870777/f160b79a-34ca-11e7-9b81-0d3e4a9b78dc.png)
3. Congratulations! You can manually control review apps building from here and view all building information. 
![view review apps](https://cloud.githubusercontent.com/assets/3724179/25870783/f7cd779e-34ca-11e7-9902-0dbda560173f.png)