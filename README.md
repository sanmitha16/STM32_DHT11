
# STM32 DHT11 Temperature & Humidity Monitor with I2C LCD

# Project Description

This project implements a temperature and humidity monitoring system using the DHT11 sensor interfaced with an STM32 microcontroller, with output displayed on a 16x2 LCD via I2C communication.

The system uses STM32 HAL drivers and a hardware timer (TIM1) to generate precise microsecond delays, which are essential for decoding the single-wire protocol of the DHT11 sensor.

---

# Working Principle 

1. The STM32 sends a start signal to the DHT11 by pulling the data line LOW for 18 ms.
2. The DHT11 responds with an acknowledgment signal.
3. The sensor transmits 40 bits of data:
    a. Humidity (integer + decimal)
    b. Temperature (integer + decimal)
    c. Checksum
4. The microcontroller decodes the data using precise timing.
5. Temperature and humidity values are displayed on the LCD.

---

# STM32CubeMX Configuration

🔹 GPIO : 
- PA1 configured as Output Push-Pull
- Dynamically switched between input/output in software

🔹 Timer Configuration (TIM1) : 
- Prescaler = 15 (for 16 MHz clock)
- Counter Period = 65535

🔹I2C Configuration : 
- I2C1 enabled
- Clock speed = 100 kHz (standard mode)

---

# Key Code Snippets & Explanation

1. Microsecond Delay : 

```c
void delay_us(uint16_t us)
{
    __HAL_TIM_SET_COUNTER(&htim1, 0);
    while (__HAL_TIM_GET_COUNTER(&htim1) < us);
}
```

Explanation :
1. Timer counter is reset to 0
2. It counts up in microseconds

2. DHT11 Start Signal : 

```c
void DHT11_Start(void)
{
    Set_Pin_Output(GPIOA, GPIO_PIN_1);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_RESET);
    HAL_Delay(18);

    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_SET);
    delay_us(20);

    Set_Pin_Input(GPIOA, GPIO_PIN_1);
}
```

Explanation :
1. Pull LOW for 18 ms → wake sensor
2. Pull HIGH briefly → prepare for response
3. Switch to input → listen to sensor

3. Reading Data from DHT11 : 

```c
uint8_t DHT11_Read(void)
{
    uint8_t i = 0, j;

    for (j = 0; j < 8; j++)
    {
        while (!(HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_1)));
        delay_us(40);

        if (!(HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_1)))
            i &= ~(1 << (7 - j));
        else
            i |= (1 << (7 - j));

        while ((HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_1)));
    }

    return i;
}
```
Explanation :
1. Reads 8 bits (1 byte)
2. Timing determines bit value:
3. Short HIGH → 0
4. Long HIGH → 1

4. LCD Display Logic : 

```c
sprintf(buffer, "Temp: %d C", Temp_byte1);
lcd_put_cur(0, 0);
lcd_send_string(buffer);

sprintf(buffer, "Hum: %d %%", Rh_byte1);
lcd_put_cur(1, 0);
lcd_send_string(buffer);
```

Explanation :
1. Formats data into readable strings
2. Displays temperature on row 1
3. Displays humidity on row 2

---

# Learning Outcomes
1. Embedded system design using STM32
2. Interfacing sensors using timing-critical protocols
3. Using hardware timers for precise delays
4. I2C communication with peripheral devices
5. Writing modular and reusable embedded code

=======
