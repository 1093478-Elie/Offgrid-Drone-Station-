# Offgrid-Drone-Station-
Design and development of an off-grid solar power system for desert environments

See our [Project Index](index.md) for the project overview, research question, resources, and technical sections.

## Arduino Firmware: Dual-Axis Solar Tracker

Firmware for the dual-axis solar tracker prototype (MEC482 Introduction to Mechatronics, Abu Dhabi University).

Four light-dependent resistors (LDRs) in a shaded sensor head show which side of the panel is receiving more light. An ELEGOO UNO R3 compares the readings and moves two SG90 servos, one for azimuth (horizontal) and one for elevation (vertical), until the light is balanced. The same board also measures the voltage of a 2S 18650 battery pack (7.4 V nominal, 8.4 V full) through a resistor divider.

The sketch runs on its own once powered. A serial monitor is optional and is only needed to read the status line or send manual commands.

### Hardware

| Part | Use |
|---|---|
| ELEGOO UNO R3 | Controller |
| 4 x LDR with a 10 k&#937; resistor each | Light sensing (voltage dividers) |
| 2 x SG90 servo | Azimuth and elevation movement |
| 2 x 18650 cells in series | 7.4 V nominal battery pack |
| XL4015 buck converter | Regulated 5 V rail for the UNO, servos and relay module |
| 20 k&#937; / 10 k&#937; divider | Battery pack voltage measurement on A4 |
| 5 V relay module | Charging-relay demonstration (bench only) |
| 2 x 6 V, 2 W panels and TP5100 | Proposed solar charging path |

### Pin map

| Pin | Function |
|---|---|
| A0 | Bottom-left LDR (BL) |
| A1 | Bottom-right LDR (BR) |
| A2 | Top-left LDR (TL) |
| A3 | Top-right LDR (TR) |
| A4 | Battery pack voltage, from a 20 k&#937; / 10 k&#937; divider (A4 reads one third of the pack voltage) |
| D2 | Horizontal (azimuth) servo signal |
| D13 | Vertical (elevation) servo signal |
| D7 | Relay module input (active-low) |

### Settings

| Setting | Value | Purpose |
|---|---|---|
| Loop period (`TRACK_MS`) | 150 ms | How often the LDRs are read and the tracking logic runs |
| Filter constant (`ALPHA`) | 0.15 | Exponential filter that smooths noisy LDR readings |
| Deadband (`TOL`) | 60 ADC counts | No movement while the left/right or top/bottom difference is within this band |
| Direction confirmations | 3 readings | The error must point the same way three times before the servo moves |
| Step size | 1 degree, or 2 degrees if the difference is 180 counts or more | Balances speed and smoothness |
| Low-light threshold (`MIN_LIGHT`) | 80 counts (average of the four LDRs) | Holds position at night or in heavy shade |
| Angle limits | Azimuth 5 to 175 degrees, elevation 1 to 160 degrees | Protects the mechanism |
| Direction constants | `H_DIRECTION = -1`, `V_DIRECTION = -1` | Match the servo movement to the way the servos are mounted |
| ADC reference (`ADC_REF`) | 5.081 V | Calibrated against a multimeter (see note below) |
| Status output (`PRINT_MS`) | Every 1 s over serial at 9600 baud | Data logging |

### How the tracking works

1. Read the four LDRs and smooth each reading with the exponential filter.
2. If the average light is below 80 counts, hold the current position.
3. Calculate the horizontal error, (TL + BL) / 2 - (TR + BR) / 2, and the vertical error, (TL + TR) / 2 - (BL + BR) / 2.
4. If an error is larger than 60 counts and has pointed the same way for 3 readings in a row, move that servo by 1 degree (2 degrees for a large error), within the angle limits.
5. Repeat every 150 ms.

At start-up both servos are centred at 90 degrees, tracking is ON and the relay is OFF.

### Serial commands

Open the serial monitor at 9600 baud. Commands are not case-sensitive.

