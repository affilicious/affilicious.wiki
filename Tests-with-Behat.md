Functional testing ist very important, but can be sometimes complicated to set up. Especially if you want to test a workflow based on the UI. Luckily, there are two tools used in Affilicious to handle this problem: Behat and Wordhat.

Behat is an open source Behavior-Driven Development framework for PHP, which basically simulates a user on the front end. Wordhat is just the integration layer to connect Behat with Wordpress. This page shows you, how you can easily setup Behat with just a few steps to add some more tests to Affilicious.

## Set your environment
The default environment has been build for URL `http://localhost:8000`. There is a good probability that your Wordpress site doesn't run on this URL. For example, the URL may be `http://local.affilicious.com` on your local development environment, while on a test server it might be `http://test.affilicious.com`.

If you intend to run your tests in different environments, these sorts of settings should not be added to your behat.yml. Instead, they should be exported in an environment variable.

Before running tests, Behat will check the BEHAT_PARAMS environment variable and add these settings to the ones that are present in behat.yml (settings from this file takes precedence). This variable should contain a JSON object with your settings.

Example in JSON:
```
{
  "extensions": {
    "Behat\\MinkExtension": {
      "base_url": "http://local.affilicious.com"
    }
  }
}
```

To export this into the BEHAT_PARAMS environment variable, squash the JSON object into a single line and surround with single quotes.

```
export BEHAT_PARAMS='{"extensions":{"Behat\\MinkExtension":{"base_url":"http://development.dev"}}}'
```

## Run the tests
All you have to do is to run the Behat command:
```
bin/behat
```
