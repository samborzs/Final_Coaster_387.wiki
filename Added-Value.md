    const int switch1Pin = 6;    // switch input 1
    const int switch2Pin = 7;    // switch input 2
    const int led1Pin = 8; // keeping the leds to indicate if the coaster is working 
    const int led2Pin = 9; //

    int peltier1 = 3;    // need a pwm port
    int peltier2 = 11; // need a pwm port

    void setup() {
        // set the switch as an input:
        pinMode(switch1Pin, INPUT); 
        pinMode(switch2Pin, INPUT);
    
        // set all the other pins you're using as outputs:
        pinMode(led1Pin, OUTPUT); 
        pinMode(led2Pin, OUTPUT); 

        pinMode(peltier1, OUTPUT);
        pinMode(peltier2, OUTPUT);
    }

    void loop() {
        // if the switch is high, motor will turn on one direction:
        if (digitalRead(switch1Pin) == HIGH) {
        digitalWrite(led1Pin, LOW);   // set leg 1 of the H-bridge low
        digitalWrite(led2Pin, HIGH);  // set leg 2 of the H-bridge high

        analogWrite(peltier1, 255);
        analogWrite(peltier2, 0);
    
      } 
        // if the switch is low, motor will turn in the other direction:
      else if(digitalRead(switch2Pin) == HIGH){
        digitalWrite(led1Pin, HIGH);   // set leg 1 of the H-bridge low
        digitalWrite(led2Pin, LOW);   // set leg 2 of the H-bridge low

        analogWrite(peltier1, 0);
        analogWrite(peltier2, 255);
      }
      else {
        digitalWrite(led1Pin, LOW);   // set leg 1 of the H-bridge low
        digitalWrite(led2Pin, LOW);   // set leg 2 of the H-bridge low  

        analogWrite(peltier1, 0);
        analogWrite(peltier2, 0);
      }
    }