Kinematics

The forward kinematics were computed using the product of exponentials method.  For more information on this method, see these links:
* https://en.wikipedia.org/wiki/Product_of_exponentials_formula
* https://www.youtube.com/watch?v=hE_Duih_7JE
* https://www.youtube.com/watch?v=27jUrkFdyks

The zero configuration was defined as:

<p align="center">
<img src="http://drive.google.com/uc?export=view&id=1xlK_7t8ClyvEaji2eZX0tNH2Up4EkZyg" width="400"
</p>

The corresponding pose of the endpoint (tip of the claw) in the zero configuration is represented in matrix form as:

    Tsb0 = np.array([[1,0,0,0],
                     [0,1,0,35.7],
                     [0,0,1,202.9],
                     [0,0,0,1]])

Rotation axis vector (w) and a point on the line of the rotation axis vector (p) when the finger is in the zero configuration are than found using the following.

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


