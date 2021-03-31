Currently editing

## apriltags_out
![apriltags_out](https://user-images.githubusercontent.com/57354504/113160143-21a02f00-9235-11eb-9fd7-455b8b7ea03c.png)

On each packet the following pieces of information are published:

Header:

	seq: 	Sequence number of the packet
        


The information that is visible from the camera.

Detections:

	transform:		Details on current movement.
		translation:	x,y,z coordinates of ()
		rotation:	x,y,z coordinates of (), along with angular velocity w	

    tag_id:		The decoded id of the tag of the intersection

    tag_family: 	The family of the tag of the intersection

    hamming: 	Number of error bits corrected 

    decision margin: Measure of quality of binary decoding process 

    homography:	3x3 Homography matrix of the projection from an ideal tag to the pixels in the image

    center:		Center coordinates of the detection of the tag in pixel coordinates

    corners:	Corner coordinates of the detection of the tag in counter-clockwise order

    pose_error:	Estimation of the object space error

Infos:

    header: 	Same header as packet

	id:		Same as tag_id

	tag_type:	Type of the April tag

	street_name:	Currently empty, can be used to provide name of street

	traffic_sigtype:	Giving 12 to describe a T intersection

	vehicle_name:	Currently empty, can be used to provide name of duckiebot

	location:	0 because the duckiebot is unaware of its location


## apriltags_intersection
![apriltags_intersection](https://user-images.githubusercontent.com/57354504/113160404-62984380-9235-11eb-8292-42b35bf858f9.png)

On each packet the following pieces of information are published:

Header: 

    Same information as all headers
Data: 

    Currently only a boolean value representing whether the current image is an intersection
