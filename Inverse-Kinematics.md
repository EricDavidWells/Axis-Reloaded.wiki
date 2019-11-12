The [Scipy.optimize.root](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.root.html) function was used to compute the inverse kinematics.  

    from scipy.optimize import root

The root method requires a function to find the roots of.  For our case that will be the error between the desired end effector frame position and the current end effector frame position computed from the forward kinematics of the current guess of the proper joint angles.  We use the forward kinematics solution solved earlier to check the error between our guess and the desired position.

    def ikine_err(theta, posDesired):
        e = fkine(theta) - np.array(posDesired)
        return e[0], e[1], e[2]

The inverse kinematics can than be calculated using the following function:

    def ikine(posDesired, guess):
        itheta = root(ikine_err, guess, args=posDesired, tol=0.001)
        return itheta.x, itheta.fun

where fkine() is the function that computes the position of the end effector coordinate frames origin as discussed earlier.  Note that to solve for inverse kinematics in the hand spatial coordinate frame, the fkine() function should be updated to reflect the translation between finger and hand spatial coordinate frames.

