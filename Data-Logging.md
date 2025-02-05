Data is written to the onboard SD card every control cycle


## Log Format

| Value                   | Data type       |
|-------------------------|-----------------|
| Milliseconds since boot | Unsigned int32  |
| Mode ID                 | Unsigned int8   |
| Pulse width             | Float           |
| Acceleration X          | Float           |
| Acceleration Y          | Float           |
| Acceleration Z          | Float           |
| Gyro X                  | Float           |
| Gyro Y                  | Float           |
| Gyro Z                  | Float           |
| _Event(s)_              | _Unsigned int8_ |