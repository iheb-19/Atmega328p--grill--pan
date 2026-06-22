# Atmega328p--grill--pan
/* 
Write a program that can simulate the operation of a
grill pan. Specifically, you will be able to increase and decrease the
cooking temperature using buttons B2 and B7, respectively. There are
three possible temperatures (low, medium, and high), and the corresponding flame is simulated by
LED L4, whose brightness will be controlled according to the following table:
Cooking Temp. Low Medium High
L4 Brightness 5% of max 50% of max 90% of max

At startup, LED L5 is on, indicating that the grill is active,
while LEDs L1, L2, and L3 light up depending on the cooking temperature
reached using the control buttons.
If the grill remains active at the
maximum temperature for more than 12 seconds, then LED L0 will trigger an alarm by beginning to flash with
a period of 200 msec and a duty cycle of 50%
Finally, the grill automatically turns off when the
RESET button (B4) is pressed, turning off all active LEDs and returning
to its initial state, ready for a new activation command.
*/

#include <avr/io.h>
#include <avr/interrupt.h>

#define B2 (1<<PIND2)
#define B3 (1<<PIND3)
#define B4 (1<<PIND4)
#define B5 (1<<PIND5)
#define B6 (1<<PIND6)
#define B7 (1<<PIND7)

typedef enum{AVVIO, BASSO, MEDIO, ALTO,ALLARME}states_t;
	states_t statocorrente = AVVIO;
	
volatile uint16_t pressed;
volatile uint16_t old=0xff;

volatile uint16_t tick;
volatile uint16_t ciclo;


volatile uint16_t timer;