| Command | Action |
|---|---|
| `ON` / `OFF` | Start or stop automatic tracking |
| `CENTER` | Stop tracking and return both servos to 90 degrees |
| `H <angle>` | Stop tracking and set the azimuth servo (5 to 175), for example `H 90` |
| `V <angle>` | Stop tracking and set the elevation servo (1 to 160), for example `V 90` |
| `STATUS` | Print the current readings once |
| `R ON` / `R OFF` | Relay test commands (bench only, see below) |

The status line is printed once per second and shows the pack voltage, the four LDR readings, the servo angles, the tracking state and the relay state, in this format:

```
BAT:<volts>V TL:<counts> TR:<counts> BL:<counts> BR:<counts> H:<degrees> V:<degrees> TRACK:ON RELAY:OFF
```

### Safety notes

- The relay commands are for **bench demonstration only**. Leave the relay COM and NO terminals disconnected from the charger and the battery when testing them.
- The firmware never enables charging on its own. It does not use the pack voltage to decide when to charge.
- A safe charge-enable routine would need independent cell monitoring, temperature and current safeguards, fault handling and a hardware cut-off. None of these has been implemented or validated.
- The ADC reference was calibrated against a multimeter at one point (7.522 V on the Arduino against 7.510 V on the meter for the pack). It has not been checked across the whole battery range or while the servos are drawing current. If the Arduino supply voltage changes, the readings can drift.

### Uploading the sketch

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Create a new sketch, replace its contents with the code below (or open `firmware/solar_tracker.ino`), and save it.
3. Select **Tools > Board > Arduino UNO** and the correct port.
4. Click **Upload**, then open the serial monitor at 9600 baud if you want to see the status line.

### Full code

