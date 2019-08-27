Welcome to the aerosquirt wiki!

There have been a smattering of posts from very brave Experimental Aircraft builders who have attempted to adapt an off-the-shelf electronic fuel and spark management system for aircraft use.  This repo attempts to outline the steps and parts in a "How To" fashion.

## Safety

First, this system is not "fail safe" and it does not fail gracefully.  A completely redundant and independent fuel and spark system should be installed.  A recommended "simple as dirt" system for a legacy aircraft will be outlined below as well as pre-flight checks and operation.

## Why?

Most aircraft are carburated.  While they work very well, they suffer from carb icing and the fuel/air mixture is very imprecise.  Mechanical fuel injection (MFI) is common in newer aircraft especially.  These systems eliminate the icing concerns, and they can be tuned to improve fuel flow, the tuning is limited.  MFI also suffers from difficult hot-starts as after shut-down the fuel in the lines boils dumping raw fuel into the intake ports and leaving a void behind it. This causes a "flooded start" which rapidly transitions to starved idle as the void behind the fuel is consumed.

Electronic Fuel Injection has been in regular use in automotive engines for 20+ years. It has a good history and is generally well regarded.  It improves not only the fuel delivery for good clean starts on every start but very precise fuel air balancing for all power regimes is possible.  It also controls the spark advance and the two in concert can dramatically improve engine operation, reliability and efficiency.  EFI also alleviates "engine management" from the pilot's continuous duty.  The EFI controller is ensuring the correct fuel/air mixture is being delivered to the engine for any throttle, RPM and ambient air temperature and pressure.

## Goals

* Efficiency; Far better dynamic fuel balancing from mass-flow-trimmed sequential fuel injection. The induction system is very imbalanced, and it is difficult to statically trim injectors. Also, dynamic spark advance is another 5% improvement in BSFC.
* Better and safer starts (especially hot)
* Simpler pilot operation (no mixture knob to manage or leave too lean/rich by accident)
* Better, cleaner, correctly-operating (detonation/pre-ignition) as the engine will always operating at ideal fuel/air mixture for the requested MAF/HP.

## Non-goals:
* Speed/Power (it is what it is, I'm not a power wonk)
* Science project... not the place for it. Needs to just work
* Go cheap

## The engine

A mechanically injected Lycoming IO-320-B2C of 160 rated horse power at 2700 RPM. It is air-cooled, horizontally opposed, 4-cylinder, normally aspirated of 320 cubic inch displacement. I am running a dual Garmin G3X Electronic Flight Instrumentation System (EFIS) with integrated Engine Monitoring System (EMS). That means all four cylinders are monitoring exhaust and cylinder head temp and I also have oil temperature (think H20 for air cooled), oil pressure, MAP, outside air temp, fuel pressure, fuel flow and tach.

## System

### Components

#### Electric
* Speeduino (EMS)
* Manifold Pressure Sensor (MAP)
* Air Temperature Sensor (AT)
* Throttle Position Sensor (TPS)
* Cylinder Head Temperature (CHT)
* Connection harnesses
* Wire
* Fuse

#### Ignition
* Quad Coil Pack
* Sparkplug leads
* Sparkplug adapters
* Sparkplugs

#### Fuel
* Throttle body with backup low-pressure injector
* Fuel Injectors
* Fuel Injector bosses
* Fuel lines
* Fuel pump
* Fuel manifold
* Fuel pressure regulator

#### Redundant backup system
* Fuel Header tank
* magneto
* on/off fuel valve

## EFI Failure and backup

## Fuel System

The EFI needs fuel to flow to the fuel rail distributor at a very precise pressure. To do this it uses a pressure regulator, that regulator sends excess fuel back to a small 2-3g emergency reserve header tank behind the firewall.  This tank, when full, recirculates back through the fuel valve selector switch to the source tank feeding the system.

So in normal operation fuel flows from either the left or right tank, through the fuel valve, then a filter, then a constant duty electric fuel pump to the fuel rail out the regulator back to the emergency fuel tank then back through the second port in the fuel valve back to the fuel tank it came from.

When the EFI system is disabled or fails

## Throttle Body

The throttle body is a critical aspect of the safety of this design.  It's one of the components required as a critical backup.  In normal use it only controls the manifold pressure to control total power output.  When the EFI component is disabled or malfunctioning, the throttle body will also meter emergency fuel under gravity to the manifold to allow the engine to continue to run until the emergency fuel reservoir is consumed in approximately 30 minutes.

## Engine Management Unit (EMU)

I've researched many "after market" EFI / squirt / jolts projects.  I like the Speeduino Teensy 3.5 8x8.  I've chosen this board because it offers 4-cylinder trimming standard, includes a manifold pressure sensor and the entire project is open-source so I can read schematics and code.  There's also a strong and active community behind it.

-Bruce