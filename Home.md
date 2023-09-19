# Installation
This app is currently being developed as a [Progressive Web App (PWA) built on Expo](https://docs.expo.dev/guides/progressive-web-apps/). You can run it by performing these steps:

1. Install [Expo CLI](https://docs.expo.dev/more/expo-cli) and [Serve CLI](https://www.npmjs.com/package/serve)
2. Clone this repo locally

3. Generate the PWA code by running this Expo command:
   ```cli
   npx expo export:web
   ```

5. [Expo's export process currently doesn't generate a valid manifest.json file](https://github.com/expo/expo-cli/issues/2441) but there is a valid one along with some assets in the `public` folder. Just copy the contents of that folder to the `web-build` folder created in the previous step

6. [Publish the website](https://docs.expo.dev/distribution/publishing-websites/) locally with Serve (use webpack since it exports the service workers correctly):
   ```cli
   npx serve web-build --single
   ```

# Stripe Integration
Establish a [Stripe Connect](https://stripe.com/docs/connect) account to display Stripe's login web page embedded in your app. Populate the app's [`.env`](https://github.com/hbcondo/revenut-app/blob/26564f9da73bd8859bf20c808e604b2bf3f664f0/.env.example) file with your client ID and Stripe's authorization URL. 

When performing an authentication request, a [`read_write`](https://github.com/hbcondo/revenut-app/blob/26564f9da73bd8859bf20c808e604b2bf3f664f0/components/Authentication.tsx#L44) scope is used to generate a file link for rendering the account's logo. Otherwise, a `read-only` scope can be used but requires Stripe support to enable it on your Stripe account:

![image](https://github.com/hbcondo/revenut-app/blob/5303068fa2251f16438109c55d2783652fd18dab/docs/assets/Revenut-Screenshot-Stripe-Scope.png)


# Storage
If Authentication is successful, Revenut will save the `stripe_user_id` to the device's local storage via an [asynchronous, unencrypted, persistent, key-value storage API](https://docs.expo.dev/versions/latest/sdk/async-storage/) compatible with Android, iOS and Web platforms. When Revenut is accessed again, the app will retrieve this value from storage and not require logging into Stripe again.

> To remove `stripe_user_id` from the device, you can clear the app's data through your device's settings or click the **Logout** button within the app. This will call [Stripe's revoke endpoint](https://stripe.com/docs/connect/oauth-reference#post-deauthorize) so the Stripe account is no longer accessible by Revenut.


#  Metrics
Revenut calculates an end-of-month (EOM) forecast with these steps executed via multiprocess-based parallelism [using a pool of workers](https://docs.python.org/3/library/multiprocessing.html#using-a-pool-of-workers):
1. Retrieve a list of charges for the requested account and sum the amounts for all records that have not been disputed or refunded as both of these result in withdrawals
2. Retrieve a list of subscriptions for the requested account and:
    - Attempt to get new subscriptions that are still in the trial phase for the current month by adding the amounts for all subscriptions that have a status of `trialing` and their `current_period_end` is less than or equal to the current end of month date
    - Attempt to get active subscriptions that haven't been invoiced yet by current month end by adding the amounts for all subscriptions that have a status of `active` (payment should have been successful before) and their `current_period_end` is also less than or equal to the current end of month date


# Testing
[Jest](https://jestjs.io/) is a JavaScript unit testing framework that has been integrated into the Revenut app [via Expo](https://docs.expo.dev/develop/unit-testing/) so you can write and run unit tests using the following CLI command ```npm run test```:
```cli
revenut-app % npm run test

> revenut-app@1.0.0 test
> jest  --setupFiles dotenv/config

 PASS  utils/api.test.ts
  ✓ api accessible and running (3727 ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        4.225 s
Ran all test suites.
```


#  Challenges
The metrics Revenut displays requires retrieving two months of charges (for month-to-date and month-over-month comparisons) using Stripe's API, which can result in long loading times because: 

> ...listing charges (or most resources) can be quite slow as you need to render many objects. The Charge API especially is quite a large object to render and paginate through.

Source: [https://github.com/stripe/stripe-dotnet/issues/2284#issuecomment-777192698](https://github.com/stripe/stripe-dotnet/issues/2284#issuecomment-777192698)

[<img src="https://github.com/hbcondo/revenut-app/blob/main/docs/assets/Revenut-Screenshot-Loading.png" width="25%" />](Revenut-Screenshot-Loading.png)