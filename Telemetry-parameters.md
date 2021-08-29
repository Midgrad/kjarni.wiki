1. Abbreviations
 - Devices:
   - SNS - satellite navigation system
   - INS - inertial (or internal) navigation system
   - AHRS - Attitude heading reference system

2. Vehicle parameters

|   **Parameter**    | **Unit** |  Type   | **Range** | **Description** |
| ------------------ | -------- | ------- | --------- | --------------- |
| callsign           |          |  string |           | translatable vehicle id |
| type               |          |  string |           | vehicle type id string |
| state              |          |  string |           | current state string |
| mode               |          |  string |           | current mode string |
| modes              |          |[string] |           | list of available modes |
| pitch              | degrees  |  float  |-180 - 180 | pitch angle obtained by INS or AHRS |
| roll               | degrees  |  float  |-180 - 180 | roll angle obtained by INS or AHRS | 
| yaw                | degrees  |  float  |-180 - 180 | yaw angle obtained by INS or AHRS | 
| heading            | degrees  |  float  |  0 - 360  | true heading angle obtained by compas or INS | 
| course             | degrees  |  float  |  0 - 360  | course angle over ground obtained by SNS or INS |
| latitude           | degrees  |  double | -90 - 90  | WGS-84 latitude obtained by SNS or INS |
| longitude          | degrees  |  double | -90 - 90  | WGS-84 longitude obtained by SNS or INS |
| gs                 |   m/s    |  float  |           | ground speed obtained by SNS or INS |
| ias                |   m/s    |  float  |           | indicated air speed obtained by pitot |
| tas                |   m/s    |  float  |           | true air speed obtained by pitot |
| climb              |   m/s    |  float  |           | vertical speed obtained by barometer |
| altitudeAmsl       |    m     |  float  |           | altitude over main sea level obtained by SNS |
| altitudeRelative   |    m     |  float  |           | height over home point obtained by barometer |
| altitudeTerrain    |    m     |  float  |           | true altitude above terrain obtained by radalt or lidar |
| wp                 |          |  int    |           | current waypoint index |
| wpDistance         |    m     |  float  |           | distance to the current waypoint |
| homeDistance       |    m     |  float  |           | distance to the home point |
