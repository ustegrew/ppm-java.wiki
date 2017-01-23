# PPM-java
## User guide
### Introduction

ppm-java is a BBC Type II Peak Programme Meter indicating the level of a stereo audio signal. The meter has a short rise time (23 dB in 10 ms) and a long return time (24 dB in 2800 ms). Therefore it is more suitable to show the peak level of the incoming audio signal.

The audio level maps to the meter scale as:

| Input level [dB] | Meter mark |
| ---------------: | ---------- |
| -130 .. -24      | 0 .. 1     |
| - 24 .. -20      | 1 .. 2     |
| - 20 .. -16      | 2 .. 3     |
| - 16 .. -12      | 3 .. 4     |
| - 12 .. - 8      | 4 .. 5     |
| -  8 .. - 4      | 5 .. 6     |
| -  4 ..   0      | 6 .. 7     |
|    0 ....        | 7          |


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


### Front ends

`ppm-java` offers four different front ends (Commandline option `-u`). Two are using a graphical user interface, the others work inside the console from which you started `ppm-java`.

Most frontends feature peak indication on each channel. On a graphical frontend there's an LED, and on a commandline frontend the resp. indicator element changes color. The exception is the text streaming frontend; that one does no peak indication as it's up to the recipient to implement that.

| Level [dB]      | Graphical UI  | Commandline UI |
| --------------: | ------------- | -------------- |
| -130 .. -4      | No indication | No indication  |
|    -4 .. 0      | LED yellow    | Element orange |
|  0 ...          | LED red       | Element red    |


* A PPM front end with a look resembling a physical PPM.

    Note: Due to javax.swing internals  on the test setup the meter needles didn't 
    update smoothly. See section “Graphics issues” below for details.

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_010.png)


* A horizontal LED bar graph display.

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_011.png)


* A horizontal bar graph (on the console).

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_012.png)


* Text stream. Useful to stream the data over a network (e.g. via a web socket). The data is 
  streamed in JSON format. See section “Data streaming” for details.

    ![](https://github.com/ustegrew/ppm-java/blob/master/doc/ppm_java/user/img/sshot_013.png)


### Commandline options

Usage:

```
java -jar /path/to/ppm.jar
      [-h | --help]
      [-d | --debug]
      [-x | --dPPMProc]
      -l <path> | --logFile=<path>
      -u <ui_type> | --uiType=<ui_type>
      -w <n> | --consoleWidth=<n>
      [-x]
```

* `-u <ui_type>` or `--uiType=<ui_type>`

    (required). The frontend to use; Can have the following values:

    <dl>
        <dt><code>guiRadial</code></dt>
        <dd>
            Classic PPM look. Unfortunately, there are problems with the graphics. See section 'Issues'.
        </dd>
        <dt><code>guiLinear</code></dt>
        <dd>
            Horizontal, linear bargraph.
        </dd>
        <dt><code>consoleLinear</code></dt>
        <dd>
            Horizontal linear bargraph on the console.
        </dd>
        <dt><code>consoleText</code></dt>
        <dd>
            Network data streaming. Will omit PPM ballistics if the option x is not used.
        </dd>
    </dl>


* `-w <n>` or `--consoleWidth=<n>`

    (required, if `uiType` is `consoleLinear`). The width of the console 
    based linear bargraph in characters (columns).


* `-l <path>` or `--logFile=<path>`

    (required) The path to the log file.


* `-h` or `--help`

    (optional) Prints the usage information onto the console and quits.


* `-d` or `--debug`

    (optional) Shows the debug window. The program prints live runtime 
    statistics onto the window. It's recommended to use this option 
    when you use the PPM GUI frontend (See section “Issues”)
    


* `-x` or `--dPPMProc`

    (optional) Use the (deprecated) monolithic PPM processor. This 
    module does the entire PPM processing - from raw data to frontend 
    (meter) value stream, incl. PPM ballistics.


### Data streaming

With the frontend set to consoleText the PPM streams all the peak values to stdout. In this mode the PPM does not implement any PPM integration, i.e. it just sends each peak value directly. This mode is useful if you want to employ the PPM program as capturing backend and send the data over a network connection. The usage scenario envisaged is a web application where the PPM runs on the server side and is invoked by the web server which then pipes the PPM data via a web socket to the client. The client has to implement the graphics and PPM ballistics itself. The streamed records are in JSON format and have the following format:

* Info record

    ```json
    {
        'type': 'info'
        'value':'<info_value>'
    }
    ```

    Sends a piece of information to the client, so the client can adjust. Provides the following fields:

    <dl>
        <dt><code>type</code></dt>
        <dd>
            The type of record (i.e. info record).
        </dd>
        <dt><code>value</code></dt>
        <dd>
            The associated value. Possible values:<br/>
            <dl>
                <dt><code>event_meter_start</code></dt>
                <dd>
                    Notification - we are about to stream data.
                </dd>
                <dt><code>event_meter_stop</code></dt>
                <dd>
                    Notification - we are about to stop streaming.
                </dd>
            </dl>
        </dd>
    </dl>


* Sample record

    ```json
    {
        'type': 'sample'
        'value':'<float_value>'
        'port': '<int_value>'
    }
    ```

    A peak sample. This is the actual data for the GUI meter. 
    We only send peak values, no interpolated values (i.e. data 
    contains no PPM ballistics); the client has to implement 
    all the presentation specific behaviour. Provides the 
    following fields:

    <dl>
        <dt><code>type</code></dt>
        <dd>
            The type of record (i.e. sample record)
        </dd>
        <dt><code>value</code></dt>
        <dd>
            The peak value (float)
        </dd>
        <dt><code>port</code></dt>
        <dd>
            The port (left channel or right channel) for which the data 
	    is destined. 0 (zero) means left channel, 1 means right channel.
        </dd>
    </dl>


* Null record

    ```json
    {
        'type':'null'
    }
    ```

    Sent if an internal, transient error occured on the backend side. 
    Just here for completeness. In most cases, clients can ignore this.


### Issues

* There's a problem when displaying the PPM frontend (`-u guiRadial`) 
    in that the meter updates are rather jerky. As a workaround 
    additionally specify the `-d` commandline option which brings 
    up the debug window. Each time it's being updated it seems 
    to force a meter redrawing as well, with the result that the 
    meter updates smoothly. This issue is probably due to the way 
    the underlying `javax.swing` framework operates.

* The meter is likely to miss true peaks (i.e. peaks in the waveform) 
    as it only catches sample peaks which may fall between waveform 
    peaks. This results in an under-read of approx. 3dB.

* There is an imbalance in processed frame size. Approx. every second 
    cycle there are many samples, and the next cycle uses those samples 
    that have been missed in the previous one. During that cycle the 
    meter still gets the peak, albeit from a smaller sample base. 
    Visually, the meter doesn't show any anomaly; it does not seem 
    to be an issue.


### License

A program to display audio levels using PPM ballistics.
Copyright (C) 2017 Peter Hoppe
This program is free software: you can redistribute it and/or 
modify it under the terms of the GNU General Public License 
as published by the Free Software Foundation, either version 3 
of the License, or (at your option) any later version.
This program is distributed in the hope that it will be useful, 
but WITHOUT ANY WARRANTY; without even the implied warranty of 
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the 
GNU General Public License for more details.
You should have received a copy of the GNU General Public 
License along with this program.  If not, see 
<http://www.gnu.org/licenses/>.