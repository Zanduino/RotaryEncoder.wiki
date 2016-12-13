## SetFade(FadeState);

This function will set turn the fader on or off (corresponding to true and false boolean switches). If the fade mode is turned on, and the LEDs are turned on as well, pressing the pushbutton or turning the encoder will set the LEDs to the levels specified and then quickly fade those values to dark. If the fade mode is turned off, the LEDs will remain at their defined intensity levels until explicitly changed via a [SetColor()](https://github.com/SV-Zanshin/RotaryEncoder/wiki/SetColor()) or [SetLEDState()](https://github.com/SV-Zanshin/RotaryEncoder/wiki/SetLEDState()) command.

The fade mode uses the TIMER0 which is used by the millis() function on Arduino processors. This is an 8 bit timer with a divisor setting which makes it expire close to every 1 milliseconds. The fade mode will fade each of the R, G, and B color values towards "OFF" (255) by 1 every millisecond, so a full off-full on-off cycle will last just over half a second.

***

### Example:

    // Instantiate the class using all of the pins defined in constants     //
    EncoderClass Encoder(ROTARY_PIN_1, ROTARY_PIN_2, PUSHBUTTON_PIN, RED_PIN, 
                         GREEN_PIN, BLUE_PIN);
    
    void setup() {
      Serial.begin(115200);
      delay(1000);
      Encoder.SetFade(false); // turn off fade mode
      delay(10000);           // wait for 10 seconds to let someone fiddle with the controls
      Encoder.SetFade(true);  // turn on the fader
    } // of method setup()
    void loop(){
      // code goes here //
    } // of method loop()
