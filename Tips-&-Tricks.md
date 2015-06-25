* To make the map empty (for instance to map only wind vectors) set the maximum transparency with `-H 0`
~~~
pp.py diagfired.nc -t 0.9 -z 120 -v ps -B vishires -i u -j v -H 0
~~~

* To include e.g. all time values if one does not know bounds, set huge bounds to force `planetoplot` to select all time values e.g.
~~~
-t "0,1e10"
~~~

* [script] To change contour line thickness: change global variable `cline`
~~~
ppplot.cline = 0.8 # default is 0.55
~~~

