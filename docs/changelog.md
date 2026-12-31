---
title: Changelog
layout: default
nav_order: 50
---

# Changelog
All notable TeamLINQ changes related to the available properties and features are documented in this file. 

## v4.4.0.0 (Dec 31, 2026) **Latest**{: .label .label-green .mx-0 }

* New Fuel Plan Properties: the rest of the race worked out by the plugin (the fuel margin setting kept as the reserve). Text values are empty while unknown
  * Added `(string) TeamLINQ.Fuel.LapsToGo`: laps left to the finish (a timed race to the lap the player will finish on) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.Session.FinishLap`: timed sessions, the lap the player will finish on **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Fuel.ToRefuel`: fuel to add to finish, at most what fits in the tank **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Fuel.ToFinish`: fuel left at the finish **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Fuel.Stops`: stops to finish, this one included **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.VE.ToRefuel`, `TeamLINQ.VE.ToFinish` and `TeamLINQ.VE.Stops`: the same in Virtual Energy, % (LMU, RaceRoom) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(bool) TeamLINQ.VE.Limiting`: Virtual Energy runs out before the fuel **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New Pit Window and Target Properties (Pro members and above; empty for everyone else)
  * Added `(string) TeamLINQ.PitWindow.Open` and `TeamLINQ.PitWindow.Close`: the first and last lap to make the next stop on (F1: the game's last lap, no first lap) **P**{: .label .label-pro .mx-0 }
  * Added `(string) TeamLINQ.PitWindow.Stops`: stops to finish, 0 when none is needed **P**{: .label .label-pro .mx-0 }
  * Added `(bool) TeamLINQ.PitWindow.VE`: the window comes from Virtual Energy **P**{: .label .label-pro .mx-0 }
  * Added `(string) TeamLINQ.Target.Value`: fuel (or Virtual Energy) to use per lap to reach the finish, or with stops still to make, to save one **P**{: .label .label-pro .mx-0 }
  * Added `(bool) TeamLINQ.Target.VE`: the target is in Virtual Energy **P**{: .label .label-pro .mx-0 }
  * Added `(string) TeamLINQ.Target.State`: `ok`, `tight` (the average within 5% of the target), `stop` (a stop can't be saved yet) or `pit` (a stop can be saved) **P**{: .label .label-pro .mx-0 }
  * Added `(string) TeamLINQ.Target.Delta`: last lap's use minus the target **P**{: .label .label-pro .mx-0 }
* New [iRacing Properties](/properties/iracing.html)
  * Added `(double) TeamLINQ.Vehicle.Heading`: the direction the car points, in radians from north **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Changed `(double) TeamLINQ.Vehicle.BrakeMIG` is now live when the car sends it (it was always the car setup's value) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [Automobilista 2 Properties](/properties/automobilista.html)
  * Added `(double) TeamLINQ.Vehicle.Heading`: the direction the car points, in radians from north **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Info.ClutchTemp`: the clutch temperature, in SimHub's temperature unit **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Info.ClutchWear`: the clutch wear, from 0 (new) to 1 **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(bool) TeamLINQ.Info.ClutchOverheated` and `(bool) TeamLINQ.Info.ClutchSlipping`: the game's own clutch warnings **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }

## v4.3.0.0 (Nov 30, 2026)

* Added `(Array) TeamLINQ.Opponents.LapTimeAverage5`: each car's lap time averaged over its last 5 clean laps **P**{: .label .label-pro .mx-0 }
* Added `(double) TeamLINQ.VE.PerLap`: Virtual Energy % per lap over every clean lap of the session (LMU) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(double) TeamLINQ.VE.CurrentLapConsumption`: Virtual Energy % used so far on the current lap (LMU) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(TimeSpan) TeamLINQ.VE.RemainingTime`: time the Virtual Energy left lasts, at the 5 lap average lap time (LMU) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(bool) TeamLINQ.Held.VEPerLap` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [iRacing Properties](/properties/iracing.html)
  * Added `(TimeSpan) TeamLINQ.LapTime.Estimate`: iRacing's estimated lap time for the player's car at this track **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Changed `(double) TeamLINQ.Fuel.Max` is now the tank the session allows, with the race's fuel limit applied (it was the full tank) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [RaceRoom Properties](/properties/rrre.html)
  * Added `(int) TeamLINQ.Session.Penalty` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Flag.Yellow1/2/3` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.Tyres.CompoundFL/FR/RL/RR` (one compound per axle) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Tyres.Grip01/02/03/04` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Vehicle.EngineBrake` and `(double) TeamLINQ.Vehicle.SoC` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Info.Torque` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added Virtual Energy, as LMU: `(double) TeamLINQ.VE.Current`, `VE.LastLapConsumption`, `VE.Average5`, `VE.PerLap`, `VE.CurrentLapConsumption`, `VE.EstimatedLaps` and `(TimeSpan) TeamLINQ.VE.RemainingTime` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Changed `(int) TeamLINQ.Session.TotalLaps` now has the race's laps (it was always empty in RaceRoom) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }

## v4.2.0.0 (Nov 19, 2026)

* Added `(int) TeamLINQ.Session.WetnessTrend`: the track getting wetter or drying (iRacing, LMU, rFactor 2, ACC) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Changed `(double) TeamLINQ.Session.AirTemp` and `TeamLINQ.Session.TrackTemp` now follow `Unit.Temp` in F1 and Automobilista 2 too (they were always °C there) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [iRacing Properties](/properties/iracing.html)
  * Added `(double) TeamLINQ.Weather.Raining`: how hard it's raining now, from iRacing's `Precipitation` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }

## v4.0.0.0 (Oct 20, 2026)

* Added `(TimeSpan) TeamLINQ.LapTime.Average5` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(TimeSpan) TeamLINQ.LapTime.Average10` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(double) TeamLINQ.Fuel.Average5` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(double) TeamLINQ.Session.SectorProgress` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(double) TeamLINQ.Session.SectorTime` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(int) TeamLINQ.Session.SectorLearned` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Added `(int) TeamLINQ.Session.IsSimhubReplay` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [LMU Properties](/properties/lmu.html)
  * Added `(double) TeamLINQ.VE.Average5` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.VE.EstimatedLaps` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Changed `(double) TeamLINQ.VE.LastLapConsumption` is now measured by the plugin and no longer needs the NeoRed Plugin **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Changed `(string) TeamLINQ.Tyres.CompoundFL/FR/RL/RR` now come from LMU itself (one compound per axle) and no longer need the NeoRed Plugin **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Removed `(double) TeamLINQ.VE.Max` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(Array) TeamLINQ.Opponents.VE`, `TeamLINQ.Opponents.TyreCompound` and `TeamLINQ.Opponents.TyreWear`: each car's virtual energy, tyre compound and tread left **P**{: .label .label-pro .mx-0 }
  * Added `(Array) TeamLINQ.Opponents.ClassLabel` and `(string) TeamLINQ.Session.CarClassLabel`: each car's class label from the car data **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Weather.Raining` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Weather.DarkCloud` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Info.Overheating` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Session.Penalty` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(Array) TeamLINQ.Opponents.Flags`: each car's blue flag, local yellow, penalties and disqualification **P**{: .label .label-pro .mx-0 }
* New [iRacing Properties](/properties/iracing.html)
  * Added `(Array) TeamLINQ.Opponents.Flags`: each car's black, furled black, repair (meatball), blue and disqualified flags **P**{: .label .label-pro .mx-0 }
  * Added `(double) TeamLINQ.Player.iRatingChange` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Player.ClassSoF` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.Info.EngineWarnings` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [EA Sports WRC Properties](/properties/eawrc.html)
  * Added `(double) TeamLINQ.Session.TrackPositionDistance` (distance along the stage, as Assetto Corsa Rally) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [rFactor 2 Properties](/properties/rf2.html)
  * Added `(string) TeamLINQ.Tyres.CompoundFL/FR/RL/RR` (one compound per axle) **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Session.Wetness` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Weather.Raining` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Weather.DarkCloud` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Info.Overheating` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Session.Penalty` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [Lap Review Properties](/properties/player.html#lap-review): the last completed lap, measured by the plugin
  * Added `(string) TeamLINQ.LapReview.Lap` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.LapTime` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.Delta` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.DeltaReference` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.Valid` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.Incidents` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.Sectors` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.FuelUsed` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.FuelLeft` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.VEUsed` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.VELeft` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.TopSpeed` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.TyreWearFL` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.TyreWearFR` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.TyreWearRL` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.TyreWearRR` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.Position` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.PositionGain` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.ClassPosition` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.ClassPositionGain` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.GapAhead` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.GapAheadChange` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.GapBehind` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.LapReview.GapBehindChange` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New [Pit Loss Properties](/properties/session.html#pit-loss): what a pit stop costs the player's class at the track, learned by the plugin
  * Added `(string) TeamLINQ.PitLoss.DriveThrough` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.PitLoss.Stop` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.PitLoss.Standing` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.PitLoss.Stretch` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.PitLoss.Samples` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.PitLoss.Spent` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.PitLoss.Stood` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.PitLoss.Source` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* Fuel averages, last lap consumption and tire / brake values now keep their last known value when the sim stops sending them (garage, menus, a new session), until the car or track changes
* New Held Properties: true while that value shows its last known value instead of a live one
  * Added `(bool) TeamLINQ.Held.FuelPerLap` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(bool) TeamLINQ.Held.FuelAverage5` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(bool) TeamLINQ.Held.FuelLastLap` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(bool) TeamLINQ.Held.VELastLap` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(bool) TeamLINQ.Held.VEAverage5` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(bool) TeamLINQ.Held.Tyres` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
* New Tire Dirt Properties: dirt on each tire, 0-1 (RaceRoom and Assetto Corsa; 0 in other sims)
  * Added `(double) TeamLINQ.Tyres.DirtFL` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Tyres.DirtFR` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Tyres.DirtRL` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(double) TeamLINQ.Tyres.DirtRR` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }

## v3.6.0.2 (Oct 12, 2026)

* Added `(string) TeamLINQ.Session.TypeNormalised` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }

## v3.6.0.0 (Sep 10, 2026)

* TeamLINQ is out of **BETA**

## v3.5.0.0 (June 23, 2026) **Beta**{: .label .label-red .mx-0 }

* New [LMU Properties](/properties/lmu.html)
  * Added `(int) TeamLINQ.Flag.Yellow1` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Flag.Yellow2` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(int) TeamLINQ.Flag.Yellow3` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }
  * Added `(string) TeamLINQ.Opponents.Speed` **P**{: .label .label-pro .mx-0 }

## v3.4.0.0 (May 28, 2026) **Beta**{: .label .label-red .mx-0 }

* New [iRacing Properties](/properties/iracing.html)
  * Added `(double) TeamLINQ.Vehicle.SoC` **P**{: .label .label-pro .mx-0 } **S**{: .label .label-starter .mx-0 }


## v3.3.0.0 (May 12, 2026) **Beta**{: .label .label-red .mx-0 }

* Support for Mutliple Tiers (Team Starter **S**{: .label .label-starter .mx-0 } & Teamp Pro **P**{: .label .label-pro .mx-0 })
* Added `ld_driverdeltatobest()` in [TeamLINQ_extensions.js](/functions.html)
* New [LMU Properties](/properties/lmu.html) 
  * Added `(double) TeamLINQ.Info.Torque`
  * Added `(double) TeamLINQ.Info.ElectricMotorTemp`
  * Added `(double) TeamLINQ.Info.ElectricWaterTemp`
  * Added `(double) TeamLINQ.Info.ElectricMotorTorque`
* New [RRRE Properties](/properties/rrre.html) 
  * Added `(double) TeamLINQ.Damage.Aero`
  * Added `(double) TeamLINQ.Damage.Engine`
  * Added `(double) TeamLINQ.Damage.Suspension`
  * Added `(double) TeamLINQ.Damage.Transmission`
* New [AMS2 Property](/properties/automobilista.html) 
  * Added `(double) TeamLINQ.Damage.Engine`

## v3.2.0.0 (April 16, 2026) **Beta**{: .label .label-red .mx-0 }

* LMU Added `(int) Vehicle.EngineMapMax`

## v3.1.0.0 (April 9, 2026) **Beta**{: .label .label-red .mx-0 }

* LMU Native property updates
* Updated [**TeamLINQ JS Extensions**](/functions.html)
* Added `(string) Opponents.Ahead`
* Added `(string) Opponents.AheadInClass`
* Added `(string) Opponents.Behind`
* Added `(string) Opponents.BehindInClass`
* Added/Removed `Damage` properties across all sims to make them more consistent.

## v3.0.0.0 (April 1, 2026) **Beta**{: .label .label-red .mx-0 }

* Upadted all Damage properties
* Added `(bool) Session.MultipleClass`

## v2.4.0.7 (March 27, 2026) **Beta**{: .label .label-red .mx-0 }

* Added AMS2 Boost

## v2.4.0.6 (March 17, 2026) **Beta**{: .label .label-red .mx-0 }

* Added Acceleration Data
* LMU Session Wetness

## v2.4.0.5 (March 13, 2026) **Beta**{: .label .label-red .mx-0 }

* Added new Formula 1 properties
* Added `NeoRed` and `LMU Electronic Bridge` properties

## v2.4.0.4 (March 06, 2026) **Beta**{: .label .label-red .mx-0 }

* Added `PcName` and `IsStreaming` to docs

## v2.4.0.3 (March 02, 2026) **Beta**{: .label .label-red .mx-0 }

* Initial release of [TeamLINQ](https://lsr.gg/teamlinq) docs
