## iTrace Core XML Format ##
```xml
<itrace_core session_id="" session_date_time="[timestamp_milli]" session_name="" researcher="" participant_id="">
    <environment screen_width="" screen_height="" tracker_type="" />
    <calibration timestamp="[timestamp_milli]">
        <calibration_point x="" y="">
            <sample left_x="" left_y="" left_validity="" right_x="" right_y="" right_validity="" />
            ...
        </calibration_point>
        ...
    </calibration>
    <gazes>
        <response event_id="" tracker_time="" x="" y="" left_x="" left_y="" left_pupil_diameter="" left_validation="" right_x="" right_y="" right_pupil_diameter="" right_validation="" />
        ...
    </gazes>
</itrace_core>
```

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