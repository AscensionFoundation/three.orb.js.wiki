#### Latitude & Longitude (y, x)
    latitude = y, range [ -90, 90 ]
    longitude = x, range [ -180, 180 ]

    theta = longitude * pi / 180;
    phi = latitude * pi / 180;
    
##### To 3D: Spherical
    x = -r * cos( phi ) * cos( theta );
    y =  r * sin( phi );
    z =  r * cos( phi ) * sin( theta );

##### To 2D: Web Mercator Projection
    a = latitude * 0.017453292519943295;
    x = 111319.49079327357 * longitude;
    y = 3189068.5 * ln( ( 1.0 + sin( a ) ) / ( 1.0 - sin( a ) ) );

    a = phi * 0.0003046174197867086;
    x = 1942.891635986138 * theta;
    y = 3189068.5 * ln( ( 1.0 + sin( a ) ) / ( 1.0 - sin( a ) ) ); 

##### Great Circle Distance
The shortest distance between to geographical coordinates.

    delta_theta = theta_2 - theta_1; // longitude
    delta_phi = phi_2 - phi_2; // latitude
    a = sin( delta_phi / 2 ) ^ 2 + cos( phi_1 ) * cos( phi_2 ) * sin( delta_theta / 2 ) ^ 2;
    c = 2 * atan2( sqrt( a ), sqrt( 1 - a ) );
    d = r * c