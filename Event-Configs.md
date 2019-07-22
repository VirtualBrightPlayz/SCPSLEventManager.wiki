example.txt
```
--name: Event Name Here
--desc: Event Desc here
--enabled
my.plugin.id
--disabled
not.my.plugin.id.1
not.my.plugin.id.2
not.my.plugin.id.3
--end
```
Then in the gameplay config, add the filename and extension (example.txt) into the `event_manager_event_files` list and enable `event_manager_use_config_files`