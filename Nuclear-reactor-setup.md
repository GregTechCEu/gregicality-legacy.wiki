# Setup
![](https://github.com/Gregicality/gregicality/blob/master/docs/nuclear%20reactor/setup.jpg?raw=true)  

My setup looks like this, I build my Nuclear Reactor and my Hot coolant Turbine next to it.  
I don't overclock the nuclear reactor because I want EU from it.  
The Nuclear reactor will output both coolant and hot coolant.  
I place a tank as a buffer to filtered hot coolant and coolant.  
Hot coolant goes to Turbine and coolant goes back to my coolant tank.  
I place a tank of coolant next to my nuclear reactor, its important to regulate the fluid later.  


# How to make the Reactor up and running

First I choose a recipe:  
![](https://github.com/Gregicality/gregicality/blob/master/docs/nuclear%20reactor/recipe.jpg?raw=true)  
I want to produce EU so I don't overclock, I want my fuel to stay as much longer as I can inside the reactor.  
In this recipe, its a LV recipe, takes 500 sec and the most important part, it produces 22C of heat.  


Next I choose Coolant
https://github.com/Gregicality/gregicality/blob/master/docs/nuclear%20reactor/hot%20coolant%20recipe.jpg?raw=true  
In my case, I take Steam.  
The tooltip says `Hot coolant Temperature` that mean, The Reactor need to be at this temperature to transform coolant into hot coolant.  

Then I want to Start the Reactor  
![](https://github.com/Gregicality/gregicality/blob/master/docs/nuclear%20reactor/under.jpg?raw=true)  
I regulate the coolant input to the Reactor just under the heat produce.  
Here I regulate to 21 buckets/ sec. The Reactor will reduce 1C of Heat with 1Bucket of coolant.  
The recipe choose produce 22C, so at the start I input 21 bucket/sec to increase temperature by 1C/sec.  

Now I put my fuel in it.  
![](https://github.com/Gregicality/gregicality/blob/master/docs/nuclear%20reactor/start.jpg?raw=true)  

At some point, the Reactor will produce hot coolant:  
![](https://github.com/Gregicality/gregicality/blob/master/docs/nuclear%20reactor/produce.jpg?raw=true)  
What can I see there ?  
Temperature is at 151C we say earlier that steam threshold is at 150C so steam become hot steam.  
Rod Heat Factor (I build the reactor with thorium block), give me 10% more temperature capacity before overheat.  

The Job is not done, at this stage, Reactor still produces 1C of heat per sec.  
 ![](https://github.com/Gregicality/gregicality/blob/master/docs/nuclear%20reactor/stabilized.jpg?raw=true)  
I increase the throughput of The Pump that regulate the Reactor to 22Buckets/s, now, The Reactor is fully stabilized.  

# Whats next
This setup in not enough to produce some sort of power. You will need to adjust recipe, and add more Nuclear Reactor.  
The Nuclear Reactor Breeder work in the same way than the Nuclear reactor, but will produce less heat but it will help you to produce higer tier nuclear component.

