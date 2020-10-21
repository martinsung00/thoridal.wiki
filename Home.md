# Thori'dal

![Image of Thori'dal, the Stars' Fury](https://static.wikia.nocookie.net/hearthstone_gamepedia/images/2/24/Thori%27dal%2C_the_Stars%27_Fury%2891001%29.png/revision/latest?cb=20200805171504)

_Thori'dal, the Stars' Fury_ was one the best legendary bows in the critically-acclaimed MMORPG World of Warcraft, only found as an exceedingly rare drop from completing the hardest in-game content at the time: beating demon lord Kil'jaeden at the Sunwell Plateau. The rendition above is from Hearthstone, a trading card spin-off of the World of Warcraft universe.

## Problem 

Modern day trading has become more popular throughout the century. With the help of modern trading apps such as Robinhood and E*Trade, anyone can become a day-trader with a press of a button. Experience is not a requirement either, this means everyone who has access to the internet can create an account with ease. 

The increase in accessibility was well-received by the masses. Robinhood alone saw a sharp increase in their user base from 2016 to 2019; growing from one million users to six million users in the span of two years. <sup>1</sup>  

This raises an issue: some hobbyists and neophytes may not be too familiar with the interface and opt to store their trade data with pen and paper. Which takes up physical storage and requires resources such as ink and paper.

Additionally, apps such as E*Trade often take more than two steps just to get to the orders tab; and when the users finally reach the correct tab, they are then greeted with eight more options to filter their history. Making it difficult for anyone to check their records.

## Solution 

To assist hobbyist traders in their journey, this app will:
* Allow traders to record data relevant to their daily trades.
* Paperless storage.
* Quickly reference their previous five trades which are displayed in the homepage.
* Look up old trade records in less than two steps.
* Check their weekly performance right at the homepage.
* Search up desired stocks and check its movement without having to use external sites.
* Light-weight and easy to understand for both novices and professionals.

## Architecture

![Image of the Architecture of Thori'dal](https://user-images.githubusercontent.com/61127851/96557159-ba865380-126e-11eb-9344-9c04bd1bb161.png)

<sup>1a</sup> _Get Request_ (History Search): Sends a get request to the server with a specified parameter and retrieves relevant data ; parameters include: date, stock symbol, and reference number.  

<sup>1b</sup> _Get Request_ (Weekly Statistics): Automatically sends in a get request to the server and retrieves five of the latest trades from the temporary database.

<sup>2</sup> _Post Request_: Sends a post request to the server, and stores the forum data into the temporary PSQL database while deleting the oldest entry if the number of trades in the temporary database exceeds five. It then store the relevant data into the primary PSQL database.

<sup>3</sup> _Database Query_ (Retrieve): Retrieves trade by specified parameters if the get request is a history search. Retrieves all five trades from the temporary database for weekly statistics' get request.

<sup>4</sup> _Database Query_ (Store): Stores the latest form data in both the temporary database and primary database.

<sup>5</sup> _Get Response_: Responds with relevant data in accordance to the get request.

<sup>6</sup> _Post Response_: Responds with a 200 OK status code upon success, or responds with 500 status code upon failure.


## References

Curry, David. “Robinhood Revenue and Usage Statistics (2020).” Business of Apps, 15 Oct. 2020, www.businessofapps.com/data/robinhood-statistics/. 
