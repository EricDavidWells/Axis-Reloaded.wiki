# Forward Kinematics

Each finger was considered a 3-DOF serial link manipulator consisting of three purely rotational joints.  The forward kinematics were computed using the Product of Exponentials method.  I highly recommend the free Modern Robotics textbook and lecture series by Kevin Lynch and Frank Park to gain a deeper understanding of this method:
http://hades.mech.northwestern.edu/index.php/Modern_Robotics

The first step is to define a zero configuration for the finger.  We than chose to define the finger spatial frame at the the base of the first servo and the end effector body frame at the tip of the claw.

<p align="center">
<img src="http://drive.google.com/uc?export=view&id=1SO4lnLNqwQRwwoDQq-cOHLyuBMMgBOyv" width="400"
</p>

Note that both xs and xb are positive in the direction out of the page.
 
The corresponding pose of the body frame in the zero configuration is represented in matrix form as:

    Tsb0 = np.array([[1,0,0,0],
                     [0,1,0,35.7],
                     [0,0,1,202.9],
                     [0,0,0,1]])

The next step is to define screw axes for each of the three rotational joints.  Each screw axis is a 6 parameter vector consisting of a rotational component and a linear component.  The rotational component (w) makes up the first 3 parameters and is defined as a unit vector in the direction of rotation.  The linear component makes up the last 3 parameters and is defined as the linear velocity of the spatial frame undergoing a rotation of 1 rad/s along the rotation axis w.  This can also be calculated using the formula: v = -w x q, where q is any point on the axis of rotation.

    w1 = np.array([0, -1, 0]).reshape(3,1)
    p1 = np.array([0, 0, 43.1]).reshape(3,1)
    w2 = np.array([-1, 0, 0]).reshape(3,1)
    p2 = np.array([0, 55.15, 43.1]).reshape(3,1)
    w3 = np.array([1, 0, 0]).reshape(3,1)
    p3 = np.array([0, 55.15, 104.5]).reshape(3,1)

Using these values a twist coordinate can be generated for each joint using the following function.

    def twistGen(self, w, p):
        twist = np.vstack((self.w1, np.cross(-self.w1.reshape(1,3), self.p1.reshape(1,3)).reshape(3,1)))
        return twist


