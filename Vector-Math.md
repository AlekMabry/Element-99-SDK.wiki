By default GameMaker uses individual variables for x,y,z, ect. It would be much easier to use some sort of a vec3 format for math. Plus using a vec3 format would mean you could pass a vector or coordinate into a shader more easily.

The engine uses an array for vec3's with the x in position 0, y in position 1, and z in position 2. To make code easier to read, I added various functions that do calculations on these "vec3" arrays:

vec3mag(vec3 vector); //Returns a scalar of the magnitude of a vec3

vec3dot(vec3 vectorA, vec3 vectorB); //Returns a scalar of the dot product of two vec3's

vec3add(vec3 vectorA, vec3 vectorB); //Returns vec3 sum of two vec3's

vec3sub(vec3 vectorA, vec3 vectorB); //Returns vec3 subtraction of vectorA-vectorB
`