```cpp
#include <Servo.h>
// ELEGOO UNO R3 - standalone tracking + battery monitor
// Relay commands are BENCH DEMONSTRATION ONLY.
// Leave relay COM/NO disconnected from charger/battery.
const byte BL_PIN=A0, BR_PIN=A1, TL_PIN=A2, TR_PIN=A3;
const byte BAT_PIN=A4, H_PIN=2, V_PIN=13, RELAY_PIN=7;
const byte RELAY_ON=LOW, RELAY_OFF=HIGH; // active-low module
Servo horizontal, vertical;
int hAngle=90, vAngle=90;
const int H_MIN=5, H_MAX=175, V_MIN=1, V_MAX=160;
const int H_DIRECTION=-1, V_DIRECTION=-1;
const int TOL=60, MIN_LIGHT=80;
const unsigned long TRACK_MS=150, PRINT_MS=1000;
const float ADC_REF=5.081, DIVIDER=3.0, ALPHA=0.15;
float fBL=0,fBR=0,fTL=0,fTR=0;
bool initialized=false, tracking=true, relayTest=false;
int BL,BR,TL,TR, hCount=0,vCount=0,hPrev=0,vPrev=0;
unsigned long lastTrack=0,lastPrint=0;
String command="";
void setRelay(bool on) {
  relayTest=on;
  digitalWrite(RELAY_PIN,on?RELAY_ON:RELAY_OFF);
}
void readLDRs() {
  int b=analogRead(BL_PIN), r=analogRead(BR_PIN);
  int t=analogRead(TL_PIN), q=analogRead(TR_PIN);
  if(!initialized) { fBL=b;fBR=r;fTL=t;fTR=q;initialized=true; }
  else { fBL+=ALPHA*(b-fBL); fBR+=ALPHA*(r-fBR);
         fTL+=ALPHA*(t-fTL); fTR+=ALPHA*(q-fTR); }
  BL=(int)fBL;BR=(int)fBR;TL=(int)fTL;TR=(int)fTR;
}
float readPackVoltage() {
  analogRead(BAT_PIN); // discard first ADC sample after channel switch
  unsigned long sum=0;
  for(byte i=0;i<20;i++) sum+=analogRead(BAT_PIN);
  return (sum/20.0)*ADC_REF/1023.0*DIVIDER;
}
void moveH(int a) {
  a=constrain(a,H_MIN,H_MAX);
  if(a!=hAngle){hAngle=a;horizontal.write(a);}
}
void moveV(int a) {
  a=constrain(a,V_MIN,V_MAX);
  if(a!=vAngle){vAngle=a;vertical.write(a);}
}
int stepFor(int diff){return abs(diff)<180?1:2;}
void trackSun() {
  readLDRs();
  if((TL+TR+BL+BR)/4<MIN_LIGHT){hCount=vCount=0;hPrev=vPrev=0;return;}
  int hd=((TL+BL)/2)-((TR+BR)/2);
  int vd=((TL+TR)/2)-((BL+BR)/2);
  int hs=abs(hd)>TOL?(hd>0?1:-1):0;
  int vs=abs(vd)>TOL?(vd>0?1:-1):0;
  hCount=(hs!=0 && hs==hPrev)?hCount+1:0;
  vCount=(vs!=0 && vs==vPrev)?vCount+1:0;
  hPrev=hs;vPrev=vs;
  if(hCount>=3){moveH(hAngle+hs*H_DIRECTION*stepFor(hd));hCount=0;}
  if(vCount>=3){moveV(vAngle+vs*V_DIRECTION*stepFor(vd));vCount=0;}
}
void commandLine(String s){
  s.trim();s.toUpperCase();
  if(s=="ON"){tracking=true;Serial.println("Tracking ON");}
  else if(s=="OFF"){tracking=false;Serial.println("Tracking OFF");}
  else if(s=="CENTER"){tracking=false;moveH(90);moveV(90);}
  else if(s=="R OFF"){setRelay(false);Serial.println("Relay OFF");}
  else if(s=="R ON"){
    // BENCH TEST ONLY: no charging contacts connected.
    setRelay(true);Serial.println("Relay ON - isolated test only");
  }
  else if(s=="STATUS"){printStatus();}
  else if(s.startsWith("H ")){
    int a=s.substring(2).toInt();
    if(a>=H_MIN && a<=H_MAX){tracking=false;moveH(a);}
  }
  else if(s.startsWith("V ")){
    int a=s.substring(2).toInt();
    if(a>=V_MIN && a<=V_MAX){tracking=false;moveV(a);}
  }
}
void readSerial(){
  while(Serial.available()){
    char c=Serial.read();
    if(c=='\n'||c=='\r'){
      if(command.length()){commandLine(command);command="";}
    } else if(command.length()<30) command+=c;
  }
}
void printStatus(){
  readLDRs();
  Serial.print("BAT:");Serial.print(readPackVoltage(),3);
  Serial.print("V TL:");Serial.print(TL);
  Serial.print(" TR:");Serial.print(TR);
  Serial.print(" BL:");Serial.print(BL);
  Serial.print(" BR:");Serial.print(BR);
  Serial.print(" H:");Serial.print(hAngle);
  Serial.print(" V:");Serial.print(vAngle);
  Serial.print(" TRACK:");Serial.print(tracking?"ON":"OFF");
  Serial.print(" RELAY:");Serial.println(relayTest?"TEST ON":"OFF");
}
void setup(){
  digitalWrite(RELAY_PIN,RELAY_OFF);
  pinMode(RELAY_PIN,OUTPUT);
  Serial.begin(9600);
  horizontal.attach(H_PIN);vertical.attach(V_PIN);
  horizontal.write(hAngle);vertical.write(vAngle);
  setRelay(false);
  delay(800);readLDRs();
  Serial.println("Solar tracker: standalone AUTO; relay OFF");
  Serial.println("Commands: ON OFF CENTER H 90 V 90 STATUS R ON R OFF");
}
void loop(){
  readSerial();unsigned long now=millis();
  if(tracking && now-lastTrack>=TRACK_MS){lastTrack=now;trackSun();}
  if(now-lastPrint>=PRINT_MS){lastPrint=now;printStatus();}
}
```
