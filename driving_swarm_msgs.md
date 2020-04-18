## Purpose
This package only contains of message definitions

## Usage
Snipped:

```python
import rospy
from localisation_msgs.msg import localisation_meta

locSystemName = "fakelocalisation"

rospy.init_node(locSystemName)
topic_metadata = rospy.Publisher('loc_system_meta_' + locSystemName, localisation_meta,  queue_size=1)

localisation_meta_msg = localisation_meta()
localisation_meta_msg.has_orientation = True
localisation_meta_msg.correct_mapping = True
localisation_meta_msg.accuracy = 1

topic_metadata.publish(localisation_meta_msg); 
```

### localisation_meta.msg
Every localization system should send this message to 

`bool has_orientation`

`bool correct_mapping `

`float64 accuracy`