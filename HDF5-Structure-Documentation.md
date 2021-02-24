# HDF5 File Structure and Contents

* data (group)
    * total_demos (attribute): total number of demonstrations
    * total_time (attribute): total time for all the demonstrations
    * anonymized_user (group): group for the anonymized user id that is consistent across the three datasets
        * demo_1 (group): group for the first demonstration
            * clock_time (attribute): clock time in UTC for the demonstration
            * session_id (attribute): unique session for the demonstration
            * demo_time (attribute): duration of the demo
            * date (attribute): date of the observation
            * task (attribute): corresponding task of the demo
            * top_depth_video_file (attribute): path to Kinect Depth video
            * top_rgb_video_file (attribute): path to Kinect RGB video
            * front_rgb_video_file (attribute): path to USB RGB video
            * robot observation: group for robot arm related ROS topics
                * eef_poses: dataset of (num_timestamps, 7)
                    * [0-2] position (x,y,z)
                    * [3-7] quaternion (x,y,z,w)
                * eef_times: dataset of (num_timestamps)
                * joint_states_arm: dataset of (num_timestamps, 27) shape where each of the 9 joints is represented by the JointState message (the nine joints are represented by their ROSBAG names: ['head_pan', 'right_j0', 'right_j1', 'right_j2', 'right_j3', 'right_j4', 'right_j5', 'right_j6', 'torso_t0']. For the most part, head_pan and torso should be zeros)
                    * [0] the position of the first joint (rad or m)
                    * [1] the velocity of the first joint (rad/s or m/s)
                    * [2] the effort that is applied in the first joint
                    * [3] the position of the second joint...
                * joint_states_arm_times: dataset of (num_timestamps)
                * joint_states_gripper: dataset of (num_timestamps, 3) shape
                    * [0] the position of the gripper (rad or m)
                    * [1] the velocity of the gripper (rad/s or m/s)
                    * [2] the effort that is applied in the gripper
                * joint_states_gripper_times: dataset of (num_timestamps)
            * user_control: group for user control related inputs
                * user_control: dataset of (num_timestamps, 22) shape which consists of controller specific information
                    * [0-6] target joint position for IK Controller: User phone commands were converted into joint positions with IK (Inverse Kinematics) and fed to a joint position controller - these are the target joint positions of the controller
                    * [7-9] change in position of the iPhone in 3D space
                    * [10] sensitivity of the phone which represents a multiplier of velocity from phone to robot
                    * [11-19] flattened 3D rotation matrix of the phone
                    * [20] boolean: 0 if user was not grasping, 1 if user was grasping
                    * [21] UTC timestamp
                * user_control_times: dataset of (num_timestamps)