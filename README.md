# Ride-hailing simulator

A client-server ride-hailing simulation in Python. Customers request rides and drivers accept them through desktop apps that talk to one multithreaded server over UDP sockets.

Built by Homero Gonzalez and Jonathan Agamez as a college networking project in Fall 2026. The original repository, with the full commit history, is [HomeroGonzalez69/networkingUberProject](https://github.com/HomeroGonzalez69/networkingUberProject).

Claude helped prepare this copy (README and screenshots). The project code is unchanged from the original repository.

![A driver choosing a requested ride, with the route on a map](screenshots/driver-requests.png)

## Who built what

**Jonathan Agamez**
- The customer and driver desktop apps in Tkinter (`customerUI.py`, `driverUI.py`), including the 3x3 zone map
- Shrinking headshot photos so that each one fits in a single UDP message
- Server changes: choosing a specific ride from the list, driver-confirmed pickup and drop-off, saving headshots, and the ride and driver tables

**Homero Gonzalez**
- The original UDP server: one thread per client, message queues, locks, login and JSON storage
- The original command-line clients (`customer.py`, `driver.py`)
- Later bug fixes across the server and clients

## How it works

1. The server listens on UDP port 12000. The first packet from a new address starts a thread for that client, and later packets go to that client's queue.
2. A customer signs in and picks a pickup zone and a drop-off zone. The price is $5 for each unit of distance.
3. A driver sees the requested rides, picks one, then confirms the pickup and the drop-off.
4. Accounts and rides are saved in a JSON file. A lock keeps two drivers from accepting the same ride.

Each desktop app receives messages on a background thread, so the window stays responsive.

| Customer picks zones | Driver on the way |
| --- | --- |
| ![Zone picker](screenshots/customer-zones.png) | ![Driver route](screenshots/driver-route.png) |

## Run it

You need Python 3 with Tkinter. Pillow is optional, and it adds photo previews and automatic shrinking.

```
pip install pillow
```

Copy `uberProject.example.json` to `uberProject.json`, and change the placeholder passwords if you like. Then run each of these in its own terminal, from this folder:

```
python UDPServer.py
python customerUI.py
python driverUI.py
```

Sign in with an account from `uberProject.json`, such as `customer1` in the customer app and `driver1` in the driver app.

## Limitations

This is a class project that runs on one computer. Passwords are stored and sent as plain text, and lost UDP packets are not resent, so don't use real passwords or run it on a public network.
