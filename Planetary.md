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

[Kepler's Planetary Movement](http://www.stargazing.net/kepler/ellipse.html)