int main(void)
{
	DDRC |= 0x3f;
	PORTC &=~ 0x3f;
	
	DDRD &=~ 0xfc;
	PORTD |= 0xfc;
	
	TCCR0A |= (1<<WGM01);
	TIMSK0 |= (1<<OCIE0A);
	OCR0A = 15;//-----> 1ms
	
	TCCR1B |= (1<<WGM12);
	TIMSK1 |= (1<<OCIE1A);
	OCR1A =7812;//-----> 0,5s
	
	PCICR |= (1<<PCIE2);
	PCMSK2 |= 0xfc;
	
	/*attivazione timer
	TCCR0B |= (1<<CS00)|(1<<CS02);
	TCCR1B |= (1<<CS10)|(1<<CS12);
	*/
	
	sei();
	
    while(1)
    {
        switch(statocorrente)
		{
			case AVVIO:
			PORTC |= (1<<PORTC5);
			if(pressed==B2)
			{
				statocorrente=BASSO;
				PORTC |= (1<<PORT1);
				PORTC &=~ (1<<PORT2);
				PORTC &=~ (1<<PORT3);
				TCCR0B |= (1<<CS00)|(1<<CS02);
				TCCR1B |= (1<<CS10)|(1<<CS12);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
				PORTC |= (1<<PORTC4);
			}
			
			break;
			
			
			case BASSO:
			if(pressed==B2)
			{
				statocorrente=MEDIO;
				PORTC |= (1<<PORTC1);
				PORTC |= (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
			}
			if(pressed==B7)
			{
				statocorrente=AVVIO;
				PORTC &=~ (1<<PORTC1);
				PORTC &=~ (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				PORTC &=~ (1<<PORTC4);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
			}
			if(pressed==B4)
			{
				statocorrente=AVVIO;
				PORTC &=~ (1<<PORTC1);
				PORTC &=~ (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				PORTC &=~ (1<<PORTC4);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
				TCCR0B &=~ (1<<CS00)|(1<<CS02);
				TCCR1B &=~ (1<<CS10)|(1<<CS12);
			}
			
			
			break;
			
			
			case MEDIO:
			if(pressed==B2)
			{
				statocorrente=ALTO;
				PORTC |= (1<<PORTC1);
				PORTC |= (1<<PORTC2);
				PORTC |= (1<<PORTC3);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
			}
			if(pressed==B7)
			{
				statocorrente=BASSO;
				PORTC |= (1<<PORTC1);
				PORTC &=~ (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				ciclo=0;
				tick=0;
				timer=0;
				pressed=0;
			}
			if(pressed==B4)
			{
				statocorrente=AVVIO;
				PORTC &=~ (1<<PORTC1);
				PORTC &=~ (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				PORTC &=~ (1<<PORTC4);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
				TCCR0B &=~ (1<<CS00)|(1<<CS02);
				TCCR1B &=~ (1<<CS10)|(1<<CS12);
			}
			
			
			break;
			
			
			case ALTO:
			
			if(pressed==B7)
			{
				statocorrente=MEDIO;
				PORTC |= (1<<PORTC1);
				PORTC |= (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
			}
			if(pressed==B4)
			{
				statocorrente=AVVIO;
				PORTC &=~ (1<<PORTC1);
				PORTC &=~ (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				PORTC &=~ (1<<PORTC4);
				ciclo=0;
				tick=0;
				timer=0;
				pressed=0;
				TCCR0B &=~ (1<<CS00)|(1<<CS02);
				TCCR1B &=~ (1<<CS10)|(1<<CS12);
			}
			if (ciclo==24)
			{
				statocorrente= ALLARME;
				PORTC |= (1<<PORTC1);
				PORTC |= (1<<PORTC2);
				PORTC |= (1<<PORTC3);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;
				PORTC |= (1<<PORTC0);
			}
			
			
			break;
			
			case  ALLARME:
			if(pressed==B7)
			{
				statocorrente=MEDIO;
				PORTC |= (1<<PORTC1);
				PORTC |= (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				PORTC &=~ (1<<PORTC0);
				ciclo=0;
				tick=0;
				pressed=0;
				timer=0;			
			}
			if(pressed==B4)
			{
				statocorrente=AVVIO;
				PORTC &=~ (1<<PORTC1);
				PORTC &=~ (1<<PORTC0);
				PORTC &=~ (1<<PORTC2);
				PORTC &=~ (1<<PORTC3);
				PORTC &=~ (1<<PORTC4);
				ciclo=0;
				tick=0;
				timer=0;
				pressed=0;
				TCCR0B &=~ (1<<CS00)|(1<<CS02);
				TCCR1B &=~ (1<<CS10)|(1<<CS12);
			}
			break;
			
			
			
			
		}
		
    }
}
ISR(TIMER1_COMPA_vect)
{
	ciclo++;
}
ISR(TIMER0_COMPA_vect)
{
	timer++;
	tick++;
	if(statocorrente== ALLARME) //COME ALTO MA LAMP ANCHE L0
	{
		if (tick>=18)
		{
			PORTC &=~ (1<<PORTC4);
		}
		if (tick==20)
		{
			PORTC |= (1<<PORTC4);
			tick=0;
		}

			if (timer>=20)
			{
				PORTC &=~ (1<<PORTC0);
			}
			if (timer==40)
			{
				PORTC |= (1<<PORTC0);
				timer=0;
			}
			

		
	}
	if(statocorrente==BASSO) //5%
	{
		if (tick>=1) 
		{
			PORTC &=~ (1<<PORTC4);
			
		}
		if (tick==20) 
		{
			PORTC |= (1<<PORTC4);
			tick=0;
		}
		
	}
	if(statocorrente==MEDIO) //50%
	{
		if (tick>=10) 
		{
			PORTC &=~ (1<<PORTC4);
			
		}
		if (tick==20) 
		{
			PORTC |= (1<<PORTC4);
			tick=0;
		}
		
	}
	if(statocorrente==ALTO) //90%
	{
		if (tick>=18)
		{
			PORTC &=~ (1<<PORTC4);
		}
		if (tick==20)
		{
			PORTC |= (1<<PORTC4);
			tick=0;
		}
		
	}
	
	
	
	
}
ISR(PCINT2_vect)
{
	uint16_t cambiamneto = old^ PIND;
	old=PIND;
	
	if (cambiamneto&(1<<PIND2))
	{
		if ((old&(1<<PIND2))==0)
		{
			pressed= (1<<PIND2);
		}
	}
	if (cambiamneto&(1<<PIND3))
	{
		if ((old&(1<<PIND3))==0)
		{
			pressed= (1<<PIND3);
		}
	}
	if (cambiamneto&(1<<PIND4))
	{
		if ((old&(1<<PIND4))==0)
		{
			pressed= (1<<PIND4);
		}
	}
	if (cambiamneto&(1<<PIND5))
	{
		if ((old&(1<<PIND5))==0)
		{
			pressed= (1<<PIND5);
		}
	}
	if (cambiamneto&(1<<PIND6))
	{
		if ((old&(1<<PIND6))==0)
		{
			pressed= (1<<PIND6);
		}

	}
	if (cambiamneto&(1<<PIND7))
	{
		if ((old&(1<<PIND7))==0)
		{
			pressed= (1<<PIND7);
		}
	}
}
