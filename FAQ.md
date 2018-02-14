### What phone number will the patient see as the source of the SMS reminders?
The patient will see a regular 10-digit phone number with an area code from the same area as the practice's landline phone. In areas with multiple area codes that overlap, the area code of the SMS reminder will be one within that group of codes.
### Is it one of those special short numbers?
No.
### Can the doctor choose the source phone numbers?
No. The assignment of numbers is an automated process that doesn't take requests. Each of the practice's office locations is assigned 2 source phone numbers.
### Will it be the same number as the patient-initiated SMS service powered by Rhinogram?
No. Rhinogram is most often paired with the landline phone number for the practice. In cases where that can't be done, the Rhinogram number will likely be different than the Reminders SMS number. This may change in the future.
### If a patient calls the phone number of the SMS reminder source, what happens.
The call is forwarded to the number the practice has specified during setup. Typically, this will be the landline phone number of the practice. Separate forwarding phone numbers can be assigned to each of a practice's office locations.
### For email reminders, what email address will the patient see as the appointment reminder source email address?
During set up, the practice indicates the practice name they wish to use. This name is then used to create the source email address for email appointment reminders, e.g. major_domo_orthodontics@myappointment.guru. All source email addresses will be in the domain myappointment.guru.
### Can multiple people (dad, mom, grandma, patient) receive the SMS reminders? Can multiple people receive email reminders?
Not at this time. Currently, a single recipient is sent an sms for each patient appointment. If a patient has multiple appointments on a single day, the first appointment of the day triggers a reminder, and the following appointments that day do not trigger reminders.
### Is there a way to tell if an email was opened?
Not at this time. If patients respond to the email, however, their response appears in the Appointment Reminders Messages window within topsOrtho.
### If a patient/parent has "read receipt" activated on their iPhone, can the practice staff tell that the SMS reminder was read?
Not at this time.
### If a patient/parent has read receipt activated on their iPhone, can the office tell that the SMS reminder was read?
Not at this time.
### What does "go live" mean?
Once a practice has signed up for topsOrtho Appointment Reminders, the info provided by the practice is used to set up and configure that practice's reminders. A short training session follows to help the practice set the wording and timing of the messages. At the training session, an agreed upon activation date is set. "Going Live" is a shorthand way to say that the reminder system has been activated and that reminders will be delivered the following day.
### How long after the doctor submits the service request and practice info document until they’re reminders go live?
The short training session is required before the reminders are activated. Training availability determines when a practice "Goes Live".
### Is there a way for doctors to email their entire patient list?
This is not part of the basic topsOrtho Appointment Reminders feature set at this time but may be added in future versions.
### Do Emojis work in the text reminders?
Yes, patients can respond with a thumbs up and the office can see this in the Messages page.
### How many times a day is the reminder system pulling the data from the topsOrtho appointment book?
The reminders system is refreshed every morning around 4 AM with data from the last rollover at 12:30 AM.
### Can the practice staff send an individual text message to a patient?
No. The system is designed only for appointment reminders and replies to patient responses to those reminders.
### In what countries/regions are topsOrtho Appointment Reminders available?
Email appointment reminders are available worldwide for all practices running topsOrtho 8.0 or higher.
### SMS reminders are currently available in the United States and Canada. Each country has specific SMS requirements, so we are rolling those out sequentially. SMS for Australia and New Zealand are next followed by Ireland. Additional countries will be announced as they become available.
### Must the SMS and email wording match in the SettingsAppointment Reminders window?
Email messages use HTML and format nicely. You can also add an image to the email reminder. There are place holders to use by typing the "@" sign for both SMS and email reminders. Each message can have its own, independent wording.
### What is the "Always Send" checkbox for?
For a given event—Initial Appointment, for example—the messages in the timeline are sent in sequence until the patient responds. All messages in the timeline after a response is received are not sent unless the Always Send checkbox is checked. The message with Always Send checked will be sent even if the rest of the sequence has been stopped by a patient response.
### Where can the practice staff see the appointment reminder replies? 
When patients respond to an appointment reminder, the response appears in an inbox under Comm -> Appointment Reminders → Messages. There are no badges or notifications. Open the inbox to see the responses.
The practice staff can respond to those messages in the Messages inbox.
### What phone number from the patient's chart receives the SMS reminders?
Phone numbers are scanned in the following order. The account holder numbers are examined starting top left in the Patient Info window for Account 1. The order is top left, top right, bottom left. The first of these with a label of "SMS" is used. If none of the 3 have the label of "SMS", then the first that has either a "Mobile" or "Cell" label is used. If the account does not have any phone numbers with those labels, the patient phone numbers are examined left to right in order. Again, the first to have an "SMS" label will be used. "Mobile" or "Cell" are used if neither patient phone number has the "SMS" label.
If no phone numbers are labeled "SMS", "Mobile", or "Cell", no reminder will be sent.
### What email address from the patient's chart receives the email reminders?
The Account Holder’s email address is used.
If the Account Holder doesn't have an email address, the Patient's email address is used.
In the case of divorced parents, which gets the appointment reminder?
If Account Holder 1 includes phone number labeled as "SMS", and the second Account Holder also has a phone number labeled "SMS", The first account will get the appointment reminder. Currently, only one SMS appointment reminder is sent.
### For married patients, who gets the appointment reminder?
In the case of a married, adult couple where one spouse is the Account Holder for both, the account holder will receive all appointment reminders for all patients associated with this account, including the spouse.
Best Practice for this situation is to not enter any numbers labeled SMS, Cell, or Mobile under the account holder. Instead, enter and label an "SMS" number for both adults in the patient info section of the Patient Info window.
### When are reminders sent?
Appointment reminders are first sent each day at 10 AM. All reminders that have an appointment time of 10 AM or earlier go at 10 AM on the appropriate day. Reminders for appointments on future days with an appointment time between 10 AM and 8 PM are sent at the same hour as the appointment. Reminders sent the same day as the appointment are sent one hour before the appointment time but never before 7 AM, e.g. if a patient has an appointment at 8:00 AM, and the "Next Appointment" text reminder is set to go out 2 hours prior to the appointment, this patient will get a reminder at 7:00 AM. All times are local to the practice.
### Is a First Appointment message mandatory?
The "First Appointment" event is not mandatory. The practice can begin sending reminders with any event using "Next Appointment" messages.
Alternatively, the practice can choose to send only "Missed Appointment" reminders.
### How many SMS reminders and email reminders are permitted for each event type?
Each Event can contain an unlimited number of email messages and one (1) SMS reminder. However, one (1) additional SMS message—a total of 2 SMS messages—can be set for the “Next Appointment” Event as this is the most common type of appointment reminder.
### Are reminders sent for appointments made the same day?
Appointments made on same day will not get an appointment reminder as rollover has not yet occurred.
### When are reminders sent for Missed Appointments?
For appointments that are “Missed”, reminders will not be sent until 10:00 AM the next day even if the time line is set to an hour after the appointment time. The best practice is to set the "Missed Appointment" reminders to at least one (1) day.
### What versions of macOS are compatible with topsOrtho Appointment Reminders?
Appointment Reminder Settings within topsOrtho can only be created or edited using macOS version 10.11 or higher. Appointment Reminder Messages can be viewed on macOS versions 10.10 and 10.9, but Appointment Reminder Settings cannot be created or edited on these macOS versions.
### What happens if a patient has multiple appointments on a single day?
If a patient has multiple appointments at different times on a single day, only the first appointment reminder for the day will be sent.
### When are Recall Reminders sent?
Recall reminders are sent prior to the recall target date listed in topsOrtho depending on the settings, e.g. 15 days prior to the Recall Target date listed in topsOrtho.
### Why can I not see all the available placeholder variables in the message setup window?
There are too many variables to display all of them on the dropdown when only `@` is selected. The list of options only shows 5 results to make sure everything fits nicely on the page. When you type just an '@' the system doesn't know which results to show so it just shows a random selection of variable. The more letters you type provide the system with more information and the system displays results closer to what you are looking for. If you start typing the variable you're looking for, it will be displayed. i.e. For the appointment time variable, type "@app" and you'll see the appointment time variable displayed.
### How do I add Hyperlinks to an email appointment reminder?
Type the title of the hyperlink (i.e. topsOrtho) and highlight the title text.
Right-click on the title text and chose the hyperlink icon.

Can an image be inserted into a text/SMS reminder?
No, you cannot send images via text because it is not part of the Unicode library that is used for text messages.
### Can you tell an sms from an email in the message dashboard?
Yes, an SMS messages icon is a chat bubble and an email message is an envelope.
### Will the messages get saved into the patient’s charts?
Not at this time.
### Can our office send blast emails or texts to patients to notify them of office closure? (i.e Increment weather, etc.)
Not at this time. We are actively working on this feature and will let you know when it is available.