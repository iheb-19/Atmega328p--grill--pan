# ATmega328P Grill Pan Controller

Embedded C application for the ATmega328P microcontroller that simulates a grill pan temperature control system. Implements a 5-state finite state machine (FSM) with software PWM for flame brightness simulation and an independent alarm flashing routine — all driven by hardware timer interrupts.

---

## Features

- **3 cooking temperatures** (Low / Medium / High) selectable via buttons
- **Software PWM flame simulation** via LED L4 at 5%, 50%, and 90% brightness
- **Overheat alarm** (LED L0 flashing at 200ms / 50% duty cycle) if High temperature held for more than 12 seconds
- **5-state FSM**: AVVIO → BASSO → MEDIO → ALTO → ALLARME
- **Pin-change interrupt (PCINT2)** for debounced button input on PORTD
- **Hardware reset** via B4, returning system to initial state

---

## Temperature Modes

| Mode    | L4 Brightness | L1  | L2  | L3  |
|---------|--------------|-----|-----|-----|
| Low     | 5%           | ON  | OFF | OFF |
| Medium  | 50%          | ON  | ON  | OFF |
| High    | 90%          | ON  | ON  | ON  |
| Alarm   | 90%          | ON  | ON  | ON  |

---

## Hardware Mapping

| Pin          | Function                          |
|--------------|-----------------------------------|
| PORTD2 (B2)  | Increase temperature              |
| PORTD7 (B7)  | Decrease temperature              |
| PORTD4 (B4)  | Reset (turn off grill)            |
| PORTC0 (L0)  | Overheat alarm (flashing)         |
| PORTC1 (L1)  | Temperature indicator             |
| PORTC2 (L2)  | Temperature indicator             |
| PORTC3 (L3)  | Temperature indicator             |
| PORTC4 (L4)  | Flame simulation (PWM)            |
| PORTC5 (L5)  | System active indicator           |

---

## Timer Configuration

| Timer  | Role                        | OCR Value | Interval |
|--------|-----------------------------|-----------|----------|
| Timer0 | PWM tick (flame + alarm)    | 15        | 1 ms     |
| Timer1 | Overheat duration counter   | 7812      | 500 ms   |

Both timers use CTC mode with prescaler 1024.

---

## State Machine

```
AVVIO ──[B2]──► BASSO ──[B2]──► MEDIO ──[B2]──► ALTO ──[12s @ HIGH]──► ALLARME
  ▲               │                │               │                        │
  └───[B4]────────┴────────────────┴───────────────┴────────[B4]────────────┘
                [B7] moves down one level at each state
```

- **AVVIO**: system on standby, L5 on, waiting for first B2 press
- **BASSO**: low flame, 5% PWM on L4
- **MEDIO**: medium flame, 50% PWM on L4
- **ALTO**: high flame, 90% PWM on L4, overheat timer active
- **ALLARME**: overheat detected, L0 flashes independently at 200ms/50%, flame stays at 90%

---

## PWM Implementation

Software PWM is implemented inside `ISR(TIMER0_COMPA_vect)` with a 20-tick period (20ms):

| Mode   | ON ticks | OFF ticks | Duty cycle |
|--------|----------|-----------|------------|
| Low    | 1        | 19        | 5%         |
| Medium | 10       | 10        | 50%        |
| High   | 18       | 2         | 90%        |

The alarm LED (L0) uses a separate counter (`timer`) within the same ISR, running at 40-tick period (40ms effective at 200ms visual due to scaling), independently of the flame PWM.

---

## Technical Highlights

- Bare-metal C, no Arduino libraries
- Dual independent PWM channels in a single ISR (flame + alarm)
- FSM with clean state transitions and full variable reset on state change
- Volatile variables for safe ISR ↔ main loop communication
- PCINT2 interrupt for real-time button detection with edge detection

---

## Build

Compiled with AVR-GCC for ATmega328P (16 MHz clock).

```bash
avr-gcc -mmcu=atmega328p -DF_CPU=16000000UL -O2 -o grill.elf main.c
avr-objcopy -O ihex grill.elf grill.hex
avrdude -c arduino -p m328p -P /dev/ttyUSB0 -b 115200 -U flash:w:grill.hex
```

---

## Author

Ehab Guezmir — B.Sc. Computer Engineering and Automation, eCampus University
