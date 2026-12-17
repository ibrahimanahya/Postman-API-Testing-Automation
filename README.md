# API Testing Automation Project

This project demonstrates an end-to-end API testing automation workflow using:

- Postman
- Newman
- Jenkins
- Slack
- HTML Reporting

## Project Files
- `login-collection.json`
- `locally.postman_environment.json`

## Included Screenshots
- HTML Report
- Slack Notification
- Postman Run Results
- Jenkins Build Trend

## Tools Used
- Postman for API request creation and testing
- Newman for collection execution
- Jenkins for automation
- Slack for build notifications
- HTML Reporter for test execution results
## How to run

1. Start the local mock API (json-server-auth) so `url` in the environment points to it.
2. Import `Login-collection.json` and `Locally.postman_environment.json` into Postman.
3. Set `email` and `password` in the environment to a test account (defaults are dummy test values).
4. Run the collection, or with Newman:

```bash
newman run Login-collection.json -e Locally.postman_environment.json -r cli,htmlextra
```

`token` and `id` are filled in automatically by the Login request. No real credentials are stored in this repository.
HTML reports are generated into `newman/` and are not committed.
