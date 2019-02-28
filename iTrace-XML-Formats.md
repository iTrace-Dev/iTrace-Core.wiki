## iTrace Core XML Format ##
```xml
<itrace_core session_id="" session_date_time="[timestamp_milli]" study_name="" researcher="" participant_id="">
    <environment screen_width="" screen_height="" tracker_type="" tracker_serial_number="" screen_recording_start="[timestamp_milli]"/>
    <calibration timestamp="[timestamp_milli]">
        <calibration_point x="" y="">
            <sample left_x="" left_y="" left_validity="" right_x="" right_y="" right_validity="" />
            ...
        </calibration_point>
        ...
    </calibration>
    <gazes>
        <response event_id="" core_time="" tracker_time="" x="" y="" left_x="" left_y="" left_pupil_diameter="" left_validation="" right_x="" right_y="" right_pupil_diameter="" right_validation="" user_left_x="" user_left_y="" user_left_z="" user_right_x="" user_right_y="" user_right_z="" />
        ...
    </gazes>
</itrace_core>
```

**NOTE: All screen based X and Y coordinates for gazes and calibrations are multiplied by the screen width and height respectively. Only real world user coordinates for X, Y, and Z are not modified**

**`itrace_core` tag attributes:**
* `session_id` unique identifier for a recording session
* `session_date_time` start of session recorded as a UTC Unix style timestamp in milliseconds
* `study_name` name of the study associated with the recorded data (user provided)
* `researcher` name of the researcher administering the study (user provided)
* `participant_id` anonymous id associated with the participant (user provided)

**`environment` tag attributes:**
* `screen_width` width of display in pixels used for the study
* `screen_height` height of display in pixels used for the study
* `tracker_type` tracker used to record gaze data
    * _Open Gaze 2.0:_ `VALUE` attribute on the `ACK` response tag from a `<GET ID="PRODUCT_ID" />` request
    * _TOBII PRO:_ `Tobii.Research.IEyeTracker.DeviceName`
* `tracker_serial_number` tracker serial number (unique ID)
    * _Open Gaze 2.0:_ `VALUE` attribute on the `ACK` response tag from a `<GET ID="SERIAL_ID" />` request
    * _TOBII PRO:_ `Tobii.Research.IEyeTracker.SerialNumber`
* `screen_recording_start` if screen recording is enabled this represents the start time of the video as a UTC Unix style timestamp in milliseconds (otherwise 0)

**`calibration` tag attributes:**
* `timestamp` time when calibration was taken as a UTC Unix style timestamp in milliseconds

