# maxem-energy-solutions

## Fixed values
- Grid maximum import = 25kW;
- Battery/ storage = 10kWh;
- Battery charge/ discharge = 5kW;
- EV charger, maximum = 11kW;

## Requirements
- Charger power may not be higher than charger_demand_kw;
- If more solar than consumption then charge battery **until full**;
- If less solar than consumption the deplete battery **until empty**;
- **NEVER** import more then 25kW from the grid;
- The battery charge/ discharge limit is 5kW if more is needed, pull from the grid;
- Solar can not consome power;
- Charger can not be negative number;

Positive value = import power.
Negative value = export power.

## Formulas
- Power(W) = Voltage(V = 230) * current(A);
- Energy(kWh) = Power(kW) * Time(Hours = 0.25);
- Grid = Building + Charger + Battery + Solar; 

## First thoughts
I need to put the data in a table and make an array of objects determined by the time.


```
[
  {
    id: 1,
    time: 0:00
    solar_kw: 0,
    building_kw: 0.4,
    charger_demand_kw: 0
    ]
  }
  {
  etc.
  }
]
```
_(Array of objects)_

- id: INT primary key;
- Time: TIMESTAMP;
- solar_kw: FLOAT;
- building_kw: FLOAT;

The data needs to be accessable via a **GET request** so the front-end can turn the data into a clear graph. Before the data is accessed it needs to be **handled** and **validated**. I need to get the amount that is needed per timeperiod and compare that to the charge/ discharge rate of the battery. If that is not enough, pull power from the grid. I need to cap the pull amount of the grid to 25 kWh.
