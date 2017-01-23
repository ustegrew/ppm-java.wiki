# PPM-java
## User guide
### Introduction

ppm-java is a BBC Type II Peak Programme Meter indicating the level of a stereo audio signal. The meter has a short rise time (23 dB in 10 ms) and a long return time (24 dB in 2800 ms). Therefore it is more suitable to show the peak level of the incoming audio signal.

The audio level maps to the meter scale as:

| Input level [dB]     | Meter mark |
| -------------------: | ---------- |
| -130dB .. -24dB      | 0 .. 1     |
| - 24dB .. -20dB      | 1 .. 2     |
| - 20dB .. -16dB      | 2 .. 3     |
| - 16dB .. -12dB      | 3 .. 4     |
| - 12dB .. - 8dB      | 4 .. 5     |
| -  8dB .. - 4dB      | 5 .. 6     |
| -  4dB ..   0dB      | 6 .. 7     |
|    0dB ....          | 7          |

### System requirements

ppm-java requires
* Java (Tested with Java 1.8.)
* JackD audio server (Tested with version 1.9.10)

Test setup was a Linux machine (Kubuntu 14); program hasn't been tested on other platforms.

### Running

* `ppm-java` requires a running instance of `jackd`.

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_001.png)


* Play any audio file with a media player that can use jackd. I used mpv:

    `mpv --ao=jack <file>`

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_002.png)


* Start `ppm-java` with the `guiRadial` front end.

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_003.png)


* This will bring up the meter frontend showing the audio level from the media file played.

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_004.png)


* You need to be sure that the media player and the `ppm-java` meter are connected.

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_005.png)

