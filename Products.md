All products will have the following characteristics:

* an initial price
* an initial profit
* an initial time it takes to get profit
* a manager 
* price
* an image
* a name
* a rate at which the price of the stand goes up in %

all of the above data will come out of a JSON file

as the game is running, the following will be modified in these ways below:

1. the price of the stand - this will occur after a stand has been bought (as in the price increase will be immediate). The increase in price will be (current price + rate of inflation(%)) ( so if price is £4 and the rate of inflation is 7%, the price for the second stand will be £4.28)
2. profit - buying stands should increase the profit using the following calculation: (initial price * # of stands). level up and multiply will increase these profits further (see appropriate sections for more on level up and multiply)
3. initial time for return will be reduced by 50% when leveling up occurs

