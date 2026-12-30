---
title: RaceRoom
layout: default
parent: Game Specific
nav_order: 100
---

# RaceRoom Racing Experience
The full inventory of RaceRoom Racing Experience related properties.

**P**{: .label .label-pro .mx-0 .mb-1 } Available in **Team Pro**{: .mr-6 }
**S**{: .label .label-starter .mx-0 .mb-1 } Available in **Team Starter**

## Session

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Session.TotalLaps` | `int` | The race's laps (`-1` outside a lap race) | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Session.Penalty` | `int` | Penalties the player still has to serve, any kind (`0` none) | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Flags

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Flag.Yellow1` | `int` | `1` while sector 1 is under yellow | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Flag.Yellow2` | `int` | `1` while sector 2 is under yellow | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Flag.Yellow3` | `int` | `1` while sector 3 is under yellow | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Info

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Info.HeadLights` | `int` | `1` while the headlights are on | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Info.Torque` | `double` | Engine torque | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Vehicle

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Vehicle.EngineBrake` | `double` | Engine braking setting | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Vehicle.SoC` | `double` | Hybrid battery state of charge, percentage | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Virtual Energy

Measured the same way as in LMU. `VE.Current` is `-1` for a car without Virtual Energy.

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `VE.Current` | `double` | Virtual Energy left, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `VE.LastLapConsumption` | `double` | Virtual Energy % used on the last lap | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `VE.Average5` | `double` | Virtual Energy % per lap over the last 5 clean laps | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `VE.PerLap` | `double` | Virtual Energy % per lap over every clean lap of the session | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `VE.CurrentLapConsumption` | `double` | Virtual Energy % used so far on the current lap | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `VE.EstimatedLaps` | `double` | Laps the Virtual Energy left lasts | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `VE.RemainingTime` | `TimeSpan` | Time the Virtual Energy left lasts, at the 5 lap average lap time | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Incidents

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Incident.Count` | `int` | The player's incident points this session | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Incident.Max` | `int` | Incident points allowed before a penalty | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## DRS

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `DRS.Available` | `int` | `1` when DRS can be used | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `DRS.Engaged` | `int` | `1` while DRS is open | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `DRS.Equipped` | `int` | `1` when the car has DRS | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `DRS.ActivationsLeft` | `int` | DRS activations left | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `DRS.ActivationsTotal` | `int` | DRS activations allowed in total | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Damage

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Damage.Suspension` | `double` | Suspension damage, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Damage.Transmission` | `double` | Transmission damage, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Damage.Aero` | `double` | Aero damage, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Damage.Engine` | `double` | Engine damage, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Tyres 

The compound fitted on each axle and each tyre's grip.

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Tyres.CompoundFL` | `string` | Front left tyre compound name (Primary, Alternate, Soft, Medium, Hard), same as front right | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.CompoundFR` | `string` | Front right tyre compound name | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.CompoundRL` | `string` | Rear left tyre compound name, same as rear right | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.CompoundRR` | `string` | Rear right tyre compound name | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.Grip01` | `double` | Front left tyre grip, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.Grip02` | `double` | Front right tyre grip, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.Grip03` | `double` | Rear left tyre grip, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.Grip04` | `double` | Rear right tyre grip, 0-1 | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

The temperature thresholds of the tyres fitted: below `ColdTemp` the tyre is cold, around `OptimalTemp` it's in its window, above `HotTemp` it's overheating.

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Tyres.ColdTempFL` | `double` | Front left tyre, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.OptimalTempFL` | `double` | Front left tyre, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.HotTempFL` | `double` | Front left tyre, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

| `Tyres.ColdTempFR` | `double` | Front right tyre, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.OptimalTempFR` | `double` | Front right tyre, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.HotTempFR` | `double` | Front right tyre, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

| `Tyres.ColdTempRL` | `double` | Rear left tyre, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.OptimalTempRL` | `double` | Rear left tyre, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.HotTempRL` | `double` | Rear left tyre, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

| `Tyres.ColdTempRR` | `double` | Rear right tyre, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.OptimalTempRR` | `double` | Rear right tyre, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Tyres.HotTempRR` | `double` | Rear right tyre, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

## Brakes

The temperature thresholds of the brakes, read the same way as the tyre ones.

| Property Name | Type | Definition | Tier |
| :--- | :--- | :--- | :--- |
| `Brakes.ColdTempFL` | `double` | Front left brake, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.OptimalTempFL` | `double` | Front left brake, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.HotTempFL` | `double` | Front left brake, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

| `Brakes.ColdTempFR` | `double` | Front right brake, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.OptimalTempFR` | `double` | Front right brake, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.HotTempFR` | `double` | Front right brake, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

| `Brakes.ColdTempRL` | `double` | Rear left brake, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.OptimalTempRL` | `double` | Rear left brake, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.HotTempRL` | `double` | Rear left brake, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |

| `Brakes.ColdTempRR` | `double` | Rear right brake, cold threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.OptimalTempRR` | `double` | Rear right brake, optimal temperature | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
| `Brakes.HotTempRR` | `double` | Rear right brake, hot threshold | **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 } |
