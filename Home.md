Welcome to the aerosquirt wiki!

There have been a smattering of posts from very brave Experimental Aircraft builders who have attempted to adapt an off-the-shelf electronic fuel and spark management system for aircraft use.  This repo attempts to outline the steps and parts in a "How To" fashion.

## Safety

First, this system is not "fail safe" and it does not fail gracefully.  A completely redundant and independent fuel and spark system should be installed.  A recommended "simple as dirt" system for a legacy aircraft will be outlined below as well as pre-flight checks and operation.

## Why?

Most aircraft are carburated.  While they work very well, they suffer from carb icing and the fuel/air mixture is very imprecise.  Mechanical fuel injection (MFI) is common in newer aircraft especially.  These systems eliminate the icing concerns, and they can be tuned to improve fuel flow, the tuning is limited.  MFI also suffers from difficult hot-starts as after shut-down the fuel in the lines boils dumping raw fuel into the intake ports and leaving a void behind it. This causes a "flooded start" which rapidly transitions to starved idle as the void behind the fuel is consumed.

Electronic Fuel Injection has been in regular use in automotive engines for 20+ years. It has a good history and is generally well regarded.  It improves not only the fuel delivery for good clean starts on every start but very precise fuel air balancing for all power regimes is possible.  It also controls the spark advance and the two in concert can dramatically improve engine operation, reliability and efficiency.  EFI also alleviates "engine management" from the pilot's continuous duty.  The EFI controller is ensuring the correct fuel/air mixture is being delivered to the engine for any throttle, RPM and ambient air temperature and pressure.

## System

### Components

#### Electric
* MicroSquirt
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