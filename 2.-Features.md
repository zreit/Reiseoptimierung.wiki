# Scope
To cover the whole train infrastructure would be too much in the beginning. So we decided to focus on the route Stuttgart Hauptbahnhof to Esslingen a.N. between 2 pm and 3pm on a normal day of the week. The lines which operate on that route in this timeframe are the S1 and the RE5.


# Overall goals
Our end-goal is to develop and maintain an API, which provides an endpoint that calculates the probability of an estimated delay. This endpoint should be able to take in the departure train to its destination at a certain time.

![aai_architecture](https://user-images.githubusercontent.com/75118343/176657408-7e2cda2b-739c-44df-84a2-6ce1bdd2d377.png)


# Long-term goals
We would like for this API to be used in various regional, as well as national train navigator applications. In addition we would benefit from getting and using real-time data to make our service more reliable. We would also want to enhance the functionality by making corrective course suggestions, when a delay might endanger previously made plans. This would trigger a notification on a user's device. The expansion to various means of transport is envisioned as well.

![aai_release_plan](https://user-images.githubusercontent.com/75118343/176657725-32ff05eb-e426-405b-8296-3cc385af4354.png)
