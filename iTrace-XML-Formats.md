## iTrace Core XML Format ##
```xml
<itrace_core session_id="" session_date_time="[timestamp_milli]" study_name="" researcher="" participant_id="">
    <environment screen_width="" screen_height="" tracker_type="" screen_recording_start="[timestamp_milli]"/>
    <calibration timestamp="[timestamp_milli]">
        <calibration_point x="" y="">
            <sample left_x="" left_y="" left_validity="" right_x="" right_y="" right_validity="" />
            ...
        </calibration_point>
        ...
    </calibration>
    <gazes>
        <response event_id="" tracker_time="" x="" y="" left_x="" left_y="" left_pupil_diameter="" left_validation="" right_x="" right_y="" right_pupil_diameter="" right_validation="" user_left_x="" user_left_y="" user_left_z="" user_right_x="" user_right_y="" user_right_z="" />
        ...
    </gazes>
</itrace_core>
```

itrace_core tag attributes:
* `session_id` unique identifier for a recording session
* `session_date_time` start of session recorded as a UTC Unix style timestamp in milliseconds
* `study_name` name of the study associated with the recorded data (user provided)
* `researcher` name of the researcher administering the study (user provided)
* `participant_id` anonymous id associated with the participant (user provided)

environment tag attributes:
* `screen_width` width of display in pixels used for the study
* `screen_height` height of display in pixels used for the study
* `tracker_type` tracker used to record gaze data
* `screen_recording_start` if screen recording is enabled this represents the start time of the video (otherwise 0)

calibration tag attributes:
* `timestamp` time when calibration was taken as a UTC Unix style timestamp in milliseconds

calibration_point tag attributes:
* `x` x position of point used for calibration
* `y` y position of point used for calibration

sample tag attributes:
* `left_x` x coordinate for left eye calibration sample
* `left_y` y coordinate for left eye calibration sample
* `left_validity` left eye validity for calibration sample 
* `right_x` x coordinate for right eye calibration sample
* `right_y` y coordinate for right eye calibration sample
* `right_validity` right eye validity for calibration sample 

response tag attributes:
* `event_id` unique id for the recorded gaze
* `tracker_time` time information from tracker API
* `x` screen based x coordinate
* `y` screen based y coordinate
* `left_x` raw left eye x from tracker
* `left_y` raw left eye y from tracker
* `left_pupil_diameter` left pupil diameter from tracker
* `left_validation` left eye validation from tracker
* `right_x` raw right eye x from tracker
* `right_y` raw right eye y from tracker
* `right_pupil_diameter` right pupil diameter from tracker
* `right_validation` right eye validation from tracker
* `user_left_x` real world x position of left eye
* `user_left_y` real world y position of left eye
* `user_left_z` real world z position of left eye
* `user_right_x` real world x position of right eye
* `user_right_y` real world y position of right eye
* `user_right_z` real world z position of right eye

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

itrace_plugin tag attributes:
* `session_id` unique identifier for a recording session

environment tag attributes:
* `screen_width` width of display in pixels used for the study
* `screen_height` height of display in pixels used for the study
* `plugin_type` plugin used to record gaze data

response tag attributes:
* `event_id` synchronizing id from core data
* `plugin_time` timestamp for data being recorded by tracker as a UTC Unix style timestamp in milliseconds
* `x` screen based x coordinate
* `y` screen based y coordinate
* `gaze_target` UI element or source code file under gaze
* `gaze_target_type` type of source code file or UI element
* `source_file_path` file path of open source code file under gaze
* `source_file_line` line in open source code file under gaze
* `source_file_col` col in open source code file under gaze
* `editor_line_height` size of editor line
* `editor_font_height` font height in editor
* `editor_line_base_x` line base x in editor
* `editor_line_base_y` line base y in editor
