##### Planetary Motion
    r := radius vector
    v := true anomaly
    o := longitude of ascending node
    p := longitude of perihelion
    i := inclination of plane of orbit

    X = r * [cos(o) * cos(v + p - o) - sin(o) * sin(v + p - o) * cos(i)]
    Y = r * [sin(o) * cos(v + p - o) + cos(o) * sin(v + p - o) * cos(i)]
    Z = r * [sin(v + p - o) * sin(i)]

##### References
[Planetary Orbital Elements](http://www.met.rdg.ac.uk/~ross/Astronomy/Planets.html)

    "       arcseconds
    Cy      Julian century
    a       semi-major axis
    e       eccentricity
    i       inclination
    Omega   longitude of the ascending node
    ~omega  longitude of perihelion
    L       mean longitude

[Minor Planet Circulars Orbital Elements](http://www.minorplanetcenter.net/iau/MPCORB.html)

[Astroid Orbital Elements](ftp://ftp.lowell.edu/pub/elgb/astorb.html)

[NORAD Two-Line Elements (Satellites)](http://www.celestrak.com/NORAD/elements/)

[Kepler's Planetary Movement](http://www.stargazing.net/kepler/ellipse.html)

#### Frames of Reference
Unfortunately as we are starting to grasp that we aren't the center of the universe, new frames of references are being made. This means that there are a lot of conversions that need to take place to go between the coordinate systems.

- **Heliocentric** - The sun is at the center
- **Geocentric** - The earth is at the center, angles are calculated from the center of mass
- **Geodetic** - The earth is at the center, angles are calculated from the normal. Same as geocentric is the earth is modeled as a sphere.
- **Galactic Coordinates** - unfortunately still heliocentric, the primary direction is pointing towards the center of the Milky Way.