## This weeks codebase 
https://github.com/Runi-VN/3rdsemester/tree/master/Week45

## Status

#### Tuesday
- I did not implement the code in the article but read through it.  
- I started on the friday assignment with the code of the in-class assignment, *code together*. Therefore there is no repository; it is all under friday.

#### Thursday
- I was not really satisfied with my results in **SequentialPinger** (assignment 1).
  - First results were ~30 seconds, changing to `ExecutorService` brought it down to ~22 seconds.
  - The console printing stops every time it reaches the erroneous domain `http://sjsu.edu/`, and then at the final second prints everything out.  

*I would like to know if this is the correct behavior.*

- I was forced to create new data and manipulate it myself for the **Binance** assignment.
  - I foolishly set up a `Interval` instead of a `Timeout` and went to eat dinner; when I came back I had sent several thousand requests and were IP banned for what I believe to be 24 hours:
```
08-Nov-2019 SEVERE (...)java.io.IOException: 
Server returned HTTP response code: 418 for URL: https://api.binance.com/api/v3/avgPrice?symbol=ADATUSD
```  
Looking at [the Binance API documentation](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#http-return-codes) I was banned after sending too many requests. 🤦‍♂ 

Anyways, this is the result - it updates from state every 5 seconds.  
![](https://i.imgur.com/9ImtYaw.gif)  

#### Friday
- Implemented all <ins>but</ins> the following:
  - editBook (90% done, some issues with state and rendering)
  - (simulated) login functionality
  - Task 15
  - Task 16

## This week in review
- TBD

## Questions 
### Monday:
>Describe the term Single Page Application and why it relevant for modern web-applications
- Answer
>Describe how SPA's are implemented with React
- Answer
>Explain about Routing in React
- Answer

### Wednesday
>What is the advantage (if any) for a REST-based API of using JWT’s compared to session Cookies
- Answer
>What is the disadvantage (if any) with the implemented JWT-solution
- Answer
>What will a client (Single Page WEB, Mobile App, etc.) have to do in order to use this API
- Answer

##### Answer these questions before you continue:
>Did this logout involve the server
- Answer
>Is the token (if kept somewhere, still valid?)
- Answer
>If your  answer to the question above was yes, is this a problem?, and if, how could it have been solved?
- Answer