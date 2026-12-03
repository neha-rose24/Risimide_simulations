/**
 * IOT Board Example - 7 Segment Even Number Demo
 * Ascending: 0 to 98
 * Descending: 98 to 0
 */

#include <stdio.h>
#include "halo.h"

// Function to check even numbers
int is_even(int n)
{
    return (n % 2 == 0);
}

int fw_main(void)
{
    int num;
    int digit0, digit1;

    // Enable 7-segment display
    WRITE_REGISTER(0x40000000, 0xFF);
    WRITE_REGISTER(0x40000008, 0x00);

    while (1)
    {
        // Ascending: 0 to 98
        for (num = 0; num <= 99; num++)
        {
            if (is_even(num))
            {
                digit0 = num / 10;
                digit1 = num % 10;

                // Display number
                WRITE_REGISTER(0x40000008,
                               (digit1 << 4) | digit0);

                delay_us(500);
            }
        }

        // Descending: 98 to 0
        for (num = 98; num >= 0; num--)
        {
            if (is_even(num))
            {
                digit0 = num / 10;
                digit1 = num % 10;

                // Display number
                WRITE_REGISTER(0x40000008,
                               (digit1 << 4) | digit0);

                delay_us(500);
            }
        }
    }

    return 0;
}