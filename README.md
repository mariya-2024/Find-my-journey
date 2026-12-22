# Find-my-journey
This is an app to make return journey of people profitable


# Return Journey

A website that connects drivers on their return trip with passengers travelling along the same route. This is a prototype for demonstration.

## Problem
Taxis, autos and goods vehicles often drive back empty after a drop. The driver earns nothing on that leg, while others on the same road need transport.

## Features

**Passenger**
- Choose pickup and drop points
- See drivers whose route passes the pickup before the drop, with their amount and free seats
- Offer an amount and send a booking request
- Optionally attach current location
- Check booking status. Driver details and last shared location appear only once the booking is confirmed

**Driver**
- Upload a return journey: start, destination, date and time, amount per seat, free seats
- See the towns along the route on a map
- Accept or decline booking requests
- Share current location with confirmed passengers
- Remove journeys and edit the driver profile (name, phone, vehicle type, vehicle number)

## How it works
1. The driver uploads a return journey.
2. The passenger searches by pickup and drop, then sends a request.
3. The driver accepts or declines.
4. On acceptance, the booking is confirmed and one seat is reserved.
5. The driver shares their location, which the passenger opens in Google Maps.

## Running it
- **Locally:** open `index.html` in Chrome with an internet connection.
- **Online:** put `index.html` in a folder and drag the folder onto https://app.netlify.com/drop. Location sharing needs HTTPS or a browser that allows it for local files.

## Technology
| Part | Used |
|---|---|
| Interface | HTML, CSS, JavaScript (single file) |
| Map library | Leaflet 1.9.4 (built into the file) |
| Map tiles | Esri World Street Map |
| Road path | OSRM public demo server (straight lines if unavailable) |
| Storage | Browser localStorage |
| Location | Browser Geolocation API |

## Route coverage
Palakkad, Vadakkencherry, Thrissur, Ollur, Puthukad, Kodakara, Chalakudy, Koratty, Angamaly, Aluva and Kochi. To add towns, edit the `P` list in `index.html`. Keep it in route order, because matching depends on it.

## Testing
An automated browser test covered journey upload, booking request, acceptance and location sharing. The street map background and road path still need checking on a device with normal internet access.

## Limitations
- Data stays in one browser, so two phones cannot book with each other.
- No login, identity check (KYC) or payments.
- Location is a one-time snapshot, not live tracking.
- One seat per booking. Goods booking is not handled separately.
- The listed starting journey is sample data.

## Future work
- Online database and user accounts, so bookings work across devices
- Driver verification
- Live location tracking and notifications
- Online payment and ratings
- Cargo booking and more routes
- Malayalam language option