**`calibration_point` tag attributes:**
* `x` => x position of point used for calibration
  * **API USED:**
    * _Open Gaze 2.0:_ `CALX#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _TOBII PRO:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].PositionOnDisplayArea.X` (# is 0 for the first calibration point and increases until total number of calibration points - 1 is reached)
* `y` y position of point used for calibration
  * **API USED:**
    * _Open Gaze 2.0:_ `CALY#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _Tobii Pro:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].PositionOnDisplayArea.Y` (# is 0 for the first calibration point and increases until total number of calibration points - 1 is reached)

**`sample` tag attributes:**
* `left_x` x coordinate for left eye calibration sample
  * **API USED:**
    * _Open Gaze 2.0:_ `LX#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _Tobii Pro:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].CalibrationSamples[#2].LeftEye.PositionOnDisplayArea.X` (# and #2 represent indices into the points and samples taken at each point respectively)
* `left_y` y coordinate for left eye calibration sample
  * **API USED:**
    * _Open Gaze 2.0:_ `LY#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _Tobii Pro:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].CalibrationSamples[#2].LeftEye.PositionOnDisplayArea.Y` (# and #2 represent indices into the points and samples taken at each point respectively)
* `left_validity` left eye validity for calibration sample 
  * **API USED:**
    *_ Open Gaze API 2.0:_ `LV#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _Tobii Pro:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].CalibrationSamples[#2].LeftEye.Validity` (# and #2 represent indices into the points and samples taken at each point respectively)
* `right_x` x coordinate for right eye calibration sample
  * **API USED:**
    * _Open Gaze 2.0:_ `RX#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _Tobii Pro:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].CalibrationSamples[#2].RightEye.PositionOnDisplayArea.X` (# and #2 represent indices into the points and samples taken at each point respectively)
* `right_y` y coordinate for right eye calibration sample
  * **API USED:**
    * _Open Gaze 2.0:_ `RY#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _Tobii Pro:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].CalibrationSamples[#2].RightEye.PositionOnDisplayArea.Y` (# and #2 represent indices into the points and samples taken at each point respectively)
* `right_validity` right eye validity for calibration sample 
  * **API USED:**
    * _Open Gaze 2.0:_ `RV#` attribute on the `CAL` Tag (# is 1 for the first calibration point and increases until the total number of calibration points is reached)
    * _Tobii Pro:_ `Tobii.Research.CalibrationResult.CalibrationPoints[#].CalibrationSamples[#2].RightEye.Validity` (# and #2 represent indices into the points and samples taken at each point respectively)

**`response` tag attributes:**
* `event_id` unique id for the recorded gaze
* `core_time` timestamp when core recorded data in system time
* `tracker_time` time information from tracker API
  * **API USED:**
    * _Open Gaze 2.0:_ `TIME_TICK` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.DeviceTimeStamp`
* `x` screen based x coordinate
  * **API USED:**
    * _Open Gaze 2.0:_ `BPOGX` attribute on the `REC` Tag
    * _Tobii Pro:_ Average of X data for valid eyes `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.PositionOnDisplayArea.X` and `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.PositionOnDisplayArea.X`
* `y` screen based y coordinate
  * **API USED:**
    * _Open Gaze 2.0:_ `BPOGY` attribute on the `REC` Tag
    * _Tobii Pro:_ Average of X data from valid eyes `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.PositionOnDisplayArea.Y` and `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.PositionOnDisplayArea.Y`
* `left_x` screen based left eye x coordinate
  * **API USED:**
    * _Open Gaze 2.0:_ `LPOGX` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.PositionOnDisplayArea.X`
* `left_y` screen based left eye y coordinate
  * **API USED:**
    * _Open Gaze 2.0:_ `LPOGX` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.PositionOnDisplayArea.Y`
* `left_pupil_diameter` left pupil diameter from tracker
  * **API USED:**
    * _Open Gaze 2.0:_ `LPD` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.LeftEye.Pupil.PupilDiameter`
* `left_validation` left eye validation from tracker
  * **API USED:**
    * _Open Gaze 2.0:_ `LPOGV` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.Validity`
* `right_x` screen based right eye x coordinate
  * **API USED:**
    * _Open Gaze 2.0:_ `RPOGX` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.PositionOnDisplayArea.X`
* `right_y` screen based right eye y coordinate
  * **API USED:**
    * _Open Gaze 2.0:_ `RPOGY` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.PositionOnDisplayArea.Y`
* `right_pupil_diameter` right pupil diameter from tracker
  * **API USED:**
    * _Open Gaze 2.0:_ `RPD` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.RightEye.Pupil.PupilDiameter`
* `right_validation` right eye validation from tracker
  * **API USED:**
    * _Open Gaze 2.0:_ `RPOGV` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.Validity`
* `user_left_x` real world x position of left eye
  * **API USED:**
    * _Open Gaze 2.0:_ `LEYEX` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.PositionInUserCoordinates.X`
* `user_left_y` real world y position of left eye
  * **API USED:**
    * _Open Gaze 2.0:_ `LEYEY` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.PositionInUserCoordinates.Y`
* `user_left_z` real world z position of left eye
  * **API USED:**
    * _Open Gaze 2.0:_ `LEYEZ` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.LeftEye.GazePoint.PositionInUserCoordinates.Z`
* `user_right_x` real world x position of right eye
  * **API USED:**
    * _Open Gaze 2.0:_ `REYEX` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.PositionInUserCoordinates.X`
* `user_right_y` real world y position of right eye
  * **API USED:**
    * _Open Gaze 2.0:_ `REYEY` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.PositionInUserCoordinates.Y`
* `user_right_z` real world z position of right eye
  * **API USED:**
    * _Open Gaze 2.0:_ `REYEZ` attribute on the `REC` Tag
    * _Tobii Pro:_ `Tobii.Research.GazeDataEventArgs.RightEye.GazePoint.PositionInUserCoordinates.Z`

## iTrace Plugin Format ##
```xml
<itrace_plugin session_id="">
  <environment screen_width="" screen_height="" plugin_type="" />
  <gazes>
    <response event_id="" plugin_time="" x="" y="" gaze_target="" gaze_target_type="" source_file_path="" source_file_line="" source_file_col="" editor_line_height="" editor_font_height="" editor_line_base_x="" editor_line_base_y="" />
    ...
  </gazes>
</plugin>
```

**`itrace_plugin` tag attributes:**
* `session_id` unique identifier for a recording session

**`environment` tag attributes:**
* `screen_width` width of display in pixels used for the study
* `screen_height` height of display in pixels used for the study
* `plugin_type` plugin used to record gaze data

**`response` tag attributes:**
* `event_id` synchronizing id from core data
  * Provided by Core
* `plugin_time` timestamp for data being recorded by tracker as a UTC Unix style timestamp in milliseconds
* `x` screen based x coordinate
  * Provided by Core
* `y` screen based y coordinate
  * Provided by Core
* `gaze_target` UI element or source code file under gaze
* `gaze_target_type` type of source code file or UI element
* `source_file_path` file path of open source code file under gaze
* `source_file_line` line in open source code file under gaze
* `source_file_col` col in open source code file under gaze
* `editor_line_height` size of editor line
* `editor_font_height` font height in editor
* `editor_line_base_x` line base x in editor
* `editor_line_base_y` line base y in editor
