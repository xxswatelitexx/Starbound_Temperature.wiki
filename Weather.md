# Weather  
As of version 0.05  
The way weather in Temperature API works is it applies a status effect to the player when hit by a weather effect. As the specific projectile which effects the player is around 1% to cause spawning the status effect may not always be applied. This allows the person to walk into a weather condition for a random period of time before the status effect is applied. The worse the weather effect the higher the chance the player will be affected by it. The status effect applied on the player does not directly modify the players temperature. Instead it modifies the rate of change of the temperature. Or to put it more bluntly if the rate of change of a planet was -5 heat points per 10 seconds. You were hit by a snow status effect. You would be loosing -17.5 heat points per 10 seconds instead. So it is best to avoid dangerous weather!  

#### COOLING  
* Rain -> -5  
* Storm -> -5  
* Snow -> -12.5  
* Snow Storm -> -12.5  
* Ice Storm -> -12.5  


#### WARMING  
* Ash -> 10  
* Ember -> 10


***

###MODDER API INFORMATION  
In order to create this effect, I modify the rateTemperature stat. Keep in mind you must reset it back to normal - as this a global modifier for the player. So all temperature changes to the player are affected by this value.