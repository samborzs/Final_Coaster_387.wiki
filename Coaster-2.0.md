### The Improved Coaster

After my midterm, I was thinking on how i could improve upon it with what I knew about peltier modules. For Starters, 9 volt battery and the arduino 3.3 voltage power source were not going to cut it, so I changed it to using Ni-Mh AA rechargeable batteries along with 5 volts to keep a decently high voltage. Another change was replacing the pushbutton for a slide switch, so that way the circuit can be more hands free. The last aspect added on was an additional peltier where the heating side would be used instead of the chilling side. Also, LED indicators were used to determine which side was running.

### 2 Peltiers

Instead of using one peltier like in my midterm, I am using two where one is hot and one is cold. The way the peltier will work is that the cold side will absorb any amount of heat applied to its side, thus producing heat on the hot side. The problem with using a thick piece of aluminum as my coaster, was that the heat transfer for the cooling was not as strong since the metal was naturally cold. I did change out the top metal plate with a small metal lid from a tin i had , and it was able to produce better results. The hot side worked more easily, since the metal could react better to heat than a constant cold force to cause change in the temperature. When being tested, a difference could be felt when using the hot side as a warming coaster. 

### Slide Switch

From my previous rendition, I used a pushbutton to activate my circuit. The pushButton was terribly inefficient in that I had to push the button down for a period of time to cool down my coaster. On my new design, I am using a slide switch that can switch it from hot to cold. The slide switch I am using is a two stage slide switch, which can only turn one peltier off and the other one on, and not both off at the same time. Using this toggle switch, it has allowed for hands free aspect of letting circuit work and heat up or cool down for long periods of time. the only problem with the slide switch is that there is no position to completely take the current off, and that is because three stage slide switches are tough to come and for simplicity one slide switch is more efficient than two.

### NiMh Rechargeable Batteries

The aspect of my midterm, was using a 9-volt battery and arduino power source. This time I am using 4 Nickel Metal Hydride rechargeable batteries. These batteries hold a higher energy density than typical nickel cadmium batteries, which this allows the peltier to function more efficiently. //The higher energy density allows//Along with these batteries being used, the 5 volt source is being used in conjunction with them to send a strong enough signal to the peltier. Product wise, if my coaster was ever sold, it would be cheaper in the long run to have a rechargeable battery than having to replace it after many uses.

### How to make this even better

    1. use a polarity switcher, to allow for more efficiency than a designated one.
    2. use more peltiers, peltiers efficiency is small, and with more hooked up in a circuit, the more energy produced.
    3. Use lithium ion rechargeable batteries, these ones have the highest efficiency comparing them to NiMh batteries
    4. use thinner aluminum, this problem is not a huge one if a polarity switcher is being used, which would allow the 
       peltier to absorb and re-release its own heat that it produced. 
