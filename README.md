# Black-Box-System-for-Aircraft
This project simulates an aircraft black box.It continuously monitors and stores critical flight parameters.If an accident/crash occurs,the system stores the last known readings in EEPROM.This project is useful for aviation safety and accident investigation.
#include <avr/io.h>
#include <util/delay.h>
#include <avr/eeprom.h>

#define BUZZER PB0   // Alarm buzzer

// Function to initialize ADC
void ADC_Init() {
    ADMUX = (1<<REFS0);  // Reference voltage = AVcc
    ADCSRA = (1<<ADEN) | (1<<ADPS1) | (1<<ADPS0); // Enable ADC, prescaler=8
}

// Function to read from ADC channel
uint16_t ADC_Read(uint8_t channel) {
    ADMUX = (ADMUX & 0xF0) | (channel & 0x0F); // Select channel
    ADCSRA |= (1<<ADSC);                       // Start conversion
    while(ADCSRA & (1<<ADSC));                 // Wait for conversion
    return ADC;
}

int main(void) {
    DDRB |= (1<<BUZZER);  // Buzzer as output
    ADC_Init();           // Initialize ADC
    
    uint16_t altitude, temperature, vibration;
    
    while(1) {
        altitude = ADC_Read(0);    // Sensor 1: Altitude
        temperature = ADC_Read(1); // Sensor 2: Temperature
        vibration = ADC_Read(2);   // Sensor 3: Vibration
        
        // Store data in EEPROM
        eeprom_write_word((uint16_t*)0, altitude);
        eeprom_write_word((uint16_t*)2, temperature);
        eeprom_write_word((uint16_t*)4, vibration);
        
        // If high vibration detected, simulate crash alarm
        if(vibration > 800) {
            PORTB |= (1<<BUZZER);   // Turn ON buzzer
        } else {
            PORTB &= ~(1<<BUZZER);  // Turn OFF buzzer
        }
        
        _delay_ms(1000); // 1 second delay
    }
}
