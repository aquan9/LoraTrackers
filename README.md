# LoraTrackers

A class project that builds GPS trackers out of LoRa nodes. Each **sender** node reads its GPS position and broadcasts it over LoRa (915 MHz). A **receiver** node listens for those packets, records the latest position per node, and serves them over Wi-Fi to a laptop.

## How it works

```
GPS (gpsd) -> controller.py (sender) -> dragino_lora_app sender  ))) LoRa 915 MHz (((
                                                                                   |
laptop: client.py <- TCP :9999 <- server.py <- locations.txt <- controller.py (reciever) <- dragino_lora_app rec
```

| File | Purpose |
|------|---------|
| `main.c` | C program driving a Dragino LoRa radio (SX1272/SX1276) over SPI via WiringPi. `sender` mode transmits a message 3 times (5 s apart); `rec` mode waits for one packet, prints it, and exits. |
| `Makefile` | Builds `dragino_lora_app` from `main.c`. |
| `gps_python.py` | `getGPS()` blocks until `gpsd` reports a valid fix and returns `latitude:<lat> longitude:<lon> time:<time>`. |
| `controller.py` | Loops forever in sender or receiver mode, calling `dragino_lora_app` via `sudo`. |
| `server.py` | TCP server on port 9999 that returns the contents of `locations.txt` to each client. |
| `client.py` | Connects to the server and prints the response. |
| `locations.txt` | Example of the location file produced by the receiver. |

## Requirements

- Raspberry Pi (or similar) with a Dragino LoRa HAT/shield (SX1272 or SX1276) on SPI channel 0
- [WiringPi](http://wiringpi.com/) and `g++`
- `gpsd` with its Python bindings and a GPS receiver (sender nodes only)
- **Python 2** (the scripts use `print` statements and `gpsd.next()`)
- `sudo` access (needed for SPI/GPIO)

## Build

```sh
make            # produces ./dragino_lora_app
make clean
```

Radio settings are hard-coded near the top of `main.c`: pins (`ssPin = 6`, `dio0 = 7`, `RST = 0`, WiringPi numbering), spreading factor (`SF12`) and frequency (915 MHz). Adjust them for your hardware and region; all nodes must use the same values.

## Usage

### Run the radio program directly

```sh
sudo ./dragino_lora_app sender "hello"   # send a message 3 times
sudo ./dragino_lora_app rec              # wait for one packet, then exit
```

### Run with the controller

```sh
python controller.py <ID> <Mode>
```

- `<ID>`: a name/number identifying this node (no spaces).
- `<Mode>`: `sender` or `reciever` (spelled as in the code).

**Sender:** repeatedly gets a GPS fix and transmits `<ID>: latitude:<lat> longitude:<lon> time:<time>`.

**Receiver:** repeatedly runs `dragino_lora_app rec`, parses received packets, and writes node positions to `locations.txt`.

### View positions on a laptop

On the receiver:

```sh
python server.py
```

On the laptop, edit the IP address in `client.py` (default `192.168.1.10`) to the receiver's address, then:

```sh
python client.py
```

## Packet format

```
<ID>: latitude:<lat> longitude:<lon> time:<ISO-8601 time>
```

The receiver splits packets on spaces, so the fields must not contain spaces.

## Known limitations

- Python 2 only.
- The receiver's per-node dictionary is reset on each loop and `locations.txt` is overwritten, so it effectively holds only the most recent packet. The checked-in `locations.txt` is just a sample.
- Receive mode handles one packet per invocation, so packets arriving between runs can be missed.
- `server.py` serves one client at a time; `client.py` has a hard-coded address.

## Credits

Radio code is based on Dragino's example (Copyright (c) 2018 Dragino, http://www.dragino.com). 
