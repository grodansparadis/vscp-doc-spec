# Class=108 (0x6C) - Energy status

    CLASS1.ENERGY_STATUS

## Description

The state of energy supply and energy markets: what energy costs now and when new prices are known. A node that fetches day-ahead electricity prices (for example from Nord Pool or the ENTSO-E Transparency Platform) sends the price of each price period when the period starts, and tells when the prices of a new day are published. Loads can be switched on these events, for example to charge a car or heat water when the price is low.

Prices are fixed-point numbers with a given number of decimals and a currency given by its numeric [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) code (for example 752 = SEK, 978 = EUR, 578 = NOK, 208 = DKK). Times are in UTC.

## Type=0 (0x00) - General event :id=type0
```
VSCP_TYPE_ENERGY_STATUS_GENERAL
```
General Event.

----

## Type=1 (0x01) - Energy price :id=type1
```
VSCP_TYPE_ENERGY_STATUS_PRICE
```
The price of energy for a price period. Sent when the period starts, so it is the price from now until the end of the period (and the previous price has ended). A node with day-ahead prices sends it at the start of every period, every 15 minutes or every hour.

 | Data byte | Description | 
 | :---------: | ----------- | 
 | 0         | Index. Identifies the price (for example the price area) when a node sends more than one. Set to zero if not used. | 
 | 1         | Coding. Bits 7-6: energy unit the price is for: 0 = kWh, 1 = MWh, 2-3 reserved. Bits 5-3: reserved, set to zero. Bits 2-0: number of decimals *d* (0-7). | 
 | 2-4       | Price, a 24-bit signed integer (two's complement), MSB first. The price is this value / 10<sup>*d*</sup>, in the currency of bytes 5-6 per the energy unit of byte 1. Prices can be negative. | 
 | 5-6       | Currency, the numeric ISO 4217 code, MSB first (752 = SEK, 978 = EUR). | 
 | 7         | Period. Bit 7: length of the period: 0 = 15 minutes, 1 = 60 minutes. Bits 6-0: the number of the period in the UTC day, starting at 0. The period starts number × length after 00:00 UTC. | 

**Example:** 1.13454 SEK per kWh from 12:15 to 12:30 UTC: byte 1 = 0x05 (kWh, five decimals), bytes 2-4 = 0x01 0xBB 0x2E (113454), bytes 5-6 = 0x02 0xF0 (752, SEK), byte 7 = 0x31 (period 49 of 15 minutes, 49 × 15 = 735 minutes = 12:15 UTC).

With a 24-bit value the sender picks the number of decimals so that the price fits (-8 388 608 to 8 388 607).

See also [Type=2 (Energy prices published)](./class1.energy_status.md#type2).

----

## Type=2 (0x02) - Energy prices published :id=type2
```
VSCP_TYPE_ENERGY_STATUS_PRICES_PUBLISHED
```
New energy prices are known: the day-ahead prices of a delivery day have been published (or fetched by the node). A node that keeps the prices in registers sends this when the prices of a new day are there to read.

 | Data byte | Description | 
 | :---------: | ----------- | 
 | 0         | Index, as in [Type=1 (Energy price)](./class1.energy_status.md#type1). Set to zero if not used. | 
 | 1-2       | Year of the delivery day, MSB first. | 
 | 3         | Month of the delivery day (1-12). | 
 | 4         | Day of the delivery day (1-31). | 
 | 5         | Number of price periods of the day (for example 96 periods of 15 minutes, 92 or 100 on the days daylight saving time starts or ends in the market's time zone). | 
 | 6         | Bit 7: length of the periods: 0 = 15 minutes, 1 = 60 minutes. Bits 6-0: reserved, set to zero. | 

The delivery day is the market's day (for Nord Pool and ENTSO-E, the day in Central European Time).

----

[filename](./bottom_copyright.md ':include')