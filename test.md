This is a readme file on the tests that I have performed.


Index.html
1)Page loads without errors.
2)Store data loads correctly from store.json.
3)elements like banners, store name, operating hours are correctly displayed.
4)Navigation links to booking and product pages work.


Booking.html
1) Booking slots are generated correctly based on the store information (starttime, endtime, duration).
2) Time slots show accurate intervals (configured duration).
3) Restriction of past dates if needed.
4) Booking submission disables/enables buttons appropriately.
5) Validation of required inputs is done appropriately (date, time).
6) Correct calendar slots are chosen in the teyzee calendar.
7) Error handling is there when no slots or invalid inputs are there.
8) Booking confirmation screen or message appears correctly.
9) It is correctly redirecting me to whatsapp after slot confirmation in calendar .


Booking integration 
1) Correct authentication for third-party calendar integrations.
2) Event creation correctly adds the information to calendar
3) Proper handling of API responses, including errors.
4) Token refresh or authorization flow works.
5) Functionality to add, update, cancel bookings/events.(addEventtoCalendar() function is there).


Product.html
1)Add to cart or booking link buttons work.
2)info from store.json is displayed correctly
3) parsing of numbers for whatsapp order is done appropriately
4) All the button links are working.


