# ARMOR
Temperature API mod in vanilla calculates the ability of the armor to reduce the temperature based on a percentage instead of a fixed value. Though this may change later in the future.  
Tier 1: 10%  
Tier 2: 15%  
Tier 3: 20%  
etc [ increases 5% each tier ] 


***

### MODDER API INFORMATION
Temperature API supports 2 stat values and 2 resource values for armor.  
armorHeatMax and armorColdMax these two values determine the maximum effectiveness of the armor against these two particular elements. The effectiveness of the armor can again be modified by the resource armorHeat and armorCold. The resource armorHeat and armorCold can be manipulated through lua \ statusEffect. So it can lower the maximum effectiveness of the armor when a condition is met. 