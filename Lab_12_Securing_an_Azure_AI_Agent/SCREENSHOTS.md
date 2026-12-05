# Selected screenshots

## 1. 04 api authorized 200

The API test returned HTTP 200 after the role assignment.

![The API test returned HTTP 200 after the role assignment.](screenshots/04-api-authorized-200.jpg)

## 2. 13 credit card request blocked

The configured guardrail blocked the supplied credit-card request.

![The configured guardrail blocked the supplied credit-card request.](screenshots/13-credit-card-request-blocked.jpg)

## 3. 22 apim 200 ok

After correcting the backend credential mismatch, the APIM request returned HTTP 200.

![After correcting the backend credential mismatch, the APIM request returned HTTP 200.](screenshots/22-apim-200-ok.jpg)

## 4. 23 apim 429 rate limit

A burst of requests triggered HTTP 429 and a Retry-After response, demonstrating the configured rate limit.

![A burst of requests triggered HTTP 429 and a Retry-After response, demonstrating the configured rate limit.](screenshots/23-apim-429-rate-limit.jpg)

## 5. 24 final score

Final platform score: 10/10. See the notebook for what was tested and the monitoring limitations.

![Final platform score: 10/10. See the notebook for what was tested and the monitoring limitations.](screenshots/24-final-score.jpg)

