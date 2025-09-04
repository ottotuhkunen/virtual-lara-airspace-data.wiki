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

# Drafts

Anyone can save the created reservation as a `Draft`. Only new reservations can be saved.

To load a draft, click on the `LOAD DRAFT` button at the top of the `Reservation Editor`. It will open up the `Load from Draft Window`, which contains all your personal drafts for the selected Cluster.

<img width="498" height="192" alt="Load from Draft Window" src="https://github.com/user-attachments/assets/bbb3d46b-b89c-4197-b8d2-6b7c12e4624f" />

---

[![next-page](https://img.shields.io/badge/Network%20Events-%E2%96%BA-blue)](https://github.com/ottotuhkunen/virtual-lara-airspace-data/wiki/Network-Events)
