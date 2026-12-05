I separated the code into Room, Booking, Staff, and TeachingSession classes so that code is ran on each object and is object oriented and therefore human readable and simple to debug.

For example, the Room class will only store data about the rooms and be used to save the rooms into a rooms file.

Then, the Staff class will save information about the staff in a staff file.

Then, the teaching session will be used alongside these. each teaching session will have a staff member, and each teaching session will need a room and these will all be stored in a Booking class object, then stored in a bookings file.