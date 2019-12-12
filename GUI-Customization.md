# GUI Customization

## Adding A new service with startup and shutdown buttons

The GUI Monitor is currently set up to allow up to 10 different services, which can be added or deleted using the config.txt file.

In order to add a new one, make a new line with the following format:

"Name", "./path/to/your/startup/file.bash", "./path/to/your/shutdown/file.bash", "/topic/to/subscribe/to", "name/of/message/type", "Expected Hz(Int)"

Example:

"Camera", "../start_up/scripts/run_camera.bash", "../shut_down/scripts/stop_cameras.bash", "/image_raw", "sensor_msgs/Image", "20"

## Supported Types and Adding More
Currently the following types are supported:
std_msgs/String, geometry_msgs/PoseStamped, nav_msgs/Path, sensor_msgs/Image, geometry_msgs/Twist, sensor_msgs/LaserScan

If you need to add more types do the following:
1. Add another function for your type to the SubUpdateStruct.

ex.
```bash
  void incrementFreqYourType(const your::Type& msg) {

    gui_monitor->checkHzLabels_[label_num].new_freq = gui_monitor->checkHzLabels_[label_num].new_freq + 1;
  
  }
```

2. Add another type to the type_str if statement, and link it to your function make above.

ex.
```bash
    else if(type_str == "your/Type"){

      subUpdateStructs[i].label_num = static_cast<int>(i);
      ros::Subscriber sub = n.subscribe(gui_monitor->checkHzLabels_[i].topic, 10, &SubUpdateStruct::incrementFreqYourType, &subUpdateStructs[i]);
      subscribers.push_back(sub);
    }
```bash

## Currently we support up to 10 monitors, if you need to add more, do the following for the following files

### guimonitor.h

1. Go to  'public slots:' and add startService# and stopService# for the next number

2. Go to 'private:' and add a string for the corresponding startService#Cmd and stopService#Cmd

### guimonitor.cpp

1. Go to the 'switch (i)' statement, copy/paste in another case for your number and change the numbers to the appropriate number (5 total number changes)

2. Implement the GuiMonitor::startService# and GuiMonitor::stopService# methods for you number

### config

1.  Add your lines to the config file




