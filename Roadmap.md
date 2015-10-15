# Roadmap

## v1.0.0 - v1.9.9

I expect development of version 1.0.0 will remain relatively static, it was more of a prototype/proof of concept project. So only bug fixes will be considered, though I may add support for the python version of [peterbe/premailer](https://github.com/peterbe/premailer) as well.

## v2.0.0+
### The Target
The biggest hurdle to version 2.0.0 is to move away from the Campaign Monitor based test matrix. The main reason for this is that the matrix is incomplete. It does not cover the entire scope of HTML and CSS. It also does not encompass all mail clients. The HTML Mail Client Rendering Simulator is only going to be limited in accuracy by it's test data. So to improve this we must first improve the test data.

### The Steps

**Step 1 - Improve the test matrix.**

For this step I will launch a separate project focused just on the test. It will also encapsulate the data collection mechanism to support the test. i.e. Mail Sending, Forms and Database.

**Step 2 - Accumulate test data.**

The idea is to crowd source the data. 
We will ask a test user to send a test html mail to themselves. The user will then visually check in their mail client/s each test feature and submit their results on a website: the mail client they are testing; the default rendering features of the mail client (font, font-size, color, background-color ..etc); the testing platform; and check which features are failing.

It is expected from this data there will be multiple submissions of the same mail client. This is desirable as we can statistically evaluate each feature of a particular client. It may also give some sense of mail client popularity.

This part of the project will take some time and some infrastructure for data collection. We will be looking for a sponsor to host the test application.

The data collected will be made publicly available. 
No personal data will be collected (email addresses, ip addresses, date-time etc..)

**Step 3 - Re-integrate the new test data back into the simulator.**

As the test data will improve over time, the idea is to allow the simulator to adjust to the latest available data set. I would also like to introduce a scoring feature that can give a consistency rating to a HTML mail template against the test data. 

## How you can help?

The help required will be in the range of coming up with tests, writing code, documentation and submitting test results.  Feel free to comment on anything related to the project. The more eyeballs we can get on this project the better the outcome will be.