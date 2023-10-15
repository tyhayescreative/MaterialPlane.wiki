This gets Foundry talking to the sensor.  Though still haven't managed to calibrate properly.

# Firmware and Software

- Foundry Version: `11.313`
- Module Version: `3.0.1`
- Sensor Firmware Version: `3.0.3`
- Material Companion Version: `1.0.2pr6`

# Foundry User Accounts

- Gamemaster (GM).  Runs on GM's Laptop.
- DTT. Runs on gaming PC connected to Table TV.  This is the account that should be connected to MP.


# Successful connection from Material Sensor to Foundry on the Forge via MC:

- Material Companion running AS ADMIN on PC connected to DTT
- DTT account logged into the game on the forge


# MC Settings on GM Account:

Active User: DTT
Connect to Sensor: False
Use MC: True
Material Companion IP Address: localhost:3001

# MC settings on DTT account: 

Active User: DTT
Connect to Sensor: True
Use MC: True
Material Companion IP Address: localhost:3001
- this one seems to be important - mixed content warning if try to connect via the ip address (including both attempts at local area address and public address)