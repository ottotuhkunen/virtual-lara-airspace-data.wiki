The Reservation Editor is a form which allows users to view, create, edit reservations as well as perform actions such as approving and cancelling reservations.

<img width="797" height="101" alt="Reservation Editor" src="https://github.com/user-attachments/assets/ec9e5b7b-8d4f-4549-bb56-9e3c6e3412d6" />

# Opening the Reservation Editor

To open a Reservation Editor, click on the `ADD RESERVATION` button in the `Top Menu`, or by selecting a reservation from the `Actions List`.

When opening an event from the `Actions List`, the editability and possible actions depends on the `User Role` and the `Activation Time`. 


# Reservation Editor Sections

The reservation editor is made up of collapsible sections that can be independently collapsed. To collapse a section, click the header. When a section is collapsed, a summary of the data within the section is displayed in the header.

## Basic Section

The basic section of the reservation editor contains fields for displaying and setting the `Creator`, `Point of Contact`, and `Callsigns`.

The `Event` selection is normally set to _None_. Larger pre-planned events can be linked to the reservation via this dropdown menu.

<img width="797" height="385" alt="Basic Section" src="https://github.com/user-attachments/assets/e6a376f2-671d-442c-924d-15adf343c583" />

### Callsign editor

The callsign editor is a special form field with aids to help create and remove callsigns. To add a callsign, type the callsign and either click somewhere outside of the callsign field, if finished editing, or type a comma (,) to add a callsign and continue editing.

To remove a callsign, click on the `x` next to the callsign.

## Activity Section

The activity section allows for the configuration of booking type, responsible agency, permeability/segregation, activity type, priority, and number of aircraft. All form fields work as with forms outside of V-LARA. To quickly set the priority or number of aircraft, the value can
also be typed into the field.

<img width="797" height="237" alt="Activity Section" src="https://github.com/user-attachments/assets/f8498e06-9b89-4e8c-90ac-97cfedd6e092" />

> The Priority field has currently no impact on the Reservation. The default value is 99.

## Time Section

The time section of the form allows for the configuration of the `Start Time` and `End Time` of a reservation as well as a before and after time buffer.

> The reservation buffer selection has not yet been implemented

To edit these fields, click the button next to the field and use the calendar or time pickers to choose the time. It is also possible to type the desired values directly into the text boxes.

<img width="797" height="282" alt="Time Section" src="https://github.com/user-attachments/assets/22a7e7dc-710d-451a-8d17-afad707be003" />

### Overriding Limits

If the logged in user has the `AMC Role`, the time section will additionally contain a check box which can be used to configure the booking outside of the defined limits.

The check box can be selected/deselected by clicking on the square to the left of the Override Limits label. When selected, this functionality allows the booking to be made outside of the airspace activity times defined in the LARA airspace data.

The Override functionality also allows the reservation to be made less than 30 minutes in advance.

## Airspace Section

The airspace section allows for the configuration of the areas in a reservation. To configure an area, select the name from the dropdown and configure the `Upper FL` and `Lower FL` values. The `Name` and FL fields can also be typed directly.

<img width="797" height="311" alt="Airspace Section" src="https://github.com/user-attachments/assets/e01091a5-4ba9-45f3-b36f-4d834d9a34ce" />

To add another area, click the plus (+) button and configure the new fields. To remove an added row, click the red button on the right.

### Flight Level Logic

* 0 → Surface (SFC)
* 999 → Unlimited (UNL)

## Remarks Section

The remarks section contains the remarks for a reservation. To add a remark, type into the `Add Remark` field.

<img width="797" height="160" alt="Remarks Section" src="https://github.com/user-attachments/assets/1e7e6d37-cb6d-4597-92fa-388952db98e9" />

> Remarks may be used for any purpose such as own reminders and notes to AMC.

## Action Buttons

<img width="797" height="96" alt="Action Buttons" src="https://github.com/user-attachments/assets/98d95eea-de1b-4bb7-8b7b-f509e61bc2ce" />

> The Reservation Activation logic is described in [Handling Reservations](https://github.com/ottotuhkunen/virtual-lara-airspace-data/wiki/).

### Edit Reservation

If, based on the status of the reservation and the approval chain, the logged in user can edit the reservation, an `EDIT RESERVATION` button will show in the bottom left of the editor. Once the changes have been made, click on the button to submit.

### Cancel Reservation

By clicking on the `CANCEL RESERVATION` button, a text box will appear to give the cancellation reason and a button to submit the cancellation.

> The cancellation reason must be at least 3 characters.


# Validation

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

# Drafts

...

