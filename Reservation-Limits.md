# Reservation Validation

The airspace reservations are validated by the system prior submitting the Reservation. In case the validation fails, the `Validation Error Message` will be displayed at the bottom of the `Reservation Editor`.

<img width="797" height="150" alt="Validation Error" src="https://github.com/user-attachments/assets/67181d11-6855-4875-811a-8da45ac08ab7" />



## Required Fields

All fields except Event and Remarks are mandatory:

* Start time / End time
* Priority
* Number of aircraft
* Airspaces (must include a name and upper limit)
* Booking type
* Agency
* Permeability
* Activity type

## Time Rules

* Reservation must be made at least 30 minutes before the start time (unless overrideLimits is active).
* End time must be at least 30 minutes after start time.
* Start time must be before end time.
* Reservation cannot exceed 8 hours.
* Reservations can only be made up to 7 days in advance.

## Conflict Checks

Reservation cannot overlap with another active reservation in the same area(s).

If an airspace requires being booked together with other areas (mustBeBookedWith):

* The reservation must include all required areas, or
* Those required areas must already be reserved in another reservation at the same time

## Airspace Activation Rules

Reservation times must comply with activation rules of each selected airspace:

* If the selected areas have defined activation rules, the Start- and End Time must comply with the defined time range
* If outside these rules, the reservation is rejected with a list of valid activation periods.

## Local Regulation Limits

* A user cannot hold more than the defined local maximum reservations by one user
* The total number of active reservations in the Cluster cannot exceed the local limit
* A single reservation cannot include more than the maximum allowed areas
* The reserved altitude block must remain within the defined lower and upper flight levels for each airspace (if enabled locally)

---

[![next-page](https://img.shields.io/badge/Create%20and%20Edit%20Event-%E2%96%BA-blue)](https://github.com/ottotuhkunen/virtual-lara-airspace-data/wiki/Create-and-Edit-Event)