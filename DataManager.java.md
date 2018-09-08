Static class (_id est_ no instance is created) in charge of managing the input and output data.

### Fields
- `int value = 0` : base value for a given flow (in vehicles per day)
- `double repartition1 = 0, repartition2 = 0` : values use to compute the probability according where it goes or where it comes from
- `double repartitionRHMorning = 0` : quantity of the `value` that happens between 7am and 10am
- `double repartitionRHEvening = 0` : quantity of the `value` that happens between 5pm and 8pm
- `double repartitionRH7 = 0` : quantity of `value*repartitionMorning` for 7am
- `double repartitionRH8 = 0` : quantity of `value*repartitionMorning` for 8am
- `double repartitionRH9 = 0` : quantity of `value*repartitionMorning` for 9am
- `double repartitionRH17 = 0` : quantity of `value*repartitionMorning` for 5pm
- `double repartitionRH18 = 0` : quantity of `value*repartitionMorning` for 6pm
- `double repartitionRH19 = 0` : quantity of `value*repartitionMorning` for 7pm

The next fields represents the data given by the CERN. `Fr` means France, `Ge` means Geneva, `SW` represent the road coming from Thoiry, `NW` represents the road coming from St-Genis, `NE` represents the road coming from Ferney (all 3 connected to the round-about in french side of the border), and `Tun` represents the road C5 (Route de l'Europe). `Chosen` means chosen by the user in the options, and `Empiric` means computed during the simulation.

### Methods
- `boolean lastRoadIs(Ride r, String roadName)` : return `true` if the last road of the Ride is `roadName`, false if not
- `void applyData(Simulation simulation)` : applies the data chosen by the user when the simulation starts. It calls `applyDataToRides()` and `applyRidesToRoads()`.
- `void applyFlowFromVariables(Ride r)` : after `applyDataToRides()` is called, this method apply the flow to the given Ride (`applyDataToRides()`