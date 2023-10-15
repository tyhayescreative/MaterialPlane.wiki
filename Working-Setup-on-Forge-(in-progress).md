This gets Foundry talking to the sensor.  Though still haven't managed to calibrate (but only had a brief attempt before deciding it was another day problem).

## Firmware and Software

- Foundry Version: `11.313`
- Module Version: `3.0.1`
- Sensor Firmware Version: `3.0.3`
- Material Companion Version: `1.0.2pr6`

## Foundry User Accounts

- Gamemaster (GM).  Runs on GM's Laptop.
- DTT. Runs on Gaming PC connected to Table TV.  This is the account that should be connected to MP.


## Devices in use:

- Gaming PC connected to TV
- Material Companion running AS ADMIN on Gaming PC
- DTT account logged into the game on the forge on Gaming PC


## MC Settings on GM Account:
(actually client settings, so settings actually on on GM Laptop, rather than connected to the account)

- Active User: DTT
- Connect to Sensor: False
- Use MC: True
- Material Companion IP Address: localhost:3001

## MC settings on DTT account: 
(actually client settings, so settings actually on on Gaming pc, rather than connected to the account)

- Active User: DTT
- Connect to Sensor: True
- Use MC: True
- Material Companion IP Address: localhost:3001
-- this one seems to be important - mixed content warning if try to connect via the ip address (including both attempts at local area address and public address)