# PPM-java
## User guide
### Introduction

ppm-java is a BBC Type II Peak Programme Meter indicating the level of a stereo audio signal. The meter has a short rise time (23 dB in 10 ms) and a long return time (24 dB in 2800 ms). Therefore it is more suitable to show the peak level of the incoming audio signal.

The audio level maps to the meter scale as:

| Input level [dB]     | Meter mark |
| -------------------: | ---------- |
| -130dB .. -24dB      | 0 .. 1     |
| - 24dB .. -20dB      | 0 .. 1     |
| - 20dB .. -16dB      | 0 .. 1     |
| - 16dB .. -12dB      | 0 .. 1     |
| - 12dB .. - 8dB      | 0 .. 1     |
| -  8dB .. - 4dB      | 0 .. 1     |
| -  4dB ..   0dB      | 0 .. 1     |
|    0dB ....          | 0 .. 1     |

